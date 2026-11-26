---
layout: default
title: Day 53 - Production Dockerfile & Polyglot Docker Compose Integration
---

[Index](index.md) | [Previous](day-52.md) | [Next](day-54.md)

# Day 53: Production Dockerfile & Polyglot Docker Compose Integration

In modern cloud engineering, AI agents do not live in isolation; they integrate with enterprise backend services. To run our complete platform locally or deploy to cloud orchestrators (such as Azure Container Apps or Kubernetes), we must package our **Python 3.12 AI Service** in a hardened, non-root container image and orchestrate it alongside our **Month 1 .NET 8 Cloud Governance Web API** using **Docker Compose**.

Today's drill builds a multi-stage, non-root `Dockerfile` for the Python agent and configures a polyglot `docker-compose.yml` linking both services on a private container bridge network with health check dependencies.

---

## 1. First-Principles Concept Breakdown

### The Polyglot Container Topology

```
┌────────────────────────────────────────────────────────┐
│ Host Machine / Client (Browser / cURL)                 │
└───────────────┬────────────────────────┬───────────────┘
                │ Port 8000              │ Port 5000 (Internal/Debug)
                ▼                        ▼
┌────────────────────────────────────────────────────────┐
│ Docker Compose Bridge Network: 'cloud-governance-net'   │
│                                                        │
│  ┌────────────────────────┐    ┌────────────────────┐  │
│  │ python-ai-agent        │    │ dotnet-gov-api     │  │
│  │ (FastAPI + LangGraph)  │───>│ (.NET 8 Web API)   │  │
│  │ Port: 8000             │    │ Port: 5000         │  │
│  │ User: appuser (10001)  │    │ User: app (1654)   │  │
│  └────────────────────────┘    └────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

### Production Python Container Best Practices
1. **Multi-Stage Build**: Compile wheels and install dependencies in a heavy `builder` stage; copy only the virtual environment into a slim, distroless-like runtime stage to reduce image size and CVE vulnerability surface.
2. **Non-Root Execution**: Running as `root` inside a container is a critical security vulnerability. We create a dedicated non-root user (`appuser` with UID `10001`) with read-only application code permissions.
3. **Environment Flags**:
   - `PYTHONDONTWRITEBYTECODE=1`: Prevents writing `.pyc` files to disk.
   - `PYTHONUNBUFFERED=1`: Emits stdout and stderr logs immediately without buffering.
4. **Health Check Probes**: Define container healthchecks using `curl` or Python socket checks to coordinate startup ordering in Docker Compose via `condition: service_healthy`.

---

## 2. Hands-On Lab: Dockerizing the Polyglot Cloud Architecture

We will create the production `Dockerfile`, `.dockerignore`, and `docker-compose.yml`.

### Step 1: Python Service Multi-Stage `Dockerfile`

```dockerfile
# ==============================================================================
# Stage 1: Build & Dependency Resolution
# ==============================================================================
FROM python:3.12-slim-bookworm AS builder

WORKDIR /build

# Install build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Create virtual environment
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Install application dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# ==============================================================================
# Stage 2: Hardened Non-Root Runtime Image
# ==============================================================================
FROM python:3.12-slim-bookworm AS runtime

# Security: Set environment flags
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH"

WORKDIR /app

# Security: Create dedicated unprivileged user (UID 10001)
RUN groupadd -g 10001 appgroup && \
    useradd -u 10001 -g appgroup -s /sbin/nologin -M appuser

# Install curl for healthcheck probe
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy virtualenv from builder stage
COPY --from=builder /opt/venv /opt/venv

# Copy application source code with unprivileged ownership
COPY --chown=appuser:appgroup . /app

# Switch to non-root user
USER 10001:10001

# Expose FastAPI listening port
EXPOSE 8000

# Healthcheck configuration
HEALTHCHECK --interval=15s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Launch production server via Uvicorn
ENTRYPOINT ["uvicorn", "enterprise_triage_api:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
```

### Step 2: `.dockerignore`

```text
__pycache__/
*.pyc
*.pyo
*.pyd
.pytest_cache/
.coverage
htmlcov/
.git/
.gitignore
.venv/
env/
venv/
*.md
Dockerfile*
docker-compose*.yml
```

### Step 3: Polyglot `docker-compose.yml`

```yaml
version: "3.8"

networks:
  cloud-governance-net:
    driver: bridge

services:
  # -------------------------------------------------------------
  # 1. Month 1: .NET 8 Cloud Governance Web API
  # -------------------------------------------------------------
  dotnet-governance-api:
    image: cloud-governance-api:latest
    build:
      context: ../getAJobBro-dotnet
      dockerfile: Dockerfile
    container_name: dotnet-governance-api
    ports:
      - "5000:8080"
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ASPNETCORE_URLS=http://+:8080
      - Governance__ApiKey=sec-cloud-gov-key-8891
      - Azure__SubscriptionId=00000000-1111-2222-3333-444455556666
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
    networks:
      - cloud-governance-net

  # -------------------------------------------------------------
  # 2. Month 2: Python 3.12 AI Triage & LangGraph Agent
  # -------------------------------------------------------------
  python-ai-triage-agent:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: python-ai-triage-agent
    ports:
      - "8000:8000"
    environment:
      - ENVIRONMENT=production
      - DOTNET_GOVERNANCE_API_URL=http://dotnet-governance-api:8080
      - DOTNET_API_KEY=sec-cloud-gov-key-8891
      - AZURE_OPENAI_ENDPOINT=https://contoso-ai.openai.azure.com/
      - AZURE_OPENAI_API_KEY=mock-key-for-local-compose
      - AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4o
    depends_on:
      dotnet-governance-api:
        condition: service_healthy
    networks:
      - cloud-governance-net
```

### Step 4: Local Orchestration Commands

Validate and run the stack:
```bash
# 1. Build and launch all services in background
docker compose up --build -d

# 2. Inspect container status & health checks
docker compose ps

# 3. Stream real-time structured logs from both services
docker compose logs -f

# 4. Tear down stack and remove network
docker compose down
```

---

## 3. Verification Checklist

- [ ] Explain how multi-stage Docker builds reduce image size and eliminate build tool vulnerabilities.
- [ ] Understand why creating a non-root user (`appuser` UID 10001) is mandatory for enterprise security.
- [ ] Diagram the Docker Compose network architecture linking Python (8000) and .NET 8 (5000).
- [ ] Verify that `depends_on` with `condition: service_healthy` ensures correct startup order.

---

[Index](index.md) | [Previous](day-52.md) | [Next](day-54.md)
