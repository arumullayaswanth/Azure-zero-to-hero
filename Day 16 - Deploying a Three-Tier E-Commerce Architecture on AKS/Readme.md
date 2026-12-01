# Day 16: Deploying a Three-Tier E-Commerce Architecture on AKS — Project 5

Deploy **Stan's Robot Shop** (a microservices e-commerce app) to AKS with Helm.

📦 Repo: https://github.com/arumullayaswanth/robot-shop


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

### What Each Service Does (one line each)

| # | Service | One line |
|---|---------|----------|
| 1 | **user** | Handles register and login, saves users in MongoDB and keeps sessions in Redis. |
| 2 | **catalogue** | Returns the list of robots (products) from MongoDB. |
| 3 | **cart** | Stores each user's shopping cart in Redis. |
| 4 | **payment** | Takes the payment and puts the order on the RabbitMQ queue. |
| 5 | **shipping** | Calculates the shipping cost and delivery city using MySQL. |
| 6 | **dispatch** | Reads orders from RabbitMQ and marks them as shipped. |
| 7 | **ratings** | A PHP (Apache) service that stores and shows star ratings for each robot, using MySQL. |
| 8 | **web** | The Nginx front end that users see and that forwards `/api` calls to the services above. |

### Stateless vs Stateful

- **Stateless services** (`user`, `catalogue`, `cart`, `payment`, `shipping`, `ratings`, `dispatch`, `web`) keep nothing on their own disk. They run as **Deployments**, so a pod can be killed and replaced anywhere.
- **Redis is stateful.** It holds cart and session data, so the chart runs it as a **StatefulSet** (`redis-statefulset.yaml`) with a **PersistentVolumeClaim**. If the pod restarts, it reattaches to the same Azure Disk and the data survives.
- The other data stores (`mongodb`, `mysql`, `rabbitmq`) are also stateful in real life. In this chart they run as Deployments for simplicity, so their data is lost if the pod is deleted. That is fine for a demo and not for production.

### Storage — PVC, Storage Class and Azure Disk (from your sketch)

Redis asks for a disk with a **PVC**. The **storage class** decides what kind of Azure disk it gets.

```text
Redis pod
   │  "I need 1Gi"
   ▼
PVC  (1Gi, ReadWriteOnce, storageClassName: default)
   │
   ▼
Storage class "default"  →  tells Azure what to create
   │
   ▼
Azure Disk (1Gi)  →  attached to the node where redis-0 runs
```

This is exactly what your chart's `redis-statefulset.yaml` says:
```yaml
volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: default
      resources:
        requests:
          storage: 1Gi
```

**Two kinds of Azure storage for a pod (AWS names in brackets):**

| | **Azure Disk** (like AWS **EBS**) | **Azure Files** (like AWS **EFS**) |
|---|---|---|
| What it is | A virtual hard disk | A shared network folder |
| Used by | One pod at a time | Many pods at the same time |
| Access mode | `ReadWriteOnce` | `ReadWriteMany` |
| Speed | Faster | Slower |
| Best for | Databases (Redis, MySQL) | Shared files (uploads, logs) |

Redis uses an **Azure Disk**, because only one Redis pod needs it and databases want a fast disk. On AKS the `default` storage class creates an Azure Disk.

See it on your cluster:
```bash
kubectl get storageclass                 # default, managed-csi, azurefile-csi ...
kubectl get pvc -n robot-shop            # the Redis claim: 1Gi, Bound
kubectl get pv                           # the Azure Disk behind it
```
The `kubectl get storageclass` output shows the exact class names your AKS version provides, so check it if the Redis pod stays `Pending`.

### Flow 1 — Request Flow (what happens when a user clicks)

```text
Browser
   │
   ▼
 web (Nginx)  ── forwards /api/... by service name
   │
   ├── /api/user       → user       → mongodb (accounts) + redis (sessions)
   ├── /api/catalogue  → catalogue  → mongodb (products)
   ├── /api/cart       → cart       → redis (cart items)
   ├── /api/shipping   → shipping   → mysql (cities and costs)
   ├── /api/ratings    → ratings    → mysql (star ratings)
   └── /api/payment    → payment    → rabbitmq (order message)
                                          │
                                          ▼
                                      dispatch (reads the message and ships the order)
```

Checkout, step by step:
1. The user logs in through `user` (data in MongoDB, session in Redis).
2. `catalogue` shows the robots and `cart` stores the chosen items in Redis.
3. `shipping` looks up the delivery cost in MySQL.
4. `payment` takes the order and puts a message on RabbitMQ.
5. `dispatch` picks the message up from RabbitMQ and marks the order as shipped.

### Flow 2 — Redis Storage Flow (why Redis is stateful)

```text
Redis pod (redis-0)
   │  writes cart/session data
   ▼
PersistentVolumeClaim (PVC)   ← "I need a disk"
   │
   ▼
PersistentVolume (PV)         ← the Azure Disk AKS creates for it
```

