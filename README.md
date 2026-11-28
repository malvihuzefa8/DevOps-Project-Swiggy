# 🍔 Swiggy Clone App — DevSecOps & Kubernetes CI/CD Pipeline

A full-stack food delivery web application inspired by Swiggy, built with **React.js** and **Node.js**, containerized with **Docker**, scanned for security vulnerabilities at every stage, and deployed automatically to **Kubernetes** using a **Jenkins CI/CD pipeline**.

---

## 📱 Features

- Browse restaurants and food menus
- Add and manage items in the cart
- Place orders and track order history
- Automated end-to-end DevSecOps pipeline with versioned container tags (`swiggy-v1`, `swiggy-v2`, `swiggy-v3`, ...)

---

## 🛠 Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React.js |
| **Backend** | Node.js, Express |
| **Containerization** | Docker (`huzefa2612/k8s:swiggy-v*`) |
| **Orchestration** | Kubernetes (`Deployment` + `NodePort` Service) |
| **CI/CD** | Jenkins Declarative Pipeline |
| **Security & Code Quality** | SonarQube, OWASP Dependency-Check, Trivy (FS & Image) |
| **Cloud & Infrastructure** | AWS EC2, Terraform |

---

## 🚀 CI/CD Pipeline Architecture

Every build in Jenkins executes the following automated stages:

1. **Clean Workspace** — Clears previous build artifacts (`cleanWs()`).
2. **Checkout from Git** — Pulls the latest source code from the `master` branch.
3. **Install Dependencies** — Installs exact Node dependencies via `npm ci`.
4. **OWASP FS Scan** — Checks project dependencies for known CVEs using OWASP Dependency-Check.
5. **SonarQube Analysis** — Performs static code analysis for bugs, code smells, and security hotspots.
6. **Quality Gate** — Enforces SonarQube quality standards before proceeding (`abortPipeline: true`).
7. **Trivy FS Scan** — Scans the repository filesystem for vulnerabilities and exposed secrets.
8. **Docker Build** — Builds the container image tagged with the build version (`huzefa2612/k8s:swiggy-v${BUILD_NUMBER}`).
9. **Trivy Image Scan** — Scans the built Docker image for OS and library vulnerabilities before pushing.
10. **Docker Push** — Pushes the verified versioned image to Docker Hub (`huzefa2612/k8s`).
11. **Deploy to Kubernetes** — Updates the image tag in `deployment.yaml`, applies the manifest (`kubectl apply -f deployment.yaml`), and verifies rollout status.

---

## 📁 Repository Structure

```text
DevOps-Project-Swiggy/
├── public/              # Static public assets
├── src/                 # React application source code
├── Dockerfile           # Container build instructions
├── deployment.yaml      # Kubernetes Deployment & NodePort Service manifest
├── jenkinsfile          # Jenkins CI/CD pipeline definition
├── package.json         # Project dependencies and scripts
└── README.md            # Project documentation
```

---

## ⚙️ Prerequisites & Jenkins Setup

To run this pipeline in your own environment, configure the following in **Jenkins**:

1. **Tools (`Manage Jenkins > Tools`)**:
   - `jdk21` — OpenJDK 21
   - `node23` — Node.js 23
   - `sonar-scanner` — SonarQube Scanner CLI
   - `DP-Check` — OWASP Dependency-Check
   - `docker` — Docker CLI

2. **Credentials (`Manage Jenkins > Credentials`)**:
   - `Sonar-token` — Secret text (SonarQube authentication token)
   - `docker-creds` — Username & Password (Docker Hub credentials for `huzefa2612`)
   - `k8s-creds` — Secret file (Kubernetes `kubeconfig` file)

---

## 🐳 Run Locally with Docker

```bash
# Build the Docker image
docker build -t huzefa2612/k8s-project-repo:swiggy-v1 .

# Run the container locally
docker run -d --name swiggy -p 3000:3000 huzefa2612/k8s-project-repo:swiggy-v1
```

Access the app at `http://localhost:3000`.

---

## ☸️ Deploy Manually to Kubernetes

```bash
# Apply Deployment and Service
kubectl apply -f deployment.yaml

# Check Pods and Service status
kubectl get pods,svc
```

Access the application via `http://<Worker-Node-Public-IP>:30007` (ensure port `30007` is open in your cloud Security Group).
