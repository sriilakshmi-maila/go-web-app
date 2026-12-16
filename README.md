Automated GitOps CI/CD & Kubernetes Deployment for Go Web Application

An end-to-end DevOps project demonstrating automated CI/CD with GitHub Actions, multi-stage Distroless containerization, GitOps Helm chart tag updates, and Kubernetes deployment on AWS EC2 exposed via NGINX Ingress.

## System Architecture

```text
Developer Push (main)
        │
        ├──▶ Job 1: Go 1.22 Build & Unit Tests (`go test ./...`)
        ├──▶ Job 2: Code Quality (`golangci-lint`)
        ├──▶ Job 3: Build Distroless Docker Image & Push to Docker Hub
        └──▶ Job 4: GitOps Auto-Update (`helm/go-web-app-chart/values.yaml`)
                        │
                        ▼
               ┌─────────────────┐
               │   Docker Hub    │  (srilakshmi888/go-web-app:<run_id>)
               └────────┬────────┘
                        │ Pulls Container Image
                        ▼
┌───────────────────────────────────────────────────────────┐
│                 AWS EC2 Cloud Environment                 │
│                                                           │
│   End User Browser (http://go-web-app.local)              │
│          │                                                │
│          ▼                                                │
│   ┌─────────────────────────────────────────────────┐     │
│   │ AWS EC2 Security Group (Ports 80 & 30470)       │     │
│   └────────────────────────┬────────────────────────┘     │
│                            ▼                              │
│   ┌─────────────────────────────────────────────────┐     │
│   │ NGINX Ingress Controller (go-web-app.local)     │     │
│   └────────────────────────┬────────────────────────┘     │
│                            ▼                              │
│   ┌─────────────────────────────────────────────────┐     │
│   │ Kubernetes ClusterIP Service (Port 80/8080)     │     │
│   └────────────────────────┬────────────────────────┘     │
│                            ▼                              │
│   ┌─────────────────────────────────────────────────┐     │
│   │ Go Web App Pod (:8080 | Distroless | /home)     │     │
│   └─────────────────────────────────────────────────┘     │
└───────────────────────────────────────────────────────────┘
```


Architecture & Engineering Highlights

• Why AWS EC2? Hosted on an AWS EC2 Linux environment to manage real cloud firewall rules (AWS Security Groups), external LoadBalancer/NodePort routing, and DNS host resolution.
• Multi-Stage Distroless Container: Uses golang:1.22.5 to compile the binary and copies only the compiled executable and static/ assets into gcr.io/distroless/base—eliminating shells and package managers to minimize vulnerabilities and image size.
• GitOps Image Tag Automation: Every push to main (ignoring helm/**, k8s/**, and README.md to prevent infinite loops) tags the Docker image with ${{ github.run_id }} and automatically commits the updated tag into helm/go-web-app-chart/values.yaml.
• Production-Ready Health Checks: Configured Kubernetes livenessProbe and readinessProbe on /home (port 8080) inside the Helm chart to ensure zero-downtime traffic routing.

Tech Stack

• Application: Go 1.22 (net/http), HTML/CSS (static/)
• CI/CD & Code Quality: GitHub Actions, golangci-lint (v2.15.0)
• Containerization & Registry: Docker (Multi-stage build, gcr.io/distroless/base), Docker Hub (srilakshmi888/go-web-app)
• Orchestration & Packaging: Kubernetes (k8s/manifests), Helm (helm/go-web-app-chart)
• Cloud & Ingress Networking: AWS EC2 (Security Groups), NGINX Ingress Controller

Repository Structure
## Repository Structure

```
go-web-app/
├── .github/workflows/ci.yaml    # 4-stage CI/CD pipeline (Build/Test, Lint, Docker Push, Helm Tag Update)
├── helm/go-web-app-chart/       # Parameterized Helm chart (Deployment, Service, Ingress, HPA, Probes)
│   ├── values.yaml              # Auto-updated with latest Docker image tag by CI
│   └── templates/               # Kubernetes resource templates
├── k8s/manifests/               # Raw Kubernetes Deployment, ClusterIP Service, and NGINX Ingress YAML
├── static/                      # Static web assets and application screenshots
├── Dockerfile                   # Multi-stage Golang -> Distroless container definition
├── main.go                      # Go web server listening on port 8080
├── main_test.go                 # Go unit tests executed in CI
└── TROUBLESHOOTING.md           # Real-world debugging log (ImagePullBackOff, Security Groups, DNS)
```


Local Setup & Docker Build

1. Clone and run with Go:bash
git clone https://github.com/sriilakshmi-maila/go-web-app.git
cd go-web-app
go test ./...
go run main.go
Use code with caution.
Open http://localhost:8080/courses in your browser.

3. Build and run the Distroless Docker container:bash
docker build -t srilakshmi888/go-web-app:v1 .
docker run -p 8080:8080 srilakshmi888/go-web-app:v1


## Kubernetes & Helm Deployment

Deploy with Helm (Recommended)

bash
helm install go-web-app ./helm/go-web-app-chart
kubectl get pods,svc,ingress

AWS EC2 Networking & Ingress Verification

1. AWS EC2 Security Group: Configured inbound rules on the EC2 node to allow external traffic on HTTP (80) and Kubernetes NodePort (30470).
2. NGINX Ingress Routing: Installed the NGINX Ingress Controller and configured ingressClassName: nginx to route requests for go-web-app.local to the backend Kubernetes Service.
3. Host Resolution: Used nslookup to retrieve the Ingress LoadBalancer IP and mapped go-web-app.local in /etc/hosts (Ubuntu) and C:\Windows\System32\drivers\etc\hosts (Windows).
4. End-to-End Verification: Verified external accessibility at http://go-web-app.local/courses/home.

Troubleshooting & Lessons Learned

Real deployment issues resolved during this project (full details in troubleshooting):
• ImagePullBackOff / InvalidImageName: Fixed missing image tag (:v1) in k8s/manifests/deployment.yaml and verified local/registry tags.

• NodePort External Timeout: Identified that AWS EC2 Security Groups blocked inbound traffic on NodePort 30470; resolved by adding a Custom TCP inbound rule.

• DNS Not Found for go-web-app.local: Resolved LoadBalancer IP addresses via nslookup and mapped the custom local domain in both Linux and Windows hosts files.
