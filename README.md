# End-to-End DevOps Deployment Pipeline

![CI/CD Pipeline](https://github.com/santanu0529/end-to-end-devops-automation-monitoring-platform/actions/workflows/ci.yml/badge.svg)

An end-to-end DevOps project demonstrating Docker containerization, automated CI/CD, application deployment using HashiCorp Nomad, service discovery and health monitoring with Consul, and centralized log collection using Grafana, Loki, and Promtail.

Developed as part of the **DevOps Intern Final Assessment — Springer Capital**.

---

## Project Information

| Detail | Information |
|---|---|
| Project | End-to-End DevOps Deployment Pipeline |
| Repository | [end-to-end-devops-automation-monitoring-platform](https://github.com/santanu0529/end-to-end-devops-automation-monitoring-platform) |
| Author | Santanu Ghosh |
| Role | DevOps Intern |
| Organization | Springer Capital |
| Submission Date | 28 December 2026 |
| Release | v1.0.1 |

---

## Project Objectives

The main objective of this project is to implement a practical DevOps workflow covering application containerization, automated validation, deployment, service discovery, health monitoring, and centralized logging.

The project demonstrates:

- Containerizing a web application using Docker.
- Automating linting, image building, and testing with GitHub Actions.
- Publishing Docker images to GitHub Container Registry (GHCR).
- Deploying the application using HashiCorp Nomad.
- Registering the application as a service with Consul.
- Performing application health checks.
- Collecting and exploring application logs using Promtail, Loki, and Grafana.
- Using Git branches and pull requests to manage changes.

---

## Architecture

```text
                   Developer
                       |
                       v
                 GitHub Repository
                       |
                       v
                GitHub Actions CI/CD
                       |
              +--------+--------+
              |                 |
              v                 v
         ShellCheck          Hadolint
              |                 |
              +--------+--------+
                       |
                       v
                Docker Build
                       |
                       v
                Container Tests
                       |
                       v
             GitHub Container Registry
                       |
                       v
                HashiCorp Nomad
                       |
                       v
                 Docker Driver
                       |
                       v
                 NGINX Web App
                       |
              +--------+--------+
              |                 |
              v                 v
            Consul          Application
          Discovery          Health Check
                                |
                                v
                         Promtail Agent
                                |
                                v
                              Loki
                                |
                                v
                             Grafana
```

---

## Technologies and Tools

| Technology | Purpose | Version |
|---|---|---|
| Docker Engine | Containerization | 29.10.2 |
| Docker Compose | Monitoring stack orchestration | v5.8.1 |
| HashiCorp Nomad | Workload scheduling and deployment | v2.1.1 |
| HashiCorp Consul | Service discovery and health checks | v2.1.1 |
| NGINX | Web server | 1.27-alpine |
| GitHub Actions | CI/CD automation | GitHub-hosted |
| ShellCheck | Shell script linting | 0.11.0 |
| Grafana | Log visualization | 12.1.0 |
| Loki | Log aggregation | 3.5.0 |
| Promtail | Log collection | 3.5.0 |
| Ubuntu | Development environment | 26.04.1 LTS |
| Git | Version control | Installed locally |

**GitHub Actions runner:** `ubuntu-24.04`

---

## Repository Structure

```text
end-to-end-devops-automation-monitoring-platform/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── app/
│   ├── Dockerfile
│   ├── index.html
│   └── nginx.conf
│
├── docs/
│   └── screenshots/
│       ├── consul-health-check.png
│       ├── grafana-loki-explore.png
│       ├── local-validation-evidence.png
│       ├── nomad-deployment-success.png
│       ├── nomad-job-status.png
│       └── pull-request-merged.png
│
├── monitoring/
│   ├── docker-compose.yaml
│   ├── loki-config.yaml
│   ├── promtail-config.yaml
│   └── loki_setup.md
│
├── nomad/
│   └── nginx-app.nomad.hcl
│
├── scripts/
│   ├── healthcheck.sh
│   └── sysinfo.sh
│
├── .dockerignore
├── .gitignore
├── .hadolint.yaml
└── README.md
```

---

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/santanu0529/end-to-end-devops-automation-monitoring-platform.git

cd end-to-end-devops-automation-monitoring-platform
```

### 2. Build the Docker Image

```bash
docker build -t nginx-app:test ./app
```

### 3. Run the Container

```bash
docker run -d \
  --name nginx-app \
  -p 8080:8080 \
  nginx-app:test
```

### 4. Verify the Application

Open the following URL in your browser:

```text
http://localhost:8080
```

Check the application health endpoint:

```bash
curl -fsS http://localhost:8080/healthz
```

Expected response:

```text
healthy
```

### 5. Run the Health Check Script

```bash
chmod +x scripts/*.sh

./scripts/healthcheck.sh http://localhost:8080/healthz
```

### 6. Run the System Information Script

```bash
./scripts/sysinfo.sh
```

### 7. Stop and Remove the Application Container

```bash
docker rm -f nginx-app
```

---

## CI/CD Pipeline

The project uses GitHub Actions to automate validation, Docker image building, application testing, and image publishing.

Workflow file:

```text
.github/workflows/ci.yml
```

### Pipeline Stages

**1. Checkout**

The workflow checks out the repository source code.

**2. Shell Script Validation**

ShellCheck analyzes the Bash scripts:

```bash
shellcheck scripts/*.sh
```

**3. Dockerfile Validation**

Hadolint checks the Dockerfile for common mistakes and best practices.

**4. Docker Image Build**

The workflow builds the Docker image using the current Git commit SHA as its image tag.

**5. Application Testing**

The workflow starts a test container and checks the application health endpoint.

**6. Project Health Check**

The workflow executes the project's health-check script.

**7. Image Publishing**

After successful validation and testing, the same tested image is published to GitHub Container Registry.

### Image Naming Convention

```text
ghcr.io/santanu0529/end-to-end-devops-automation-monitoring-platform/nginx-app:<commit-sha>
```

The repository name and image path are consistent with the Nomad deployment configuration.

### Build Once, Test Once, Publish the Same Image

The pipeline builds the image once, tests that image, and publishes the same SHA-tagged image.

This ensures that the image published to GHCR is the image that passed the CI validation and application health test.

The pipeline publishes images only when changes are pushed to the `main` branch.

### GitHub Actions Workflow

![CI/CD Pipeline](https://github.com/santanu0529/end-to-end-devops-automation-monitoring-platform/actions/workflows/ci.yml/badge.svg)

[View GitHub Actions](https://github.com/santanu0529/end-to-end-devops-automation-monitoring-platform/actions)

---

## Docker Image Registry

The project uses GitHub Container Registry (GHCR) to store the application image.

Image repository:

```text
ghcr.io/santanu0529/end-to-end-devops-automation-monitoring-platform/nginx-app
```

The image is tagged with the Git commit SHA instead of relying on the mutable `latest` tag.

Example published image:

```text
ghcr.io/santanu0529/end-to-end-devops-automation-monitoring-platform/nginx-app:43127262516a4af377aa876d80bb728c854b8a64
```

To inspect the published image manifest:

```bash
docker manifest inspect ghcr.io/santanu0529/end-to-end-devops-automation-monitoring-platform/nginx-app:43127262516a4af377aa876d80bb728c854b8a64
```

---

## Application Deployment Using HashiCorp Nomad

HashiCorp Nomad is used to schedule and manage the NGINX application container.

Job configuration:

```text
nomad/nginx-app.nomad.hcl
```

### Deployment Configuration

The Nomad job includes:

- Service-type job configuration.
- Docker task driver.
- NGINX container deployment.
- Resource allocation.
- Dynamic host port allocation.
- Consul service registration.
- HTTP health checks.
- Restart and rescheduling policies.
- Deployment health monitoring.
- Automatic rollback configuration.

### Image Versioning

The Nomad job accepts an `image_tag` variable.

The image reference is configured as:

```hcl
image = "ghcr.io/santanu0529/end-to-end-devops-automation-monitoring-platform/nginx-app:${var.image_tag}"
```

This allows a specific Git commit version to be deployed and identified.

### Validate the Nomad Job

Replace the example SHA with the commit SHA of the image you want to deploy.

```bash
nomad job validate \
  -var="image_tag=43127262516a4af377aa876d80bb728c854b8a64" \
  nomad/nginx-app.nomad.hcl
```

### Submit the Nomad Job

```bash
nomad job run \
  -var="image_tag=43127262516a4af377aa876d80bb728c854b8a64" \
  nomad/nginx-app.nomad.hcl
```

### Check Deployment Status

```bash
nomad job status nginx-app
```

### Check Allocations

```bash
nomad job allocs nginx-app
```

Nomad dynamically assigns the host port. Use the allocation status to identify the actual allocated port:

```bash
nomad alloc status <allocation-id>
```

Then test the application using the allocated host port:

```bash
curl http://127.0.0.1:<allocated-port>/healthz
```

Expected response:

```text
healthy
```

---

## Service Discovery and Health Monitoring with Consul

Consul is used for service registration and health monitoring.

The Nomad job registers the application with Consul using:

```text
Service name: nginx-app
Health check: nginx-health
Check type: HTTP
Health endpoint: /healthz
Check interval: 10 seconds
Timeout: 2 seconds
```

### Verify Registered Services

```bash
consul catalog services
```

### Check the Application Health

The following Consul HTTP API request returns passing instances of the registered service:

```bash
curl -fsS \
  'http://127.0.0.1:8500/v1/health/service/nginx-app?passing'
```

A successful response contains the registered service and its passing health-check status.

---

## Centralized Logging and Monitoring

The project uses Grafana, Loki, and Promtail to implement centralized log collection and visualization.

### Components

**Promtail**

Collects application and Nomad allocation logs and forwards them to Loki.

**Loki**

Receives and stores logs for querying.

**Grafana**

Provides an interface for exploring and visualizing the collected logs.

### Monitoring Configuration

```text
monitoring/
├── docker-compose.yaml
├── loki-config.yaml
├── promtail-config.yaml
└── loki_setup.md
```

### Start the Monitoring Stack

```bash
docker compose -f monitoring/docker-compose.yaml up -d
```

### Check Running Monitoring Containers

```bash
docker compose -f monitoring/docker-compose.yaml ps
```

### Access Grafana

Open:

```text
http://localhost:3000
```

Sign in using the credentials configured for Grafana in the Compose configuration.

### Configure Loki as a Data Source

In Grafana:

1. Open Connections.
2. Select Data Sources.
3. Add Loki.
4. Set the URL to:

```text
http://loki:3100
```

5. Save and test the connection.

### Explore Logs

Open Grafana Explore and select Loki as the data source.

Use the available labels and log streams discovered by Promtail to inspect application logs.

Promtail is configured to discover Nomad allocation log paths, allowing logs from newly deployed allocations to be collected automatically.

### Stop the Monitoring Stack

```bash
docker compose -f monitoring/docker-compose.yaml down
```

---

## Bash Utility Scripts

The project includes two Bash scripts.

### 1. Application Health Check

File:

```text
scripts/healthcheck.sh
```

Purpose:

- Accepts an application health-check URL.
- Sends an HTTP request.
- Checks the HTTP response.
- Reports whether the application is healthy.

Run:

```bash
sh scripts/healthcheck.sh http://localhost:20667/healthz
```

**Actual successful output from the project:**

```text
Checking application: http://localhost:20667/healthz
Health check PASSED: HTTP 200
```

The port `20667` was dynamically allocated by Nomad during this test. The actual host port may differ in another deployment.

### 2. System Information

File:

```text
scripts/sysinfo.sh
```

Purpose:

- Displays current user and effective UID.
- Shows hostname and kernel version.
- Displays date and time.
- Reports disk usage and memory usage.
- Checks whether the Docker daemon is running.

Run:

```bash
sh scripts/sysinfo.sh
```

**Actual output from the development environment:**

```text
===== SYSTEM INFORMATION =====
Current User: santanu
Effective UID: 1000
Hostname: LAPTOP-5RPT6MOD
Kernel: 6.18.58.1-microsoft-standard-WSL2
Date: 2026-12-28T11:36:00+00:00

===== DISK USAGE =====
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdd       1007G  2.0G  954G   1% /

===== MEMORY USAGE =====
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       924Mi       1.4Gi        50Mi       1.7Gi       2.9Gi
Swap:          1.0Gi          0B       1.0Gi

===== DOCKER STATUS =====
Docker daemon: Running
```

---

## Problems Faced and Solutions

### 1. Docker Desktop Was Not Running

**Problem:**

During deployment, Nomad could not use the Docker task driver because Docker Desktop was not running.

**Solution:**

Started Docker Desktop and verified that the Docker engine was available before retrying the Nomad deployment.

After Docker became available, the application deployment succeeded.

### 2. Promtail Could Not Find the Expected Docker Log Directory

**Problem:**

The expected Docker container log directory was not available through the WSL environment.

**Solution:**

Adapted the Promtail configuration to collect logs from Nomad allocation log paths instead of relying only on the expected Docker container log directory.

This also enabled Promtail to discover logs from newly created Nomad allocations automatically.

### 3. Nomad Validation Without an Active Agent

**Problem:**

When validating the Nomad job without an active Nomad agent, the validation command displayed a warning that the Docker driver configuration could not be checked.

**Solution:**

Used Nomad job validation to check the job configuration and then performed deployment with the Nomad agent running.

The job validation succeeded, and the application was subsequently deployed and verified successfully.

---

## Screenshots and Evidence

### 1. Local Validation

![Local Validation Evidence](docs/screenshots/local-validation-evidence.png)

### 2. Successful Nomad Deployment

![Nomad Deployment Success](docs/screenshots/nomad-deployment-success.png)

### 3. Nomad Job Status

![Nomad Job Status](docs/screenshots/nomad-job-status.png)

### 4. Consul Health Check

![Consul Health Check](docs/screenshots/consul-health-check.png)

### 5. Grafana and Loki Log Exploration

![Grafana Loki Explore](docs/screenshots/grafana-loki-explore.png)

### 6. Merged Pull Request

![Merged Pull Request](docs/screenshots/pull-request-merged.png)

---

## Git Workflow and Versioning

The project uses Git and GitHub for version control.

The workflow includes:

1. Creating feature branches.
2. Making project changes.
3. Committing changes.
4. Opening pull requests.
5. Reviewing and merging changes into `main`.
6. Running the GitHub Actions pipeline.
7. Publishing versioned releases.

### Release Information

```text
Release: v1.0.1
```

[View Release v1.0.1](https://github.com/santanu0529/end-to-end-devops-automation-monitoring-platform/releases/tag/v1.0.1)

---

## Project Validation

The following project components were implemented and tested:

- Docker image build.
- Application container execution.
- Application HTTP health endpoint.
- Bash health-check script.
- Bash system information script.
- Shell script linting.
- Dockerfile linting.
- GitHub Actions CI/CD workflow.
- Docker image publishing to GHCR.
- Nomad job validation.
- Nomad application deployment.
- Consul service registration.
- Consul HTTP health check.
- Promtail log collection.
- Loki log aggregation.
- Grafana log exploration.

The final published image was verified in GHCR, and the Nomad deployment was confirmed healthy.

---

## Limitations and Scope

- This project was implemented and validated in a local development environment using WSL and Docker Desktop.
- Nomad and Consul were used for development and assessment purposes.
- The project is not presented as a production-grade multi-node infrastructure deployment.
- Monitoring and logging were configured for the project's local deployment environment.
- The project focuses on demonstrating the DevOps workflow and its integration rather than production-scale infrastructure.

---

## Future Improvements

- Deploy the infrastructure to a cloud environment.
- Introduce Terraform for infrastructure provisioning.
- Add automated security scanning for Docker images.
- Implement additional application monitoring and alerting.
- Introduce a multi-node Nomad cluster.
- Improve deployment automation and rollback strategies.

---

## Author

**Santanu Ghosh**

B.Tech Student — Artificial Intelligence and Machine Learning

GitHub: [santanu0529](https://github.com/santanu0529)

LinkedIn: [santanughosh05](https://www.linkedin.com/in/santanughosh05/)

---

## Acknowledgement

Developed as part of the DevOps Internship Final Assessment at Springer Capital.

The project provided practical experience with containerization, CI/CD automation, workload scheduling, service discovery, health monitoring, and centralized logging.