If the pod dies:
```text
redis-0 deleted → StatefulSet recreates redis-0 → reattaches the SAME PVC → same disk → data still there
```
A normal Deployment pod would come back empty. A StatefulSet pod keeps its name and its disk.

Try it:
```bash
kubectl get pvc,pv -n robot-shop                 # the Redis claim should be Bound
kubectl delete pod redis-0 -n robot-shop         # kill the Redis pod
kubectl get pods -n robot-shop -w                # it comes back as redis-0
kubectl get pvc -n robot-shop                    # same claim, still Bound
```
The pod name may differ in your chart, so check `kubectl get pods -n robot-shop` first.



---

## Helm vs Kubernetes Manifests

### Why this project uses Helm
Robot Shop has about 12 services. Helm installs all of them with one command. The Day 14 voting app had only a few files, so plain manifests were enough.

### How Many Files? (from your sketch)


| | **K8s manifests** | **Helm** |
|---|-------------------|----------|
| Files for 1 environment | 24 (12 deployments + 12 services) | 1 chart: `Chart.yaml` + `templates/` + `values.yaml` |
| Files for 5 environments | 24 × 5 = **120 files** | The same chart + **5 small values files** |
| Change the image version in prod | Edit the prod copy of every file that uses it | Change one line in the prod values file |
| Install | Run `kubectl apply` for each environment's folder | `helm install robot-shop . -f values-prod.yaml` |
| Risk | Dev and prod files drift apart over time | All environments come from the same templates |

### Side by side
| | **K8s manifests** | **Helm chart** |
|---|-------------------|----------------|
| **What it is** | Fixed YAML files | Templates + `values.yaml` |
| **Install** | `kubectl apply -f .` | `helm install robot-shop .` |
| **Change a setting** | Edit the YAML (or use `sed`) | Change one value: `--set image.version=1.2` |
| **Many environments** | Copy the files for dev, test, prod | Same chart, a different `values.yaml` for each |
| **Upgrade** | `kubectl apply -f .` again | `helm upgrade` |
| **Rollback** | Reapply the old files yourself | `helm rollback robot-shop 1` |
| **Track what is installed** | Nothing built in | `helm list`, `helm history` (a release is saved per install) |
| **Remove everything** | `kubectl delete -f .` | `helm uninstall robot-shop` |
| **Learning curve** | Easy | Extra to learn (templates, values) |
| **Best for** | Small apps, a few files | Many services, many environments |
### One example from your own repos

**Manifest (Day 14)** — the image name is written straight into the file:
```yaml
- image: dockersamples/examplevotingapp_vote
```

**Helm (this project)** — the file has a blank, and `values.yaml` fills it:
```yaml
{{ if .Values.nodeport }}
type: NodePort
{{ else }}
type: LoadBalancer
{{ end }}
```
In plain words: "if `nodeport` is true, make a NodePort. Otherwise make a LoadBalancer." One chart, two results, no file editing.





**Remember:** few files, use manifests. Many services, use Helm.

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
**Console (Azure Portal) steps to create the cluster:**
1. Portal → search `Kubernetes services` → **+ Create** → **Kubernetes cluster**.
2. **Basics** tab:
   - **Resource group**: create new `rg-day16`
   - **Cluster preset configuration**: **Dev/Test**
   - **Kubernetes cluster name**: `aks-day16`
   - **Region**: `East US`
   - **Node size**: click **Change size** and pick one that isn't greyed out (`Standard_D2s_v4`)
   - **Node count**: `2`
3. **Networking** tab: leave the defaults. (You can tick **Enable ingress controller** later, in STEP 9.)
4. **Review + create** → **Create**. It takes about 10 minutes.
5. Register the providers first if you get `MissingSubscriptionRegistration` (Day 14, STEP 7).

**Terminal version:** use a VM size your subscription allows (`Standard_D2s_v4` worked in East US) and register the providers first (Day 14, STEP 7).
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

### Console (Azure Portal) steps

**9.1 Turn on the Application Gateway ingress controller**
1. Portal → search `Kubernetes services` → open your cluster (`aks-day16`).
2. Left menu → **Settings** → **Networking**.
3. Scroll down to **Application Gateway ingress controller**.
4. Tick ✅ **Enable ingress controller**.
5. Pick **Create new** application gateway if it asks, and accept the default name and subnet range.
6. Click **Apply** (bottom left).
7. Wait about 10 minutes. The portal shows a notification when it finishes. This creates an Application Gateway in the cluster's node resource group (`MC_...`).

**9.2 Apply the ingress**
```bash
kubectl apply -f ingress.yaml
kubectl get ingress -n robot-shop
```
**9.3 Find the address and open it**
1. Portal → search `Application gateways` → open the new gateway → **Overview**.
2. Copy the **Frontend public IP address**.
3. Open `http://<that IP>` in the browser. Allow a few minutes for the backend to show healthy.

Open the `ADDRESS` shown at `http://<ADDRESS>`.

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
