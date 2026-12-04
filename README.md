# CI/CD & GitOps Pipeline – Hello World Application

**DevOps Final Project | Peter Penhas Shulman**

## Project Overview

This project demonstrates an end-to-end CI/CD and GitOps workflow for deploying a containerized Python Flask application to a Kubernetes cluster.

The solution automates application building, security scanning, Docker image publishing, Kubernetes manifest updates, and application deployment using Jenkins, Docker, Trivy, Kubernetes, and Argo CD.

The project demonstrates how application code changes can be automatically built, scanned, published, and deployed through a GitOps workflow.

## Architecture

The deployment workflow:

1. Jenkins retrieves application source code from GitHub.
2. Jenkins builds a Docker image.
3. Trivy scans the image for security vulnerabilities.
4. Jenkins pushes the image to Docker Hub.
5. Jenkins updates the Kubernetes Deployment manifest with the new image tag.
6. Jenkins commits and pushes the updated manifest to GitHub.
7. Argo CD detects the repository change.
8. Argo CD synchronizes the desired state with Kubernetes.
9. Kubernetes deploys the updated application.

## Technologies Used

| Technology | Purpose |
|---|---|
| Linux | Host environment |
| Git & GitHub | Source control and GitOps repository |
| Jenkins | CI/CD automation |
| Docker | Containerization |
| Docker Hub | Container image registry |
| Trivy | Container image security scanning |
| Kubernetes (k3s) | Container orchestration |
| Argo CD | GitOps continuous delivery |
| Python | Application programming language |
| Flask | Web application framework |
| YAML | Kubernetes configuration |

## Repository Structure

text
Final_Project/
├── app/
│   ├── app.py
│   └── requirements.txt
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── Dockerfile
├── Jenkinsfile
├── .gitignore
└── README.md


## Application

The application is developed using Python and Flask.

It exposes an HTTP endpoint on port `5000`.

Current application response:

text
Hello World - CI CD Deployment v5


## Docker

The application is packaged using Docker.

The Dockerfile includes:

- Python 3.12 slim base image.
- Installation of application dependencies.
- System package updates.
- A dedicated non-root application user.
- Application startup configuration.

The application runs as a non-root user to improve container security.

## Jenkins CI/CD Pipeline

The Jenkins pipeline consists of the following stages:

### 1. Git Clone
Retrieves the latest application source code from GitHub.

### 2. Prepare Image Tag
Generates a unique Docker image tag based on the Jenkins build number.

Example:

text
penhass9/hello-world:v5


### 3. Docker Build
Builds the application Docker image.

### 4. Trivy Security Scan
Scans the Docker image for HIGH and CRITICAL vulnerabilities.

The pipeline uses:

bash
trivy image --ignore-unfixed --severity HIGH,CRITICAL --exit-code 1


The pipeline fails if the scan detects vulnerabilities matching the configured severity criteria.

### 5. Docker Push
Authenticates with Docker Hub and pushes the image to the registry.

Credentials are securely managed through Jenkins Credentials.

### 6. GitOps Update
Updates the Docker image tag in:

k8s/deployment.yaml

Jenkins commits the updated Kubernetes manifest.

### 7. Git Push
Pushes the GitOps commit back to the GitHub repository.

## GitOps with Argo CD

Argo CD continuously monitors the GitHub repository.

Application configuration:

- Repository: `https://github.com/penhass9/Final_Project.git`
- Branch: `main`
- Path: `k8s`
- Destination: Kubernetes cluster
- Namespace: `hello-world`

Automated synchronization is enabled, including:

- Auto-Sync
- Prune
- Self-Heal

When Jenkins updates the deployment manifest, Argo CD detects the change and synchronizes Kubernetes with the desired state defined in Git.

## Kubernetes Deployment

The application runs in the `hello-world` namespace.

Deployment configuration:

| Setting | Value |
|---|---|
| Deployment | hello-world |
| Replicas | 2 |
| Container Port | 5000 |
| Image | penhass9/hello-world:v5 |
| Service Type | NodePort |
| NodePort | 30082 |
| Namespace | hello-world |

### Verify Deployment

bash
kubectl get deployments -n hello-world
kubectl get pods -n hello-world -o wide
kubectl get services -n hello-world


### Test Application

bash
curl http://<NODE-IP>:30082


Expected response:

text
Hello World - CI CD Deployment v5


## Project Validation

The final end-to-end pipeline execution completed successfully.

| Component | Result |
|---|---|
| Jenkins Pipeline | SUCCESS |
| Docker Build | SUCCESS |
| Trivy Security Scan | 0 vulnerabilities detected |
| Docker Hub Push | SUCCESS |
| GitOps Manifest Update | SUCCESS |
| GitHub Push | SUCCESS |
| Argo CD Sync Status | Synced |
| Argo CD Health Status | Healthy |
| Kubernetes Pods | 2/2 Running |
| Deployed Image | v5 |
| Application HTTP Test | SUCCESS |

### Final Docker Image

penhass9/hello-world:v5

## Security Considerations

- Container image vulnerability scanning with Trivy.
- Application runs as a non-root user.
- Jenkins credentials are stored in Jenkins Credentials Manager.
- Docker image scanning is integrated into the CI/CD pipeline.
- Deployment updates are performed through GitOps.
- The pipeline prevents publishing and deployment updates when the configured security scan fails.

## Key Learning Outcomes

Through this project, I gained hands-on experience with:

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

Junior DevOps Engineer

- GitHub: https://github.com/penhass9
- Docker Hub: https://hub.docker.com/u/penhass9
- LinkedIn: https://linkedin.com/in/peter-penhas-shulman-ba5804356
