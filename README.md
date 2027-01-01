# ai-factory-gitops

A GitOps starter for a GPU platform on Kubernetes. Argo CD installs everything in this repository, using the app-of-apps pattern and Kustomize. One repository serves every environment: dev, staging and prod.

**What you get**

| Part | Contains | Managed by |
|---|---|---|
| Network | Cilium: pod network, kube-proxy replacement, network policies, Hubble | Helm, by you |
| `namespaces` | Every namespace of the platform | Argo CD |
| `argocd` | Argo CD, which also manages itself | Argo CD |
| `cluster-core` | **Every operator:** cert-manager, metrics-server, Traefik, OpenEBS LVM and NFS storage, KWOK, fake-gpu-operator, KAI Scheduler | Argo CD |
| `cluster-traffic` | **Traffic rules only, no programs:** load balancer addresses, gateway, HTTPS certificate, and one route per hostname | Argo CD |
| `cluster-gpu` | **GPU resources and policy, no programs:** six simulated GPU nodes (two each of A100, H100 and L40S, 32 GPUs) and the KAI queues | Argo CD |

> The GPU nodes are **simulated** with KWOK and fake-gpu-operator, so you can practise GPU scheduling without a GPU. Do you have real GPU nodes? Remove those two folders and add the NVIDIA GPU Operator.

## How it works

```
root                          the same in every cluster
 └─ one ApplicationSet per component
     ├─ namespaces        ->  components/namespaces/overlays/<env>
     ├─ argocd            ->  components/argocd/overlays/<env>
     ├─ cluster-core      ->  components/cluster-core/overlays/<env>
     │   ├─ cert-manager, metrics-server, traefik
     │   └─ openebs-lvm, csi-driver-nfs, kwok, fake-gpu-operator, kai-scheduler
     ├─ cluster-traffic   ->  components/cluster-traffic/overlays/<env>
     └─ cluster-gpu       ->  components/cluster-gpu/overlays/<env>
```

- Every cluster runs its own Argo CD, and every Argo CD reads this same repository.
- **The cluster's label `env` picks the overlays.** A cluster labelled `env=prod` installs `overlays/prod` of every component. Nothing in `bootstrap/` knows about environments.
- The components start together. A component that needs another one, such as `cluster-traffic` needing the operators of `cluster-core`, retries until they are ready.
- Inside `cluster-core`, operators install in order: each waits until the one before it is healthy.

## Folders

```
bootstrap/                    the same for every environment, applied by hand once
  00-cilium/values.yaml
  01-namespaces/
  02-argocd/
  03-app-of-apps/
    root.yaml
    applicationsets/          one file per component

components/
  cluster-core/
    base/                     the same in every environment
      cert-manager/application.yaml
      ...
    overlays/
      dev/                    what is different in dev
        kustomization.yaml
        patches/
          storage-classes/nfs-shared.yaml
          ...
```

Two markers show where a value comes from:

| Marker | Where | Meaning |
|---|---|---|
| `PATCH_ME` | `base/` | Do not edit. The overlay fills it in |
| `CHANGE ME` | `overlays/` and `bootstrap/` | **Put your own value here** |

## Before you start

- A Kubernetes cluster, version 1.34 to 1.37, and `kubectl` and `helm` with admin access.
- **No network plugin, no kube-proxy, and no other ingress, LoadBalancer or metrics controller.** On k3s, start the servers with:

  ```
  --flannel-backend=none --disable-network-policy --disable-kube-proxy
  --disable traefik,servicelb,local-storage,metrics-server
  ```

- An API server address that works before the pod network exists: a load balancer, a virtual IP, or one server. If a pod provides the virtual IP (kube-vip, for example), make that pod talk to the API server of its own node (`KUBERNETES_SERVICE_HOST=127.0.0.1`).
- All nodes in one layer 2 network. Otherwise set `routingMode: tunnel` in `bootstrap/00-cilium/values.yaml`.
- For `local-lvm` volumes: an LVM volume group on every worker.
- For `nfs-shared` volumes: an NFS server, and the NFS client package on every node.
- Free IP addresses in the network of your nodes, for the load balancer.

You do not need all of it. To leave something out, remove its line from `components/<component>/base/kustomization.yaml`, and its patches from the overlays.

## 1. Fork and fill in your values

Fork this repository and clone your fork. Then point it at itself:

```bash
grep -rl 'rjhaikal/ai-factory-gitops' bootstrap | xargs sed -i 's#rjhaikal/ai-factory-gitops#YOUR_NAME/YOUR_REPO#'
```

On macOS, write `sed -i ''` instead of `sed -i`.

List what is left to change:

```bash
grep -rn 'CHANGE ME' bootstrap components
```

