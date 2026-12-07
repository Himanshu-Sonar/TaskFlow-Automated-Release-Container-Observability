# TaskFlow – Automated Release and Container Observability System 🚀

An end-to-end Cloud and DevOps project demonstrating automated application deployment, CI/CD pipeline integration, and Docker container monitoring on AWS EC2 using Jenkins, Docker, Docker Compose, GitHub Webhooks, Prometheus, Grafana, and cAdvisor.

TaskFlow is a three-tier daily task management application designed to help users organize, manage, prioritize, and track their daily activities.

---

## 🏗️ Project Architecture

TaskFlow combines an automated CI/CD workflow with a separate container monitoring stack to simplify application delivery and provide visibility into container performance.

**CI/CD and Monitoring Architecture**

![TaskFlow Architecture](docs/architecture-diagram.png)

### CI/CD Flow

Developer → GitHub Repository → GitHub Webhook → Jenkins → Docker Compose → Three-Tier Application

### Monitoring Flow

cAdvisor → Prometheus → Grafana Dashboard

---

## 💻 Application Architecture

| Tier | Technology | Responsibility |
|---|---|---|
| Frontend | React + Vite + NGINX | User interface |
| Backend | Django REST Framework | API and application logic |
| Database | MySQL 8.4 | Persistent application data |

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Cloud Platform | AWS EC2 |
| Operating System | Ubuntu Linux |
| CI/CD | Jenkins |
| Containerization | Docker |
| Container Management | Docker Compose |
| Version Control | Git & GitHub |
| Automation Trigger | GitHub Webhooks |
| Frontend | React, Vite, NGINX |
| Backend | Django REST Framework, Python |
| Database | MySQL 8.4 |
| Monitoring | Prometheus, Grafana, cAdvisor |
| Scripting | Bash |

---

## ⚙️ CI/CD Pipeline

GitHub Webhooks automatically trigger the Jenkins pipeline whenever new code is pushed to the `main` branch.

The Jenkins pipeline consists of five main stages:

1. **Checkout:** Retrieves the latest source code from GitHub.
2. **Validate:** Validates the Docker Compose configuration.
3. **Build:** Builds the frontend and backend Docker images.
4. **Deploy:** Deploys or updates the application using Docker Compose.
5. **Verify:** Checks database and backend health and verifies frontend availability.

### CI/CD Workflow

1. Developer pushes code to GitHub.
2. GitHub generates a webhook event.
3. The webhook sends an HTTP POST request to Jenkins.
4. Jenkins executes the configured CI/CD pipeline.
5. Docker Compose deploys the updated application on AWS EC2.

**Jenkins Pipeline – Stage View**

![Jenkins CI/CD Pipeline](docs/jenkins-pipeline.png)

---

## 📊 Container Monitoring & Observability

TaskFlow integrates a separate monitoring stack using cAdvisor, Prometheus, and Grafana to monitor Docker container resource utilization.

### Monitoring Components

| Component | Responsibility |
|---|---|
| cAdvisor | Collects Docker container metrics such as CPU, memory, network, and filesystem usage |
| Prometheus | Scrapes and stores collected metrics at configured intervals |
| Grafana | Visualizes Prometheus metrics through interactive monitoring dashboards |

### Monitoring Workflow

1. **Metric Collection:** cAdvisor collects resource usage metrics from running Docker containers.
2. **Metric Scraping:** Prometheus periodically scrapes metrics from cAdvisor.
3. **Metric Storage:** Prometheus stores the collected time-series data.
4. **Visualization:** Grafana queries Prometheus and displays metrics through dashboards.

### Monitoring Dashboard

The Grafana dashboard provides visual insights into:

- Total Docker container CPU usage.
- Total Docker container memory usage.
- Incoming Docker network traffic.
- Number of Docker containers reporting metrics.

**Grafana Monitoring Dashboard**

![Grafana Dashboard](docs/grafana-dashboard.png)

**Monitoring scope:** The current implementation uses cAdvisor for Docker container-level monitoring. It does not include Node Exporter, so it should not be described as full EC2 host-level CPU and memory monitoring.

### Monitoring Services

| Service | Port | Access |
|---|---:|---|
| Grafana | 3000 | Local access through SSH tunnel |
| Prometheus | 9090 | Local access through SSH tunnel |
| cAdvisor | 8081 | Local access through SSH tunnel |

The monitoring services are bound to localhost on the EC2 instance and can be accessed securely through SSH port forwarding.

### SSH Tunnel Configuration

Run this command from your local Windows PowerShell terminal:

```powershell
ssh -i "C:\path\to\your-key.pem" `
  -L 3000:localhost:3000 `
  -L 9090:localhost:9090 `
  -L 8081:localhost:8081 `
  ubuntu@YOUR_EC2_PUBLIC_IP
```

Keep the SSH session open and access the dashboards:

| Service | Local URL |
|---|---|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| cAdvisor | http://localhost:8081 |

---

## 📸 Project Screenshots

### TaskFlow Application Dashboard

![TaskFlow Application](docs/taskflow-dashboard.png)

### Jenkins CI/CD Pipeline

![Jenkins Pipeline](docs/jenkins-pipeline.png)

### Grafana Monitoring Dashboard

![Grafana Dashboard](docs/grafana-dashboard.png)

---

## 🚀 Run Locally

### Prerequisites

- Docker
- Docker Compose
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Himanshu-Sonar/TaskFlow-Automated-Release-Container-Observability.git
```

**2. Navigate to the project directory**

```bash
cd TaskFlow-Automated-Release-Container-Observability
```

**3. Create the environment file**

```bash
cp .env.example .env
```

Configure the required environment variables in `.env`.

**4. Build and start the application**

```bash
docker compose up -d --build
```

**5. Check running containers**

```bash
docker compose ps
```

**6. View application logs**

```bash
docker compose logs -f
```

**7. Access the application**

http://localhost

---

## 📁 Project Structure

```text
TaskFlow/
├── backend/
├── docker-compose.yml
├── Jenkinsfile
├── .env.example
├── .gitignore
├── package.json
└── docs/
    ├── architecture-diagram.png
    ├── taskflow-dashboard.png
    ├── jenkins-pipeline.png
    ├── grafana-dashboard.png
    └── TaskFlow-Automated-Release-Container-Observability.pdf
```

The monitoring stack is maintained separately from the application Docker Compose stack, allowing application deployment and monitoring services to be managed independently.

---

## ✅ Project Results

- Successfully deployed a three-tier task management application on AWS EC2.
- Automated Docker image building and application deployment through Jenkins.
- Integrated GitHub Webhooks for automatic pipeline triggering.
- Implemented a five-stage Jenkins CI/CD pipeline.
- Configured persistent MySQL storage using Docker volumes.
- Implemented container health checks.
- Deployed a separate monitoring stack using cAdvisor, Prometheus, and Grafana.
- Visualized Docker container CPU, memory, and network metrics through Grafana.
- Used SSH port forwarding for secure local access to monitoring dashboards.

---

## 📄 Project Documentation

[**View Complete TaskFlow Project Documentation (PDF)**](docs/TaskFlow-Automated-Release-Container-Observability.pdf)

---

## 👨‍💻 Author

**Himanshu Sonar**

- GitHub: [Himanshu-Sonar](https://github.com/Himanshu-Sonar)
- Project Repository: [TaskFlow – Automated Release and Container Observability System](https://github.com/Himanshu-Sonar/TaskFlow-Automated-Release-Container-Observability)

---

*Built to demonstrate practical Cloud and DevOps engineering skills through automated CI/CD deployment, containerization, AWS infrastructure management, and container monitoring.*
