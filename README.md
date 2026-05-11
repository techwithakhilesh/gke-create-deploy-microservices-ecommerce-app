# Deploy Microservices Application on GKE (Google Kubernetes Engine)

This guide explains how to:

- Create a GKE Cluster
- Connect Kubernetes CLI (`kubectl`)
- Clone the application code
- Deploy the application
- Monitor pods
- Access the application using External IP

---

# Prerequisites

Before starting, ensure you have:

- A Google Cloud Account
- Billing Enabled
- Google Cloud SDK Installed
- kubectl Installed
- GKE API Enabled

Official Links:

- [Google Cloud SDK](https://cloud.google.com/sdk/docs/install?utm_source=chatgpt.com)
- [GKE Documentation](https://cloud.google.com/kubernetes-engine/docs?utm_source=chatgpt.com)
- [kubectl Installation Guide](https://kubernetes.io/docs/tasks/tools/?utm_source=chatgpt.com)

---

# Step 1 — Create the GKE Cluster and Connect

## Login to Google Cloud

```bash
gcloud auth login
```

---

## Set Project ID

```bash
gcloud config set project YOUR_PROJECT_ID
```

Example:

```bash
gcloud config set project my-gke-project
```

---

## Enable Kubernetes Engine API

```bash
gcloud services enable container.googleapis.com
```

---

## Create the GKE Cluster

```bash
gcloud container clusters create demo-cluster \
  --zone asia-south1-a \
  --num-nodes 2
```

### Explanation

| Parameter | Description |
|---|---|
| demo-cluster | Cluster Name |
| asia-south1-a | Cluster Zone |
| --num-nodes 2 | Creates 2 Worker Nodes |

---

## Connect kubectl to the Cluster

```bash
gcloud container clusters get-credentials demo-cluster \
  --zone asia-south1-a
```

---

## Verify Cluster Connection

```bash
kubectl get nodes
```

Expected Output:

```bash
NAME                                       STATUS   ROLES    AGE   VERSION
gke-demo-cluster-default-pool-xxxxxx      Ready    <none>   5m    v1.xx.x
```

---

# Step 2 — Clone the Application Code

## Clone Repository

```bash
git clone https://github.com/DevSecOpsG/cd-k8.git
```

---

## Move into Project Directory

```bash
cd cd-k8
```

---

## Original Google Repository

Originally based on:

```bash
git clone https://github.com/GoogleCloudPlatform/microservices-demo.git

cd microservices-demo
```

Official Repository:

- [Google Microservices Demo Repository](https://github.com/GoogleCloudPlatform/microservices-demo?utm_source=chatgpt.com)

---

# Step 3 — Deploy the Application on GKE

Run the following command to deploy all Kubernetes resources:

```bash
kubectl apply -f ./release/kubernetes-manifests.yaml
```

---

## What This Creates

The manifest deploys:

- Deployments
- Services
- Configurations
- Frontend
- Backend Microservices

---

## Verify Deployments

```bash
kubectl get deployments
```

---

## Verify Services

```bash
kubectl get services
```

---

# Step 4 — Monitor Pods

Watch all pods in real time:

```bash
kubectl get pods -w
```

### Explanation

| Command | Purpose |
|---|---|
| kubectl get pods | List Pods |
| -w | Watch Continuously |

---

## Expected Status

Wait until all pods become:

```bash
Running
```

Example:

```bash
frontend-xxxxxxx              1/1     Running
checkoutservice-xxxxxxx      1/1     Running
paymentservice-xxxxxxx       1/1     Running
```

---

# Step 5 — Find the External IP Address

Run:

```bash
kubectl get service frontend-external
```

Example Output:

```bash
NAME                 TYPE           CLUSTER-IP      EXTERNAL-IP      PORT(S)
frontend-external    LoadBalancer   10.xx.xx.xx     34.xx.xx.xx      80:xxxxx/TCP
```

---

## Get Only the External IP

```bash
kubectl get service frontend-external | awk '{print $4}'
```

Example Output:

```bash
34.xx.xx.xx
```

---

# Open the Application

Copy the External IP and open in browser:

```bash
http://EXTERNAL_IP
```

Example:

```bash
http://34.xx.xx.xx
```

---

# Useful Kubernetes Commands

## Check Pods

```bash
kubectl get pods
```

---

## Check Services

```bash
kubectl get svc
```

---

## Check Deployments

```bash
kubectl get deployments
```

---

## Describe Pod

```bash
kubectl describe pod POD_NAME
```

---

## View Logs

```bash
kubectl logs POD_NAME
```

---

# Delete the Application

```bash
kubectl delete -f ./release/kubernetes-manifests.yaml
```

---

# Delete the GKE Cluster

```bash
gcloud container clusters delete demo-cluster \
  --zone asia-south1-a
```

---

# Architecture Overview

```text
User Browser
      ↓
Load Balancer
      ↓
Frontend Service
      ↓
Microservices
      ↓
Redis / Database
```

---

# Common Issues

## Pods Stuck in Pending

Possible reasons:

- Insufficient CPU/Memory
- Node Pool Issues
- Wrong Image Pull

Check:

```bash
kubectl describe pod POD_NAME
```

---

## External IP Pending

Wait a few minutes:

```bash
kubectl get svc
```

---

# Recommended Production Improvements

- Use Regional Cluster
- Enable Autoscaling
- Use HTTPS Ingress
- Enable Monitoring & Logging
- Configure Workload Identity
- Use Separate Namespaces
- Add Resource Limits

---

# References

- [Google Kubernetes Engine Docs](https://cloud.google.com/kubernetes-engine/docs?utm_source=chatgpt.com)
- [Kubernetes Official Documentation](https://kubernetes.io/docs/home/?utm_source=chatgpt.com)
- [Microservices Demo Repository](https://github.com/GoogleCloudPlatform/microservices-demo?utm_source=chatgpt.com)# gke-create-deploy-microservices-ecommerce-app