| Value | File | Example |
|---|---|---|
| Pod network | `bootstrap/00-cilium/values.yaml` | `10.64.0.0/13` |
| IP addresses for the load balancer | `components/cluster-traffic/overlays/dev/patches/load-balancer/ip-pool.yaml` | `192.0.2.10` to `192.0.2.50` |
| Node interface in that network | `components/cluster-traffic/overlays/dev/patches/load-balancer/l2-announcement.yaml` | `^eth0$` |
| IP address of the gateway | `components/cluster-traffic/overlays/dev/patches/gateway/service.yaml` | `192.0.2.10` |
| Domain for the HTTPS certificate | `components/cluster-traffic/overlays/dev/patches/certificates/gateway.yaml` | `*.example.com` |
| Hostname of Argo CD | `components/cluster-traffic/overlays/dev/patches/routes/argocd.yaml` | `argocd.example.com` |
| Hostnames of Hubble and the Traefik dashboard | `components/cluster-traffic/overlays/dev/patches/routes/dashboards.yaml` | `hubble.example.com` |
| NFS server and folder | `components/cluster-core/overlays/dev/patches/storage-classes/nfs-shared.yaml` | `nfs.example.com` |
| LVM volume group | `components/cluster-core/overlays/dev/patches/storage-classes/local-lvm.yaml` | `vg-local` |
| Total GPUs, for the gang queues | `components/cluster-gpu/overlays/dev/patches/kai-queues/` | `32` |
| GPU types of the simulated nodes | `components/cluster-core/overlays/dev/patches/fake-gpu-operator/gpu-types.yaml`, and the same product names in `components/cluster-gpu/overlays/dev/patches/fake-gpu-fleet/` | `NVIDIA-A100-SXM4-80GB` |

Check that it renders, then commit and push to `main`:

```bash
kubectl kustomize components/cluster-core/overlays/dev
kubectl kustomize components/cluster-traffic/overlays/dev
```

## 2. Install

**Network.** `API_ADDRESS` is the address of your API server, from "Before you start":

```bash
helm repo add cilium https://helm.cilium.io
helm upgrade --install cilium cilium/cilium --version 1.20.6 -n kube-system \
  -f bootstrap/00-cilium/values.yaml \
  --set k8sServiceHost=API_ADDRESS --set k8sServicePort=6443 --wait
kubectl get nodes        # all Ready
```

To change the Cilium values later, run the same `helm upgrade` again. Cilium does not restart its pods on a config change, so restart them after the upgrade: `kubectl -n kube-system rollout restart daemonset/cilium deployment/cilium-operator`.

**Argo CD:**

```bash
kubectl apply -k bootstrap/01-namespaces
kubectl apply -k bootstrap/02-argocd --server-side --field-manager=argocd-controller
kubectl -n argocd rollout status deployment/argocd-server --timeout=5m
```

`--server-side` is needed because one Argo CD CRD is too large for a normal apply. The field manager is the name Argo CD itself uses, so it can take over its own installation.

**Tell Argo CD the environment of this cluster.** This is the only place where a cluster says which environment it is:

```bash
kubectl -n argocd create secret generic in-cluster \
  --from-literal=name=in-cluster \
  --from-literal=server=https://kubernetes.default.svc
kubectl -n argocd label secret in-cluster argocd.argoproj.io/secret-type=cluster env=dev
```

**Everything else:**

```bash
kubectl apply -k bootstrap/03-app-of-apps
kubectl -n argocd get applications --watch      # all Synced and Healthy
```

**Login for dashboards.** Hubble and the Traefik dashboard have no login of their own, so the gateway asks for this user and password:

```bash
kubectl -n traefik create secret generic dashboard-login --type=kubernetes.io/basic-auth \
  --from-literal=username=admin --from-literal=password='CHOOSE_A_PASSWORD'
```

**Private repository?** Give Argo CD read access before the last command:

```bash
kubectl -n argocd create secret generic repo-creds \
  --from-literal=type=git \
  --from-literal=url=https://github.com/YOUR_NAME/YOUR_REPO.git \
  --from-literal=username=git \
  --from-literal=password=YOUR_READ_ONLY_TOKEN
kubectl -n argocd label secret repo-creds argocd.argoproj.io/secret-type=repository
```

## 3. Open Argo CD

Point your hostnames at the gateway address, in your DNS or in `/etc/hosts`:

```
192.0.2.10   argocd.example.com hubble.example.com traefik.example.com
```

Open `https://argocd.example.com`. The user is `admin`. This prints the first password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

**The browser warns about the certificate**, because it comes from a private CA that cert-manager creates in your cluster. To remove the warning, import that CA into your system or browser:

```bash
kubectl -n cert-manager get secret internal-ca -o jsonpath='{.data.ca\.crt}' | base64 -d > internal-ca.crt
```

Is your hostname public? Add a Let's Encrypt `ClusterIssuer` and use it in `components/cluster-traffic/base/certificates/gateway.yaml`.

