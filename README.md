# ☁️ Cloud-Native E-Commerce Platform on GCP

> A production-grade, microservices-based e-commerce application deployed on **Google Kubernetes Engine (GKE)** with full **DevSecOps**, **GitOps**, and **OpenTelemetry** observability.

**Author:** Swetharca Chinmai  
**Contact:** [aayuswetharca@gmail.com](mailto:aayuswetharca@gmail.com)  
**GitHub:** [https://github.com/swetharca14/cloud-native-ecommerce-gcp](https://github.com/swetharca14/cloud-native-ecommerce-gcp)

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Microservices](#-microservices)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Getting Started](#-getting-started)
- [CI/CD Pipeline](#-cicd-pipeline)
- [GitOps with Argo CD](#-gitops-with-argo-cd)
- [Observability](#-observability)
- [Running Tests](#-running-tests)
- [Cleanup](#-cleanup)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🧭 Overview

This project implements a **cloud-native e-commerce platform** built on microservices architecture and deployed on **Google Cloud Platform (GCP)**. It demonstrates modern DevOps practices including:

- Infrastructure as Code with **Terraform**
- Continuous delivery via **GitHub Actions**
- GitOps-driven deployments with **Argo CD**
- End-to-end observability using **OpenTelemetry**, **Prometheus**, and **Grafana**
- Security-first DevSecOps with **SonarQube** and **Google Artifact Analysis**

The platform is based on the [OpenTelemetry Demo](https://opentelemetry.io/docs/demo/) and adapted for a production-ready GKE deployment with custom DevSecOps tooling.

---

## 🛠️ Tech Stack

| Category | Tools / Services |
|---|---|
| **Cloud** | Google Cloud Platform (GCP) |
| **Container Orchestration** | Google Kubernetes Engine (GKE) |
| **Infrastructure as Code** | Terraform |
| **Containerization** | Docker, Docker Compose |
| **CI/CD** | GitHub Actions |
| **GitOps** | Argo CD |
| **Code Quality** | SonarQube |
| **Vulnerability Scanning** | Google Artifact Analysis |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Jaeger |
| **Messaging** | Apache Kafka |
| **Cache / Storage** | Valkey (Redis-compatible) |
| **Ingress** | Envoy Proxy, NGINX |
| **Feature Flags** | flagd |
| **Package Management** | Helm |
| **Languages** | Java, Go, Python, C#, Kotlin, Ruby, Rust, PHP, TypeScript/Next.js |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     GitHub Actions CI/CD                    │
│   Build → Test → SonarQube → Scan → Push to Artifact Reg.  │
└───────────────────────┬─────────────────────────────────────┘
                        │ GitOps (Argo CD)
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                 Google Kubernetes Engine (GKE)              │
│                                                             │
│  ┌──────────┐   ┌──────────┐   ┌────────────────────────┐  │
│  │ Frontend │──▶│  Envoy   │──▶│     Microservices       │  │
│  │ (Next.js)│   │  Proxy   │   │  (Ad, Cart, Checkout,  │  │
│  └──────────┘   └──────────┘   │  Payment, Catalog, etc.)│  │
│                                └───────────┬────────────┘  │
│  ┌───────────────────────────────────────┐ │               │
│  │  Observability Stack                  │ │               │
│  │  OTel Collector → Prometheus → Grafana│◀┘               │
│  │  Jaeger (Tracing) / OpenSearch (Logs) │                 │
│  └───────────────────────────────────────┘                 │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐               │
│  │  Kafka   │   │  Valkey  │   │   flagd  │               │
│  │(Messaging│   │  (Cache) │   │(Feat.Flg)│               │
│  └──────────┘   └──────────┘   └──────────┘               │
└─────────────────────────────────────────────────────────────┘
          │
          ▼ Terraform provisions GKE, VPC, IAM, Storage
```

### How It Works

1. **Infrastructure Provisioning** — Terraform provisions a GKE cluster, VPC, service accounts, IAM roles, and Cloud Storage buckets.
2. **CI/CD Pipeline** — GitHub Actions builds, tests, scans, and pushes Docker images to Google Artifact Registry on every push or pull request.
3. **GitOps Deployment** — Argo CD continuously reconciles Kubernetes manifests from the GitHub repo onto the GKE cluster, enabling automated rollouts and rollbacks.
4. **Networking** — Envoy proxy handles internal service routing; external traffic enters via Google Cloud Load Balancer.
5. **Observability** — OpenTelemetry agents instrument each service and feed traces, metrics, and logs to the centralized collector stack.

---

## 🧩 Microservices

The platform is composed of the following independently deployable services:

| Service | Language | Description |
|---|---|---|
| **Frontend** | TypeScript / Next.js | Web storefront — product listing, cart, checkout |
| **Frontend Proxy** | Envoy | Reverse proxy and API gateway |
| **Ad Service** | Java | Serves contextual product ads |
| **Cart Service** | C# / .NET | Manages user shopping carts (backed by Valkey) |
| **Checkout Service** | Go | Orchestrates the order checkout flow |
| **Product Catalog** | Go | Serves the product inventory via gRPC |
| **Recommendation** | Python | Suggests related products |
| **Payment Service** | Node.js | Processes payment transactions |
| **Shipping Service** | Rust | Calculates shipping quotes and tracking |
| **Email Service** | Ruby | Sends order confirmation emails |
| **Currency Service** | C++ | Converts prices across supported currencies |
| **Accounting Service** | C# / .NET | Processes order events from Kafka |
| **Fraud Detection** | Kotlin | Detects fraudulent orders via Kafka events |
| **Quote Service** | PHP | Provides shipping cost quotes |
| **Image Provider** | Nginx | Serves static product images |
| **Load Generator** | Python / Locust | Simulates realistic user traffic |
| **flagd** | — | OpenFeature-compliant feature flag service |
| **Kafka** | — | Event streaming backbone |
| **Valkey** | — | Redis-compatible in-memory cache |

All services communicate via **gRPC** (defined in [`pb/demo.proto`](pb/demo.proto)) and are instrumented with **OpenTelemetry**.

---

## 📁 Project Structure

```
.
├── kubernetes/                  # Kubernetes manifests (per-service deploy + svc)
│   ├── accounting/
│   ├── ad/
│   ├── cart/
│   ├── checkout/
│   ├── frontend/
│   ├── frontendproxy/
│   ├── kafka/
│   ├── valkey/
│   ├── ...
│   ├── complete-deploy.yaml     # Single-file full cluster deployment
│   └── serviceaccount.yaml
├── src/                         # Microservice source code
│   ├── accounting/              # C# / .NET
│   ├── ad/                      # Java
│   ├── cart/                    # C# / .NET
│   ├── checkout/                # Go
│   ├── currency/                # C++
│   ├── email/                   # Ruby
│   ├── flagd/                   # Feature flag config
│   ├── flagd-ui/                # Next.js feature flag management UI
│   ├── fraud-detection/         # Kotlin
│   ├── frontend/                # Next.js storefront
│   ├── frontend-proxy/          # Envoy proxy config
│   ├── grafana/                 # Grafana dashboards & provisioning
│   ├── image-provider/          # Nginx static image server
│   ├── kafka/                   # Kafka setup
│   ├── load-generator/          # Locust load testing
│   ├── otel-collector/          # OpenTelemetry Collector config
│   ├── payment/                 # Node.js
│   ├── product-catalog/         # Go
│   ├── prometheus/              # Prometheus config
│   ├── quote/                   # PHP
│   ├── react-native-app/        # Mobile client (iOS & Android)
│   ├── recommendation/          # Python
│   └── shipping/                # Rust
├── test/
│   └── tracetesting/            # Trace-based integration tests (Tracetest)
├── pb/
│   └── demo.proto               # Shared gRPC service definitions
├── docker-compose.yml           # Full local dev environment
├── docker-compose.minimal.yml   # Minimal local dev environment
├── CHANGELOG.md
├── CONTRIBUTING.md
└── LICENSE
```

---

## ✅ Prerequisites

Ensure the following tools are installed before getting started:

- [Google Cloud SDK (`gcloud`)](https://cloud.google.com/sdk/docs/install)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Terraform](https://developer.hashicorp.com/terraform/install) (>= 1.3)
- [Helm](https://helm.sh/docs/intro/install/) (>= 3.x)
- [Docker](https://docs.docker.com/get-docker/) & Docker Compose
- A GCP project with billing enabled

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/swetharca14/cloud-native-ecommerce-gcp.git
cd cloud-native-ecommerce-gcp
```

### 2. Authenticate with GCP

```bash
gcloud auth login
gcloud config set project YOUR_PROJECT_ID
gcloud auth configure-docker
```

### 3. Run Locally with Docker Compose

To spin up the full stack locally (great for development):

```bash
docker compose up --build
```

For a lighter local setup using only core services:

```bash
docker compose -f docker-compose.minimal.yml up --build
```

Once running, access the storefront at: **http://localhost:8080**

### 4. Provision GKE Cluster with Terraform

```bash
cd infra/terraform
terraform init
terraform plan
terraform apply -auto-approve
```

After provisioning, fetch cluster credentials:

```bash
gcloud container clusters get-credentials YOUR_CLUSTER_NAME \
  --region YOUR_REGION \
  --project YOUR_PROJECT_ID
```

### 5. Build and Push Docker Images

```bash
# Example — repeat for each service
docker build -t REGION-docker.pkg.dev/PROJECT_ID/REPO/ad:latest ./src/ad
docker push REGION-docker.pkg.dev/PROJECT_ID/REPO/ad:latest
```

### 6. Deploy to GKE

**Option A — Deploy everything at once:**

```bash
kubectl apply -f kubernetes/complete-deploy.yaml
```

**Option B — Deploy services individually:**

```bash
kubectl apply -f kubernetes/serviceaccount.yaml
kubectl apply -f kubernetes/valkey/
kubectl apply -f kubernetes/kafka/
kubectl apply -f kubernetes/ad/
kubectl apply -f kubernetes/cart/
# ... repeat for each service
kubectl apply -f kubernetes/frontendproxy/
```

### 7. Set Up Ingress and Load Balancer

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install nginx-ingress ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace
```

Update [`kubernetes/frontendproxy/ingress.yaml`](kubernetes/frontendproxy/ingress.yaml) with your domain and apply:

```bash
kubectl apply -f kubernetes/frontendproxy/ingress.yaml
```

---

## ⚙️ CI/CD Pipeline

The GitHub Actions pipeline runs automatically on every push or pull request:

```
Push / PR
   │
   ├─▶ Build & Unit Test (per service)
   ├─▶ SonarQube Static Analysis
   ├─▶ Docker Image Build
   ├─▶ Google Artifact Analysis (vulnerability scan)
   └─▶ Push to Google Artifact Registry
```

Pipeline files are located under `.github/workflows/`.

---

## 🔄 GitOps with Argo CD

Argo CD watches the `kubernetes/` directory in this repository and automatically syncs changes to the GKE cluster.

**Install Argo CD:**

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

**Access the Argo CD UI:**

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

**Register the repo and create an Application** pointing to the `kubernetes/` path. Argo CD will handle all deployments, including automated rollouts and rollbacks.

---

## 📊 Observability

This project ships a full observability stack out of the box:

| Tool | Purpose | Access |
|---|---|---|
| **OpenTelemetry Collector** | Centralized telemetry pipeline | Internal |
| **Prometheus** | Metrics collection & alerting | `:9090` |
| **Grafana** | Dashboards & visualization | `:3000` |
| **Jaeger** | Distributed tracing | `:16686` |
| **OpenSearch** | Log aggregation & search | Internal |

**Deploy monitoring via Helm:**

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace

helm repo add grafana https://grafana.github.io/helm-charts
helm install grafana grafana/grafana \
  --namespace monitoring
```

Pre-built Grafana dashboards are auto-provisioned from [`src/grafana/provisioning/dashboards/`](src/grafana/provisioning/dashboards/).

---

## 🧪 Running Tests

### Unit Tests

Each service contains its own unit tests. Example for the Cart service:

```bash
cd src/cart
dotnet test
```

### Trace-Based Integration Tests (Tracetest)

Integration tests validate end-to-end traces across services:

```bash
cd test/tracetesting
bash run.bash
```

Individual service trace tests are organized under `test/tracetesting/<service>/`.

### End-to-End Frontend Tests (Cypress)

```bash
cd src/frontend
npx cypress run
```

---

## 🧹 Cleanup

To tear down all GCP resources provisioned by Terraform:

```bash
cd infra/terraform
terraform destroy -auto-approve
```

To remove all Kubernetes resources:

```bash
kubectl delete -f kubernetes/complete-deploy.yaml
```

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request.

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the Apache 2.0 License. See [LICENSE](LICENSE) for details.

---

<div align="center">

**Swetharca Chinmai**  
📧 [aayuswetharca@gmail.com](mailto:aayuswetharca@gmail.com) · 🐙 [GitHub](https://github.com/swetharca14/cloud-native-ecommerce-gcp)

</div>
