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
| Helm | Kubernetes package management and multi-environment deployment |
| Python | Application programming language |
| Flask | Web application framework |
| YAML | Kubernetes configuration |

## Repository Structure
Final_Project/
├── app/
│   ├── app.py
│   └── requirements.txt
├── helm/
│   ├── templates/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── _helpers.tpl
│   │   └── tests/
│   │       └── test-connection.yaml
│   ├── Chart.yaml
│   ├── values.yaml
│   ├── values-dev.yaml
│   ├── values-stage.yaml
│   └── values-prod.yaml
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

```text
Hello World - CI CD Deployment v6
```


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

penhass9/hello-world:v8


### 3. Docker Build
Builds the application Docker image.

### 4. Trivy Security Scan
Scans the Docker image for HIGH and CRITICAL vulnerabilities.

The pipeline uses:

```bash
trivy image --ignore-unfixed --severity HIGH,CRITICAL --exit-code 1
```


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
| Image | penhass9/hello-world:v8 |
| Service Type | NodePort |
| NodePort | 30082 |
| Namespace | hello-world |

### Verify Deployment

```bash
kubectl get deployments -n hello-world
kubectl get pods -n hello-world -o wide
kubectl get services -n hello-world
```


### Test Application

```bash
curl http://<NODE-IP>:30082
```


Expected response:

```text
Hello World - CI CD Deployment v6
```

## Helm – Multi-Environment Deployment

Helm is used to package and manage the Hello World application on Kubernetes.

The project includes a reusable Helm Chart with separate configuration files for three environments: Development, Staging, and Production.

### Helm Chart Structure

- `Chart.yaml` – Chart metadata and application version.
- `values.yaml` – Default deployment configuration.
- `values-dev.yaml` – Development environment configuration.
- `values-stage.yaml` – Staging environment configuration.
- `values-prod.yaml` – Production environment configuration.
- `templates/` – Kubernetes Deployment, Service, and connection test templates.

### Environment Configuration

| Environment | Replicas | Helm NodePort | Configuration |
|---|---:|---:|---|
| Development | 1 | 30083 | values-dev.yaml |
| Staging | 2 | 30084 | values-stage.yaml |
| Production | 2 | 30085 | values-prod.yaml |

All environments use the Docker image `penhass9/hello-world:v8`.

### Helm Validation

Validate the Helm Chart:

```bash
helm lint helm
```


Render the Development configuration:

```bash
helm template hello-world-dev helm -n hello-world-dev -f helm/values-dev.yaml
```


Render the Staging configuration:

```bash
helm template hello-world-stage helm -n hello-world-stage -f helm/values-stage.yaml
```


Render the Production configuration:

```bash
helm template hello-world-prod helm -n hello-world-prod -f helm/values-prod.yaml
```


### Helm Installation Examples

Install the Development release:

```bash
helm install hello-world-dev helm -n hello-world-dev --create-namespace -f helm/values-dev.yaml
```


Upgrade an existing release:

```bash
helm upgrade hello-world-dev helm -n hello-world-dev -f helm/values-dev.yaml
```


The same commands can be adapted for Staging and Production by changing the release name, namespace, and values file.

**Note:** The active Production deployment in this project is managed by Argo CD in the `hello-world` namespace. The Helm Production configuration is maintained and validated separately; it is not installed over the Argo CD-managed resources.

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
| Deployed Image | v8 |
| Application HTTP Test | SUCCESS |

### Final Docker Image

penhass9/hello-world:v8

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

## Project Screenshots

### Jenkins CI/CD Pipeline
![Jenkins Pipeline](docs/screenshots/jenkins-pipeline.png)

### Argo CD – GitOps Application
![Argo CD Application](docs/screenshots/argocd-application.png)

### Kubernetes Resources
![Kubernetes Resources](docs/screenshots/kubernetes-resources.png)

### Trivy Security Scan
![Trivy Security Scan](docs/screenshots/trivy-security-scan.png)

### Docker Hub Repository
![Docker Hub Image](docs/screenshots/dockerhub-image.png)

### GitHub Repository Structure
![GitHub Repository](docs/screenshots/github-repository.png)

### Local Docker Images
![Docker Images](docs/screenshots/docker-image-local.png)

### Running Application
![Application Browser](docs/screenshots/application-browser.png)