## See the traffic

| What | Command or page |
|---|---|
| Address of the gateway | `kubectl -n traefik get service gateway` |
| Node that answers for that address | `kubectl -n kube-system get lease \| grep l2announce` (the holder answers ARP) |
| Listeners and certificate | `kubectl -n traefik describe gateway main` |
| Every hostname | `kubectl get httproute -A` |
| Why a route does not work | `kubectl -n <namespace> describe httproute <name>`, under `Status` |
| Routers, services and errors inside Traefik | Traefik dashboard: `https://traefik.example.com/dashboard/` |
| Traffic between pods | Hubble UI: `https://hubble.example.com` |

This platform uses the Gateway API, so `kubectl get ingress` shows nothing.

## Daily work

Change a file, open a pull request, merge. Argo CD applies `main`, removes what you deleted from Git, and reverts changes made by hand.

| Task | What to change |
|---|---|
| **Add an operator** | Add `components/cluster-core/base/<name>/application.yaml`, and its line in `base/kustomization.yaml`. Add its namespace in `components/namespaces/base/` |
| **Upgrade an operator** | `targetRevision` in its `application.yaml` |
| **Remove an operator** | Delete its line from `base/kustomization.yaml`, and its patches. Argo CD uninstalls it. Its CRDs can stay behind |
| **Change a setting in one environment** | Add a patch in `overlays/<env>/patches/<name>/` |
| **Add a hostname** | Add a route in `components/cluster-traffic/base/routes/`, and its hostname as a patch. The wildcard certificate already covers it |
| **Put a login in front of a dashboard** | Add its route to `routes/dashboards.yaml` with the `login` filter. A Service in another namespace also needs a line in the ReferenceGrant |
| **Add an environment** | Copy every `overlays/dev` folder to `overlays/<env>`, change the values, then bootstrap a cluster with the label `env=<env>` |
| **Upgrade Cilium** | Change `--version` in the install command and run it again. Read the Cilium upgrade notes first |

Removing a whole component from `applicationsets/` only detaches it: what it installed keeps running. This protects your volumes from a mistake.

## Simulated GPU nodes

The nodes in `components/cluster-gpu/base/fake-gpu-fleet/nodes.yaml` exist only in the API: KWOK keeps them `Ready`, and fake-gpu-operator gives each one the GPUs of its pool. Pods land on them only if they tolerate the taint `kwok.x-k8s.io/node=fake:NoSchedule`, and their containers never really start.

```bash
kubectl get nodes -l type=kwok -L gpu-pool -L nvidia.com/gpu.product
kubectl get nodes -l type=kwok -o custom-columns='NAME:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu'
```

You can `cordon`, `drain` and `taint` them to practise: Argo CD ignores those two fields. It reverts any other change, such as a label.

## GPU queues

KAI Scheduler schedules only pods that name it, and puts each one in a queue:

```yaml
metadata:
  labels:
    kai.scheduler/queue: team-research
spec:
  schedulerName: kai-scheduler
```

The queues are in `components/cluster-gpu/base/kai-queues/queues.yaml`. Each has a guaranteed GPU quota, may borrow idle GPUs up to its limit, and gets them back when the owner returns. Change them by pull request: Argo CD reverts changes made by hand.

## Load balancer: Cilium or MetalLB

Services of type `LoadBalancer`, such as the gateway, need an address on the network of the nodes. Cilium does this by default: LB IPAM gives the address from a pool, and L2 announcements make one worker answer ARP for it. The folder `components/cluster-traffic/load-balancer/cilium` holds the pool and the announcement policy, and `bootstrap/00-cilium/values.yaml` turns the feature on. L2 announcements are Beta in Cilium 1.20.

To use MetalLB instead, change two overlays of the same environment:

```yaml
# components/cluster-core/overlays/dev/kustomization.yaml
components:
  - ../../load-balancer/metallb
# components/cluster-traffic/overlays/dev/kustomization.yaml
components:
  - ../../load-balancer/metallb   # instead of ../../load-balancer/cilium
```

Then patch the MetalLB pool and the gateway annotation `metallb.io/loadBalancerIPs` instead of the Cilium ones. Use one load balancer per environment: two of them would both try to give the gateway an address.

## Tenants

Cilium gives pods their addresses from pools. To give a namespace, for example the namespace of a vCluster, its own address range:

```yaml
apiVersion: cilium.io/v2alpha1
kind: CiliumPodIPPool
metadata:
  name: tenant-a
spec:
  ipv4:
    cidrs:
      - 10.69.0.0/16      # inside ipv4NativeRoutingCIDR, not used by another pool
    maskSize: 26
```

Then annotate the namespace with `ipam.cilium.io/ip-pool: tenant-a`. Pods created after that get addresses from the pool.
