# Field Service Management Platform

An industrial field service management system built as a polyrepo microservices platform. Each service is independently deployable with its own backend (Spring Boot) and frontend (React/Vite), composed together through a unified shell application.

## Architecture

<img width="1536" height="1024" alt="Field Service Management Architecture Diagram" src="https://github.com/user-attachments/assets/af61f76a-0f5f-48be-b951-3444061a70ad" />


The platform runs across four layers:

| Layer | Description |
|-------|-------------|
| **Micro-Frontend Tier** | Shell app at `:3000` composes four React/Vite micro-frontends via iframes. Auth is bridged via `postMessage` so users log in once. |
| **API Gateway** | Spring Cloud Gateway at `:8080` — single entry point for all client traffic, handles CORS and path routing. |
| **Microservices Tier** | Four Spring Boot 3 / Java 21 services, each owning its own PostgreSQL schema. Deployed as 2 replicas in Kubernetes. |
| **Async Event Bus** | RabbitMQ topic exchange (`fieldservice.events`) for event-driven communication — circuit breakers, self-healing retries, and automatic technician release. |

---

## Repositories

| Repo | Port | Description |
|------|------|-------------|
| [infra](https://github.com/FieldServicePlatform/infra) | — | Orchestrator — docker-compose, Kubernetes manifests, DB init scripts |
| [api-gateway](https://github.com/FieldServicePlatform/api-gateway) | 8080 | Spring Cloud Gateway — routes all `/api/*` traffic to downstream services |
| [frontend-shell](https://github.com/FieldServicePlatform/frontend-shell) | 3000 | Host shell — unified header, auth, launchpad, embeds all micro-frontends |
| [work-order-service](https://github.com/FieldServicePlatform/work-order-service) | 8081 / 3001 | Work order lifecycle, SLA tracking, self-healing retries via RabbitMQ |
| [technican-dispatch-service](https://github.com/FieldServicePlatform/technican-dispatch-service) | 8082 / 3002 | Technician registry, skill-based assignment, automatic release on job completion |
| [mro-inventory-service](https://github.com/FieldServicePlatform/mro-inventory-service) | 8083 / 3003 | Parts catalogue, reservations, stock movements |
| [repair-execution-service](https://github.com/FieldServicePlatform/repair-execution-service) | 8084 / 3004 | Repair job lifecycle, inspection checklists, time logging |

---

## Quick Start

Clone all repos as siblings inside the same parent folder:

```bash
mkdir FieldServicePlatform && cd FieldServicePlatform

git clone https://github.com/FieldServicePlatform/infra
git clone https://github.com/FieldServicePlatform/api-gateway
git clone https://github.com/FieldServicePlatform/frontend-shell
git clone https://github.com/FieldServicePlatform/work-order-service
git clone https://github.com/FieldServicePlatform/technican-dispatch-service
git clone https://github.com/FieldServicePlatform/mro-inventory-service
git clone https://github.com/FieldServicePlatform/repair-execution-service
```

### Option 1 — Docker Compose (local)

```bash
cd infra
cp .env.example .env
docker compose up --build
```

Open **http://localhost:3000** — login with `admin / admin123`.

### Option 2 — Kubernetes (Minikube)

```bash
# 1. Start minikube
minikube start

# 2. Build images inside minikube's Docker daemon
eval $(minikube docker-env)
cd infra && docker compose build

# 3. Generate secret files from templates (one-time)
for f in k8s/postgres/postgres-secret.yaml \
         k8s/rabbitmq/rabbitmq-secret.yaml \
         k8s/work-order/secret.yaml \
         k8s/dispatch/secret.yaml \
         k8s/inventory/secret.yaml \
         k8s/repair-execution/secret.yaml; do
  cp ${f}.example $f
done
# Edit each file: echo -n 'yourpassword' | base64

# 4. Update image names (one-time)
cd k8s && ./set-images.sh <your-dockerhub-username>

# 5. Deploy
./deploy.sh

# 6. Verify
kubectl get pods -n fieldservice
```

| Service | URL |
|---------|-----|
| Shell | `http://$(minikube ip):30000` |
| API Gateway | `http://$(minikube ip):30080` |
| RabbitMQ UI | `http://$(minikube ip):15672` |

For dev mode (hot reload) and full configuration details see the [infra README](https://github.com/FieldServicePlatform/infra#readme).

---

## Service READMEs

Each repo has its own README covering API reference, RabbitMQ events, configuration, and monitoring:

- [infra — Setup & Deployment Guide](https://github.com/FieldServicePlatform/infra#readme)
- [api-gateway — Routing Table & Configuration](https://github.com/FieldServicePlatform/api-gateway#readme)
- [frontend-shell — Shell App & Auth Bridge](https://github.com/FieldServicePlatform/frontend-shell#readme)
- [work-order-service — API, Status Flow & Self-Healing](https://github.com/FieldServicePlatform/work-order-service#readme)
- [technican-dispatch-service — API & Assignment Flow](https://github.com/FieldServicePlatform/technican-dispatch-service#readme)
- [mro-inventory-service — API, Parts & Stock Management](https://github.com/FieldServicePlatform/mro-inventory-service#readme)
- [repair-execution-service — API, Checklists & Inspection Flow](https://github.com/FieldServicePlatform/repair-execution-service#readme)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Java 21, Spring Boot 3.2, Spring Cloud Gateway |
| Database | PostgreSQL 16, Flyway migrations |
| Messaging | RabbitMQ 3.13, Spring AMQP |
| Resilience | Resilience4j Circuit Breaker |
| Frontend | React 18, Vite, Tailwind CSS |
| Container | Docker, Docker Compose |
| Orchestration | Kubernetes (Kustomize) |
| API Docs | SpringDoc OpenAPI (Swagger UI per service) |
| Security | Gitleaks (pre-commit + GitHub Actions) |
