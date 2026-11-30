# Kubernetes Deployment on Minikube: Deployments, Services, Scaling and Self-Healing

This project demonstrates how to package a static web page in an Nginx container and run it on a local Kubernetes cluster using Minikube.

It covers Kubernetes Deployments, Pods, Services, scaling, self-healing, and troubleshooting a local image-pull issue.

## Project objectives

- Build a Docker image containing a custom Nginx web page.
- Make the image available inside Minikube.
- Deploy the application with two replicas.
- Expose the Pods through a NodePort Service.
- Scale the Deployment and observe Kubernetes self-healing.

## Architecture

```mermaid
flowchart TD
    B[Docker build: k8s-app] --> IMG[Local container image]
    IMG -->|minikube image load| MK[Minikube cluster]
    MK --> D[Deployment: 2 replicas]
    D --> RS[ReplicaSet]
    RS --> P1[Pod 1: Nginx]
    RS --> P2[Pod 2: Nginx]
    C[Browser / client] --> S[NodePort Service]
    S --> P1
    S --> P2
```

The Deployment manages the desired number of Pods through a ReplicaSet. The Service provides a stable network endpoint and distributes requests to matching Pods.

## Technology stack

- Docker
- Kubernetes
- Minikube
- kubectl
- Nginx
- HTML

## Project structure

```text
.
├── Dockerfile
├── index.html
├── deployment.yaml
├── service.yaml
└── README.md
```

## Implementation

### 1. Build the Docker image

The Dockerfile uses the lightweight `nginx:alpine` base image and copies the static page into Nginx's web root.

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

Build the image:

```bash
docker build -t k8s-app:latest .
```

### 2. Make the image available to Minikube

Because this exercise uses a locally built image rather than pulling it from a public registry, load it into Minikube:

```bash
minikube image load k8s-app:latest
```

The Deployment uses `imagePullPolicy: Never`. Kubernetes therefore expects the image to already be available in the node's local image store; it will not try to download it from a registry.

### 3. Deploy the application

Apply the Deployment manifest:

```bash
kubectl apply -f deployment.yaml
```

The manifest defines:

- Deployment name: `k8s-app-deployment`
- Desired replicas: 2
- Container image: `k8s-app:latest`
- Container port: 80
- Image pull policy: `Never`

Check the rollout and Pods:

```bash
kubectl rollout status deployment/k8s-app-deployment
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
```

### 4. Expose the application with a Service

Apply the NodePort Service:

```bash
kubectl apply -f service.yaml
kubectl get service k8s-app-service
```

The Service selects Pods with the label `app: k8s-app` and maps Service port 80 to container port 80. The manifest requests NodePort 30080.

Open the service using Minikube:

```bash
minikube service k8s-app-service --url
```

Use the URL returned by Minikube in a browser. Depending on the Minikube driver and host environment, you may need to keep the Minikube tunnel or network access available while testing.

### 5. Scale the application

Increase the desired replica count from two to five:

```bash
kubectl scale deployment/k8s-app-deployment --replicas=5
kubectl get pods
```

The Deployment controller updates the desired state and the ReplicaSet creates additional Pods.

To make five replicas the persistent desired configuration, update `spec.replicas` in `deployment.yaml` to 5 and apply the manifest again.

### 6. Demonstrate self-healing

List the Pods and choose one Pod name:

```bash
kubectl get pods
```

Delete one Pod:

```bash
kubectl delete pod POD_NAME
```

Then watch the Pods:

```bash
kubectl get pods -w
```

The ReplicaSet notices that the actual number of Pods is below the Deployment's desired count and creates a replacement. This demonstrates Kubernetes reconciliation and self-healing.

## Kubernetes concepts demonstrated

| Concept | What it does in this project |
|---|---|
| Deployment | Declares the desired application state and manages rollout |
| ReplicaSet | Keeps the requested number of matching Pods running |
| Pod | Runs the Nginx container |
| Service | Provides a stable endpoint for matching Pods |
| NodePort | Exposes the Service on a port on the Minikube node |
| Scaling | Changes the desired number of application replicas |
| Self-healing | Replaces a deleted Pod to restore the desired replica count |

## Troubleshooting

### ImagePullBackOff or ErrImageNeverPull

This project uses a local image with `imagePullPolicy: Never`. If the image is missing from Minikube, the Pod cannot start.

Check that the image exists in Minikube:

```bash
minikube image ls | grep k8s-app
```

If it is missing, rebuild and load it:

```bash
docker build -t k8s-app:latest .
minikube image load k8s-app:latest
```

Inspect the Pod events:

```bash
kubectl describe pod POD_NAME
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Pod is not ready or keeps restarting

Inspect the Pod and its logs:

```bash
kubectl describe pod POD_NAME
kubectl logs POD_NAME
```

### Service is not reachable

Check the Service selector, endpoints, and Minikube status:

```bash
kubectl get service k8s-app-service
kubectl get endpoints k8s-app-service
kubectl get pods --show-labels
minikube status
```

Confirm that the Service selector matches the Pod labels and that the Pods are Ready.

## Evidence and reproducibility

The Dockerfile, sample HTML page, Deployment manifest, and Service manifest are included in this repository so the exercise can be reproduced. The manifests have been added to the repository based on the configuration described in the original project notes; compare them with your original local lab files if you want the repository to reflect the exact historical run.

## Possible improvements

- Add readiness and liveness probes.
- Define CPU and memory requests and limits.
- Use a registry-hosted, versioned image for a cluster that cannot access a local image store.
- Add a ConfigMap for environment-specific configuration.
- Add Ingress and TLS for a more production-like access pattern.
- Add Helm or Kustomize for reusable deployments.
- Add automated manifest validation to a CI workflow.

## Skills demonstrated

- Docker image creation
- Kubernetes Deployments, ReplicaSets, Pods and Services
- Minikube image management
- NodePort networking
- Scaling and rollout inspection
- Kubernetes self-healing
- Pod and Service troubleshooting

## Key learning

Kubernetes works by continuously reconciling the actual cluster state with the desired state declared in resources such as Deployments. A Service provides a stable way to reach a changing set of Pods, while ReplicaSets help ensure the requested number of Pods remains available.
