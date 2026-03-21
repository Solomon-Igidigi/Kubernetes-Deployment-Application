# 🚀 Kubernetes Deployment App (Project 3)

## Overview

This project demonstrates how to deploy a containerized application on Kubernetes using Minikube. It showcases core Kubernetes concepts such as Deployments, Services, scaling, and self-healing.

---

## Technologies Used

* Docker
* Kubernetes (Minikube)
* kubectl
* Nginx (custom container)

---

## Project Structure

```
k8s-app/
├── Dockerfile
├── index.html
├── deployment.yaml
└── service.yaml
```

---

## Steps Performed

### 1. Built Docker Image

Created a custom Nginx image serving a simple HTML page.

```bash
docker build -t k8s-app .
```

---

### 2. Loaded Image into Minikube

```bash
minikube image load k8s-app
```

---

### 3. Created Deployment

```bash
kubectl apply -f deployment.yaml
```

* Configured 2 replicas
* Used `imagePullPolicy: Never` for local image

---

### 4. Exposed Application via Service

```bash
kubectl apply -f service.yaml
```

* Used NodePort to expose the app externally

---

### 5. Accessed the Application

```bash
minikube service k8s-app-service
```

---

### 6. Scaled the Application

```bash
kubectl scale deployment k8s-app-deployment --replicas=5
```

---

### 7. Tested Self-Healing

Deleted a pod and observed automatic recreation:

```bash
kubectl delete pod <pod-name>
```

---

## Key Concepts Learned

* Kubernetes architecture (Deployment → ReplicaSet → Pods)
* Container orchestration
* Service-based networking
* Scaling and load balancing
* Self-healing systems
* Troubleshooting (`ImagePullBackOff`)

---

## Challenges Faced

* Encountered `ImagePullBackOff` error due to local image not being available in Minikube
* Resolved by loading the image using:

  ```bash
  minikube image load k8s-app
  ```

---

## Outcome

Successfully deployed and managed a containerized application in Kubernetes with scaling and fault tolerance capabilities.

--
