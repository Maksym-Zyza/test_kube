# Kubernetes Basics

This repository contains basic examples of working with **Kubernetes** in a local environment using **Minikube**.

---

## 🚀 Quick Start

![alt text](assets/kubernetes-cluster.png)

### Start a local Kubernetes cluster
```bash
minikube start --nodes=2
Creates a local Kubernetes cluster with 2 nodes.

📦 Working with Pods
Create a YAML file for a Pod
```bash
touch first_pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
```

Create a Pod
```bash
kubectl apply -f first_pod.yaml
```

List Pods
```bash
kubectl get pods
```

Get information about a specific Pod
```bash
kubectl get pod
```

Delete a Pod
```bash
kubectl delete pod/nginx
```

🗂 Namespaces
```bash
kubectl get ns
```

Namespaces allow logical separation of resources inside a cluster
(e.g. default, dev, monitoring).

🖥 Nodes
Check node status
```bash
kubectl get nodes
```

🔁 ReplicaSet
Create a ReplicaSet
```bash
kubectl apply -f rs.yaml
```

ReplicaSet is a controller that ensures a specified number of identical Pod replicas are running in a cluster at all times.

📈 Deployment
Create a Deployment
```bash
kubectl apply -f deploy.yaml
```

Deployment:
- manages ReplicaSets
- supports rolling updates
- simplifies scaling and version updates


🧑‍💻 Terminal View
![alt text](assets/terminal.png)

🐶 K9s
k9s is a terminal-based UI for Kubernetes that simplifies cluster management.
![alt text](assets/deploy-k9s.png)

Namespace view in k9s
![alt text](assets/namespace.png)

🔄 Deployment Update
After changing the image version and restarting the Deployment, Pods are updated automatically (rolling update):
![alt text](assets/deploy-update.png)


✅ Useful Tools:
- kubectl — Kubernetes CLI
- minikube — local Kubernetes cluster
- k9s — interactive terminal UI for Kubernetes

##### ReplicaSet:
![alt text](assets/replica-set.png)

##### Horizontal Pod Autoscaler (HPA):
![alt text](assets/pod-autoscaler.png)