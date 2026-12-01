# Day 15: Azure Kubernetes Service (AKS) — Deep Dive

What AKS manages for you, how its pieces fit together, and how it compares to running Kubernetes yourself.
Hands-on steps use the cluster from Day 14 (`aks-day14` in `rg-day14`).

---

## How AKS Is Built

```text
AKS cluster
├── Control plane  (managed by Azure: API server, etcd, scheduler, controllers)
└── Node pools     (your VMs that run the pods)
    ├── System pool  → runs core components (CoreDNS, metrics-server)
    └── User pool(s) → runs your apps
```

- **Control plane**: Azure runs and patches it. You never see these machines.
- **Node pool**: a group of identical VMs (a VM Scale Set behind the scenes). You pay for these.
- **System vs user pool**: keep system components on their own pool, and put apps on user pools.

---

## Key Features

| Area | What AKS gives you |
|------|--------------------|
| **Scaling** | Cluster autoscaler adds/removes nodes. Horizontal Pod Autoscaler (HPA) adds/removes pods. |
| **Upgrades** | Kubernetes version upgrades done node by node, so the app keeps running. |
| **Networking** | `kubenet` (simple) or Azure CNI (pods get VNet IPs, needed to reach VNet resources directly). |
| **Identity** | Managed identities, Microsoft Entra ID sign-in, Kubernetes RBAC. |
| **Registry** | Attach an ACR so nodes pull images without an image pull secret. |
| **Ingress** | NGINX ingress or Application Gateway Ingress for HTTP routing. |
| **Monitoring** | Container Insights and Azure Monitor. |
| **Cost control** | Stop the cluster when not in use. |

---

## AKS vs Self-Managed Kubernetes

| | **AKS** | **Self-managed (kubeadm on VMs)** |
|---|---------|-----------------------------------|
| **Control plane** | Azure runs, patches, and backs it up | You install, patch, and back up etcd and masters |
| **Setup time** | Minutes (one command) | Hours to days |
| **Upgrades** | `az aks upgrade` | Manual, node by node, with your own runbook |
| **High availability** | Built in; optional uptime SLA on Standard tier | You design and build it |
| **Cost** | Pay for nodes. Control plane is free on the Free tier. | Pay for every VM, including masters |
| **Control** | Limited access to control plane settings | Full control over everything |
| **Skills needed** | Kubernetes basics | Deep Kubernetes and Linux operations |
| **Best for** | Most teams who want to run apps, not clusters | Special needs: custom control plane flags, air-gapped or on-prem |

Rule of thumb: use AKS unless you need control-plane access that AKS doesn't allow.

---

## Hands-On

Run these in Cloud Shell or on the agent VM after `az login`.

### STEP 1 — Look at the cluster
```bash
az aks show --resource-group rg-day14 --name aks-day14 --output table
az aks nodepool list --resource-group rg-day14 --cluster-name aks-day14 --output table
kubectl get nodes -o wide
kubectl get pods -n kube-system
```
The pods in `kube-system` are the components AKS runs for you (CoreDNS, kube-proxy, metrics-server).

### STEP 2 — Attach the ACR (no image pull secret needed)
```bash
az aks update --resource-group rg-day14 --name aks-day14 --attach-acr <your-acr-name>
```
This gives the cluster's kubelet identity the `AcrPull` role on your registry. It replaces the `acr-secret` from Day 14.

### STEP 3 — Add a user node pool
```bash
az aks nodepool add --resource-group rg-day14 --cluster-name aks-day14 --name userpool --node-count 1 --node-vm-size Standard_D2s_v4 --mode User
```
Use a VM size your subscription allows. Check the error message or the size list from Day 10 if it's rejected.

### STEP 4 — Scale a node pool
```bash
az aks nodepool scale --resource-group rg-day14 --cluster-name aks-day14 --name userpool --node-count 2
```

### STEP 5 — Turn on the cluster autoscaler
```bash
az aks nodepool update --resource-group rg-day14 --cluster-name aks-day14 --name userpool --enable-cluster-autoscaler --min-count 1 --max-count 3
```

### STEP 6 — Autoscale pods with HPA
```bash
kubectl autoscale deployment vote --cpu-percent=50 --min=1 --max=5
kubectl get hpa
```
HPA needs CPU `requests` set on the deployment's container to calculate usage.

### STEP 7 — Check for and apply upgrades
```bash
az aks get-upgrades --resource-group rg-day14 --name aks-day14 --output table
az aks upgrade --resource-group rg-day14 --name aks-day14 --kubernetes-version <version>
```
Upgrade one minor version at a time.

### STEP 8 — Save credits: stop and start the cluster
```bash
az aks stop  --resource-group rg-day14 --name aks-day14
az aks start --resource-group rg-day14 --name aks-day14
```
Stopping halts the node VMs, so you stop paying for compute. Disks and public IPs still cost a little.

### STEP 9 — Clean up
```bash
az aks nodepool delete --resource-group rg-day14 --cluster-name aks-day14 --name userpool
az group delete --name rg-day14 --yes --no-wait
```

---

## ✅ Remember
- AKS = Azure runs the control plane, you run the node pools and apps.
- Use separate system and user node pools.
- Scale pods with HPA and nodes with the cluster autoscaler.
- Attach the ACR with `--attach-acr` instead of managing pull secrets.
- Choose self-managed Kubernetes only when you need control that AKS doesn't offer.
