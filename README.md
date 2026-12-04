# Final_Project
DevOps Final Project - CI/CD &amp; GitOps

# CI/CD & GitOps Pipeline – Hello World Application

## Project Overview

This project demonstrates an end-to-end CI/CD and GitOps workflow for deploying a containerized Python Flask application to a Kubernetes cluster.

The pipeline automates application building, security scanning, Docker image publishing, GitOps manifest updates, and Kubernetes deployment synchronization using Argo CD.

The application displays a simple:

**Hello World**

message.

## Architecture

The project uses the following workflow:

1. Jenkins retrieves the application source code from GitHub.
2. Jenkins builds a Docker image.
3. Trivy scans the image for security vulnerabilities.
4. Jenkins pushes the image to Docker Hub.
5. Jenkins updates the Kubernetes Deployment manifest in GitHub with the new image tag.
6. Argo CD detects the Git repository change.
7. Argo CD synchronizes the desired state with the Kubernetes cluster.
8. Kubernetes deploys the updated application.

## Technologies Used

| Technology | Purpose |
|---|---|
| Linux | Host environment |
| Git & GitHub | Source control and GitOps repository |
| Jenkins | CI/CD automation |
| Docker | Containerization |
| Docker Hub | Container image registry |
| Trivy | Container image vulnerability scanning |
| Kubernetes (k3s) | Container orchestration |
| Argo CD | GitOps continuous delivery |
| Python | Application programming language |
| Flask | Web application framework |
| YAML | Kubernetes configuration |

## Repository Structure

Final_Project/
│
├── app/
│   ├── app.py
│   └── requirements.txt
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
├── Dockerfile
├── Jenkinsfile
└── README.md


## Application

The application is built using Python and Flask.

It serves a simple HTTP response:

text
Hello World


The application listens on port `5000` inside the container.

## Docker

The application is packaged using Docker.

The Dockerfile includes:

- Python 3.12 slim base image.
- Installation of application dependencies.
- System package updates.
- A dedicated non-root application user.
- Application startup configuration.

The application runs as a non-root user for improved container security.

## Jenkins CI/CD Pipeline

The Jenkins pipeline consists of the following stages:

### 1. Git Clone
Retrieves the source code from the GitHub repository.

### 2. Prepare Image Tag
Generates a unique Docker image tag based on the Jenkins build number.

Example:

penhass9/hello-world:v4


### 3. Docker Build
Builds the application Docker image.

### 4. Trivy Scan
Scans the Docker image for HIGH and CRITICAL vulnerabilities.

The pipeline is configured to fail when fixable vulnerabilities at these severity levels are detected.

### 5. Docker Push
Authenticates with Docker Hub and pushes the image to the registry.

Credentials are securely stored in Jenkins Credentials.

### 6. GitOps Update
Updates the image tag in:

k8s/deployment.yaml


Jenkins commits the updated Kubernetes manifest.

### 7. Git Push
Pushes the GitOps commit back to the GitHub repository.

## GitOps with Argo CD

Argo CD continuously monitors the GitHub repository.

The Argo CD application is configured with:

- Repository: `https://github.com/penhass9/Final_Project.git`
- Branch: `main`
- Path: `k8s`
- Destination: Kubernetes cluster
- Namespace: `hello-world`

Automated synchronization is enabled, including:

- Auto-Sync
- Prune
- Self-Heal

When Jenkins updates the deployment manifest, Argo CD detects the change and synchronizes Kubernetes automatically.

## Kubernetes Deployment

The application runs in the `hello-world` namespace.

Deployment configuration:

- Deployment name: `hello-world`
- Replicas: 2
- Container port: 5000
- Docker image: `penhass9/hello-world`
- Service type: NodePort
- NodePort: `30082`

### Verify Deployment

bash
kubectl get deployments -n hello-world


bash
kubectl get pods -n hello-world -o wide


bash
kubectl get services -n hello-world


### Test Application

bash
curl http://<NODE-IP>:30082

Expected response:

text
Hello World


## Project Validation

The final pipeline execution completed successfully.

| Component | Result |
|---|---|
| Jenkins Pipeline | SUCCESS |
| Docker Build | SUCCESS |
| Trivy Security Scan | PASSED |
| Docker Hub Push | SUCCESS |
| GitOps Manifest Update | SUCCESS |
| GitHub Push | SUCCESS |
| Argo CD Sync Status | Synced |
| Argo CD Health Status | Healthy |
| Kubernetes Deployment | 2/2 Ready |
| Application HTTP Test | Hello World |

### Final Docker Image

penhass9/hello-world:v4

## Security Considerations

- Container image vulnerability scanning with Trivy.
- Application runs as a non-root user.
- Jenkins credentials are stored in the Jenkins Credentials Manager.
- Docker image scanning is integrated into the CI/CD pipeline.
- The pipeline prevents deployment updates when the configured security scan fails.

## Key Learning Outcomes

Through this project, I gained practical experience with:

- Building CI/CD pipelines using Jenkins.
- Creating and managing Docker images.
- Scanning container images with Trivy.
- Managing source code with Git and GitHub.
- Automating GitOps workflows.
- Deploying applications to Kubernetes.
- Managing Kubernetes manifests using YAML.
- Implementing continuous delivery with Argo CD.
- Troubleshooting real-world DevOps deployment issues.

## Author

**Peter Penhas Shulman**

Junior DevOps Engineer – Hands-on Final Project

GitHub: https://github.com/penhass9

Docker Hub: https://hub.docker.com/u/penhass9

LinkedIn: https://linkedin.com/in/peter-penhas-shulman-ba5804356
