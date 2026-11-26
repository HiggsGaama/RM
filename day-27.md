---
layout: default
title: Day 27 - Production Multi-Stage Dockerfile for .NET 8
---

[Index](index.md) | [Previous](day-26.md) | [Next](day-28.md)

# Day 27: Production Multi-Stage Dockerfile for .NET 8

Today's drill translates yesterday's container architecture theory into an enterprise-grade, production-ready **`Dockerfile`** and **`.dockerignore`** for our Cloud Governance Web API.

We will construct a hardened multi-stage build using `mcr.microsoft.com/dotnet/sdk:8.0` for compilation and `mcr.microsoft.com/dotnet/aspnet:8.0` for runtime, enforce non-root execution via `USER $APP_UID` (UID 1654), configure unprivileged port binding (port 8080), and verify the container build via Docker CLI commands.

---

## 1. First-Principles Concept Breakdown

### The 4-Stage Production Container Pipeline
An enterprise-grade .NET 8 Dockerfile structures operations into 4 distinct lifecycle stages:
1. **`base` (Runtime Skeleton)**: Defines the runtime base image (`aspnet:8.0`), working directory (`/app`), listening ports (`EXPOSE 8080`), and non-root user (`USER $APP_UID`).
2. **`build` (Compilation Engine)**: Pulls the SDK image (`sdk:8.0`), copies dependency files, executes `dotnet restore`, copies source code, and builds binaries in Release mode.
3. **`publish` (Trimming & Packaging)**: Runs `dotnet publish -c Release -o /app/publish --no-restore /p:UseAppHost=false`, stripping debug symbols and producing a lean package.
4. **`final` (Immutable Production Image)**: Inherits from `base`, copies *only* the published artifacts from `publish`, and defines the `ENTRYPOINT`.

```
Stage: base (aspnet:8.0, USER app, EXPOSE 8080)
       │
Stage: build (sdk:8.0, restore dependencies, compile)
       │
Stage: publish (strip artifacts, package Release)
       │
       ▼ (COPY --from=publish /app/publish .)
Stage: final (Inherits base + published artifacts -> ENTRYPOINT)
```

---

## 2. Hands-On Lab: Authoring the Production Dockerfile & .dockerignore

We will construct the complete `Dockerfile` and `.dockerignore` for our Cloud Governance API and verify its operation.

### Step 1: Create `.dockerignore`
Create a file named `.dockerignore` in the project root:

```dockerignore
**/.git
**/.github
**/.vs
**/.vscode
**/bin
**/obj
**/TestResults
**/*.user
**/*.suo
Dockerfile*
.dockerignore
README.md
LICENSE
.env
.env.*
```

### Step 2: Create the Production `Dockerfile`
Create a file named `Dockerfile` in the project root:

```dockerfile
# ===================================================================
# STAGE 1: Runtime Base (Lean & Hardened)
# ===================================================================
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app

# Non-root user: Bind to unprivileged port 8080
EXPOSE 8080
ENV ASPNETCORE_HTTP_PORTS=8080
ENV DOTNET_EnableDiagnostics=0

# Enforce pre-configured non-root user (UID 1654)
USER $APP_UID

# ===================================================================
# STAGE 2: Build Environment (Full .NET 8 SDK)
# ===================================================================
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src

# Step 2a: Copy project definition files for layer caching
COPY ["Day21_GovernanceWebApi/Day21_GovernanceWebApi.csproj", "Day21_GovernanceWebApi/"]

# Step 2b: Restore dependencies (Cached unless .csproj changes!)
RUN dotnet restore "Day21_GovernanceWebApi/Day21_GovernanceWebApi.csproj"

# Step 2c: Copy source code AFTER restore
COPY . .
WORKDIR "/src/Day21_GovernanceWebApi"

# Step 2d: Compile binaries
RUN dotnet build "Day21_GovernanceWebApi.csproj" \
    -c $BUILD_CONFIGURATION \
    --no-restore \
    -o /app/build

# ===================================================================
# STAGE 3: Publish Optimization
# ===================================================================
FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "Day21_GovernanceWebApi.csproj" \
    -c $BUILD_CONFIGURATION \
    --no-restore \
    -o /app/publish \
    /p:UseAppHost=false

# ===================================================================
# STAGE 4: Final Immutable Production Container
# ===================================================================
FROM base AS final
WORKDIR /app

# Copy compiled artifacts from publish stage
COPY --from=publish /app/publish .

# Execution entry point
ENTRYPOINT ["dotnet", "Day21_GovernanceWebApi.dll"]
```

---

## 3. Container Build, Execution & Verification Commands

Execute the following commands in your shell to build and run the hardened container:

### 1. Build the Docker Image
```bash
docker build -t cloud-governance-api:1.0 .
```

**Expected Build Output**:
```text
[+] Building 8.4s (17/17) FINISHED
 => [internal] load build definition from Dockerfile
 => [internal] load .dockerignore
 => [base 1/2] FROM mcr.microsoft.com/dotnet/aspnet:8.0
 => [build 1/5] FROM mcr.microsoft.com/dotnet/sdk:8.0
 => [build 2/5] COPY [Day21_GovernanceWebApi/Day21_GovernanceWebApi.csproj, ...]
 => [build 3/5] RUN dotnet restore ...
 => [build 4/5] COPY . .
 => [build 5/5] RUN dotnet build ...
 => [publish 1/1] RUN dotnet publish ...
 => [final 1/1] COPY --from=publish /app/publish .
 => exporting to image
 => => naming to docker.io/library/cloud-governance-api:1.0
```

### 2. Verify Non-Root User Execution
Inspect the built container image to verify it runs as UID 1654:

```bash
docker inspect cloud-governance-api:1.0 --format='{{.Config.User}}'
```

**Expected Output**:
```text
1654
```

### 3. Run the Container in Detached Mode
Map host port 8080 to container port 8080:

```bash
docker run -d -p 8080:8080 --name governance-api-service cloud-governance-api:1.0
```

### 4. Test the API Endpoints via `curl`
```bash
curl -i http://localhost:8080/api/v1/governance/orphaned-resources?subscriptionId=sub-prod-01
```

**Expected Response (HTTP 200)**:
```text
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Date: Thu, 26 Nov 2026 07:05:00 GMT
Server: Kestrel
Transfer-Encoding: chunked

{"subscriptionId":"sub-prod-01","generatedAtUtc":"2026-11-26T07:05:00Z","totalOrphanedDisks":2,"totalOrphanedNics":1,"totalMonthlyWasteUsd":158.72,...}
```

### 5. Check Image Size
Compare the final image size against the SDK image:

```bash
docker images | grep -E "cloud-governance-api|dotnet"
```

**Expected Output**:
```text
cloud-governance-api   1.0         abc123def456   2 minutes ago   212MB
mcr.microsoft.com/...  8.0-aspnet  fed987cba654   2 weeks ago     208MB
mcr.microsoft.com/...  8.0-sdk     112233445566   2 weeks ago     855MB
```
Notice that our production image is **~212 MB**, shaving off over **640 MB of bloat** compared to the SDK build image.

---

## 4. Verification Checklist
- [ ] Create a comprehensive `.dockerignore` file excluding `.git`, `bin/`, and `obj/`.
- [ ] Implement a 4-stage multi-stage build separating `base`, `build`, `publish`, and `final`.
- [ ] Enforce non-root execution via `USER $APP_UID` (UID 1654).
- [ ] Verify that container image size is reduced by > 70% compared to the SDK image.

---

[Index](index.md) | [Previous](day-26.md) | [Next](day-28.md)
