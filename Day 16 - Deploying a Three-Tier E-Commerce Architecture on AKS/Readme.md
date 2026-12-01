# Day 16: Deploying a Three-Tier E-Commerce Architecture on AKS — Project 5

Deploy **Stan's Robot Shop** (a microservices e-commerce app) to AKS with Helm.

📦 Repo: https://github.com/arumullayaswanth/robot-shop

> The repo README still says "AWS EKS" because it is a fork. Use the `AKS/helm` folder, which is the Azure version.

---

## The Three Tiers

```text
Users
  │
  ▼
Tier 1 — Presentation:  web (Nginx + AngularJS)            ← the only service exposed to the internet
  │
  ▼
Tier 2 — Application:   cart, catalogue, user, payment,
                        shipping, ratings, dispatch         ← internal services (ClusterIP)
  │
  ▼
Tier 3 — Data:          mongodb, mysql, redis, rabbitmq     ← internal data stores
```

| Tier | Services | Tech |
|------|----------|------|
| **Web** | `web` | Nginx, AngularJS |
| **App** | `catalogue`, `user`, `cart` | Node.js |
| | `payment` | Python (Flask) |
| | `shipping` | Java (Spring Boot) |
| | `ratings` | PHP |
| | `dispatch` | Go |
| **Data** | `mongodb` | catalogue + user data |
| | `mysql` | shipping and ratings data |
| | `redis` | cart data (StatefulSet with a disk) |
| | `rabbitmq` | message queue between payment and dispatch |

How the services connect: the browser talks to `web`. Nginx in `web` forwards `/api/...` requests to the right app service by its Kubernetes service name. Each app service talks to its data store by service name, so nothing in tiers 2 and 3 needs a public IP.

---

## Order of Steps

```text
1. Get an AKS cluster running
2. Connect kubectl
3. Install Helm
4. Get the code
5. Look at the chart
6. Deploy the app
7. Check the pods and services
8. Open the store
9. (Optional) Expose it with an Application Gateway ingress
10. Scale and test
11. Clean up
```

---

## STEP 1 — Get an AKS Cluster Running
Reuse the cluster from Day 14 if it still exists:
```bash
az aks list --output table
```
If not, create one. Use a VM size your subscription allows (`Standard_D2s_v4` worked in East US) and register the providers first (Day 14, STEP 7).
```bash
az group create --name rg-day16 --location eastus
az aks create --resource-group rg-day16 --name aks-day16 --location eastus --node-count 2 --node-vm-size Standard_D2s_v4 --generate-ssh-keys
```
The app has 12 workloads. Two nodes with 2 vCPU and 8 GB RAM each is enough.

## STEP 2 — Connect kubectl
```bash
az aks get-credentials --resource-group rg-day16 --name aks-day16
kubectl get nodes
```
Both nodes should show `Ready`.

## STEP 3 — Install Helm
```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```
Cloud Shell already has Helm.

## STEP 4 — Get the Code
```bash
git clone https://github.com/arumullayaswanth/robot-shop.git
cd robot-shop/AKS/helm
ls
```
You should see `Chart.yaml`, `values.yaml`, `ingress.yaml` and a `templates/` folder.

## STEP 5 — Look at the Chart
```bash
ls templates
cat values.yaml
```
- `templates/` has one deployment and one service for each microservice. Redis is a StatefulSet.
- `image.repo: robotshop` means images are pulled from Docker Hub, so you don't need ACR for this project.
- `redis.storageClassName: default` uses the AKS `default` storage class (an Azure Disk).
- The `web` service is type `LoadBalancer` unless `nodeport` is true, so Azure gives it a public IP.

## STEP 6 — Deploy the App
```bash
kubectl create namespace robot-shop
helm install robot-shop --namespace robot-shop .
```
Run it from inside `robot-shop/AKS/helm`. The `.` means "this folder is the chart".

## STEP 7 — Check Everything Came Up
```bash
kubectl get pods -n robot-shop
kubectl get svc -n robot-shop
kubectl get pvc -n robot-shop
```
- Wait until every pod is `Running`. The databases take the longest, around 2 to 3 minutes.
- `redis-0-...` PVC should be `Bound`.
- If a pod stays `Pending`, run `kubectl describe pod <name> -n robot-shop` and read the Events at the bottom. The usual cause is not enough CPU or memory on the nodes.

## STEP 8 — Open the Store
```bash
kubectl get svc web -n robot-shop
```
Copy the `EXTERNAL-IP` (it shows `<pending>` for a minute or two), then open:
```text
http://<EXTERNAL-IP>:8080
```
Register a user, browse the catalogue, add items to the cart and check out. ✅

## STEP 9 — (Optional) Expose It with an Application Gateway Ingress
The repo includes `AKS/helm/ingress.yaml`, which uses `ingressClassName: azure-application-gateway`. Use this if you want a single HTTP entry point with WAF options. Skip it if the LoadBalancer in STEP 8 is enough, because Application Gateway costs extra.

1. Enable the add-on (creates an Application Gateway):
```bash
az aks enable-addons --resource-group rg-day16 --name aks-day16 --addons ingress-appgw --appgw-name robot-shop-appgw --appgw-subnet-cidr 10.225.0.0/16
```
2. Apply the ingress:
```bash
kubectl apply -f ingress.yaml
kubectl get ingress -n robot-shop
```
3. Open the `ADDRESS` shown (the gateway's public IP) at `http://<ADDRESS>`.

## STEP 10 — Scale and Test
```bash
# run 3 copies of the web tier
kubectl scale deployment web -n robot-shop --replicas=3
kubectl get pods -n robot-shop -l service=web

# see which node each pod landed on
kubectl get pods -n robot-shop -o wide

# check logs for one service
kubectl logs -n robot-shop deploy/catalogue
```
Kill a pod and watch Kubernetes replace it:
```bash
kubectl delete pod -n robot-shop -l service=cart
kubectl get pods -n robot-shop -l service=cart
```

## STEP 11 — Clean Up
```bash
helm uninstall robot-shop --namespace robot-shop
kubectl delete namespace robot-shop
az group delete --name rg-day16 --yes --no-wait
```
If you reused the Day 14 cluster, delete only the namespace and leave the resource group.

---

## Troubleshooting

| Symptom | Likely cause and fix |
|---------|---------------------|
| Pod `Pending` | Not enough CPU or memory. Check `kubectl describe pod`, then add a node: `az aks scale --resource-group rg-day16 --name aks-day16 --node-count 3` |
| Pod `ImagePullBackOff` | Docker Hub rate limit or a wrong tag. Retry after a minute, or check `image.version` in `values.yaml`. |
| `redis` pod `Pending` | The PVC isn't bound. Check `kubectl get storageclass` and make sure `default` exists. |
| `EXTERNAL-IP` stays `<pending>` | Wait a few minutes. If it persists, check `kubectl describe svc web -n robot-shop` for quota errors. |
| Store loads but products are missing | `mongodb` or `catalogue` isn't ready yet. Check `kubectl get pods -n robot-shop`. |

---

## ✅ Remember
- The chart for Azure is in `AKS/helm`. Install it with `helm install robot-shop --namespace robot-shop .`
- Only `web` is public. App and data services stay inside the cluster.
- Services find each other by name, so no IP addresses are hard-coded.
- The Application Gateway ingress is optional and costs extra. The `web` LoadBalancer is enough for the demo.
