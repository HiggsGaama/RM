---
layout: default
title: Day 26 - Multi-Stage Docker Builds & Non-Root Security (Light Day)
---

[Index](index.md) | [Previous](day-25.md) | [Next](day-27.md)

# Day 26: Multi-Stage Docker Builds & Non-Root Security (Light Day)

Today is a **Light Architecture Day**. Fridays are dedicated to cloud infrastructure standards, container security posture, image optimization mechanics, and active-recall interview preparation.

Shipping enterprise .NET 8 microservices to Kubernetes, Azure Container Apps, or AWS ECS requires lean, hardened container images. Bloated images with root privileges slow deployment times, increase autoscaling latency, and present severe security liabilities. Today we analyze **Multi-Stage Docker Builds**, **Layer Caching**, and **Non-Root Execution** in .NET 8.

---

## 1. First-Principles Concept Breakdown

### The Anatomy of a Multi-Stage Docker Build
A naive single-stage Dockerfile compiles and runs inside the .NET SDK image:
- **The Bloat Problem**: The `dotnet/sdk:8.0` image weighs over **850 MB**! It contains Node.js, Roslyn compilers, MSBuild, NuGet caches, and C++ build tools—none of which are needed to run a compiled binary in production.
- **The Multi-Stage Solution**: We declare distinct, isolated build environments within a single `Dockerfile`:
  1. **Build Stage (`mcr.microsoft.com/dotnet/sdk:8.0`)**: Mounts source code, restores packages, compiles binaries, and outputs an optimized `/publish` directory.
  2. **Runtime Stage (`mcr.microsoft.com/dotnet/aspnet:8.0`)**: A lightweight base image (~200 MB, or ~100 MB for Chiseled Ubuntu) containing only the core runtime and Kestrel.
  3. **The Artifact Hand-off**: We copy *only* the compiled `/publish` binaries from the build stage into the runtime stage. Compilers, source code, and intermediate `.obj` files are discarded completely.

```
Stage 1: SDK Build Environment (850MB+)
┌──────────────────────────────────────────────┐
│ dotnet restore -> dotnet build -> publish   │
└──────────────────────┬───────────────────────┘
                       │ (COPY --from=publish /app/publish)
                       ▼
Stage 2: Production Runtime Environment (~200MB)
┌──────────────────────────────────────────────┐
│ mcr.microsoft.com/dotnet/aspnet:8.0          │
│ Contains ONLY compiled DLLs & Runtime        │
│ Runs as non-root user 'app' (UID 1654)       │
└──────────────────────────────────────────────┘
```

### Docker Layer Caching & The "Restore Before Source" Pattern
Docker builds cache layers based on instruction text and file content hashes:
- If a layer's files have not changed, Docker skips execution and reuses the cached layer.
- **The Anti-Pattern**: Running `COPY . .` followed by `RUN dotnet restore`. Every minor change to a single `.cs` file invalidates the restore layer, forcing Docker to re-download all NuGet packages across the network on every build.
- **The Optimization Pattern**:
  ```dockerfile
  # 1. Copy ONLY the project/solution files first
  COPY ["CloudGovernanceApi/CloudGovernanceApi.csproj", "CloudGovernanceApi/"]
  # 2. Restore dependencies (Cached unless .csproj changes!)
  RUN dotnet restore "CloudGovernanceApi/CloudGovernanceApi.csproj"
  # 3. Copy source files AFTER restore
  COPY . .
  ```
  Now, editing C# code never triggers a NuGet re-download. Builds complete in seconds rather than minutes.

### Container Security: The Non-Root Mandate (`USER app`)
By default, Docker containers run as the Linux `root` user (UID 0).
- **The Security Threat**: If an attacker discovers a Remote Code Execution (RCE) vulnerability or container breakout in your API, they gain root-level access to the host kernel, storage volumes, and network namespace.
- **The .NET 8 Built-in User (`app`)**: Starting in .NET 8, Microsoft pre-configures a non-privileged user named **`app`** (UID 1654, GID 1654) in all official Linux images.
- **Privileged Port Constraints**: Linux prohibits non-root users from binding to ports below 1024 (e.g. port 80). In response, .NET 8 changes the default ASP.NET Core listening port to **8080** (`ASPNETCORE_HTTP_PORTS=8080`).

---

## 2. Container Security Hardening Checklist

When auditing containerized cloud microservices for production readiness, enforce:
- [ ] **Multi-stage isolation**: Final runtime image must not contain `dotnet/sdk` or source code files.
- [ ] **Non-root user enforcement**: `USER $APP_UID` or `USER app` must be declared in the final stage.
- [ ] **Port configuration**: Services must listen on port 8080 or unprivileged ports (> 1024).
- [ ] **Minimal surface area**: Use `.dockerignore` to block `.git`, `bin/`, `obj/`, `.vs/`, `.env`, and test results.
- [ ] **Immutable root filesystem**: In Kubernetes, configure `securityContext.readOnlyRootFilesystem = true`.

---

## 3. Official Documentation Targets
1. [Secure .NET Containers (Microsoft Learn)](https://learn.microsoft.com/en-us/dotnet/core/docker/build-container?tabs=windows#secure-containers)
2. [Docker Multi-Stage Builds Documentation](https://docs.docker.com/build/building/multi-stage/)
3. [CIS Docker Benchmark Guidance](https://www.cisecurity.org/benchmark/docker)

---

## 4. Active-Recall Interview Flashcards

### Card 1: What is the primary operational benefit of multi-stage Docker builds?
> **Answer**: Multi-stage builds dramatically reduce final container image size (from ~850MB SDK to ~200MB runtime) and eliminate security vulnerabilities by leaving compilers, source code, build tools, and package caches behind in intermediate build stages. Only the compiled output binaries are copied to the production image.

### Card 2: Why must `.csproj` files be copied before source code in a Dockerfile?
> **Answer**: To leverage Docker's layer caching mechanism. NuGet restoration (`dotnet restore`) is expensive and time-consuming. Copying `.csproj` files and restoring first allows Docker to cache the restored package layer. Subsequent source code modifications invalidate only the code copy and compilation layers, skipping the restore step and accelerating CI/CD build pipelines.

### Card 3: Why does .NET 8 default to port 8080 instead of port 80?
> **Answer**: Because .NET 8 images run as the non-root user `app` (UID 1654) by default. On Linux, unprivileged non-root users are restricted from binding to privileged ports below 1024 (such as port 80). Defaulting to port 8080 (`ASPNETCORE_HTTP_PORTS=8080`) enables seamless non-root execution without requiring root capabilities.

### Card 4: What is the purpose of a `.dockerignore` file in enterprise CI/CD?
> **Answer**: It prevents unnecessary, sensitive, or bulky local files (such as `.git` history, local build artifacts `bin/` and `obj/`, IDE settings `.vs/`, and secret files `.env`) from being packaged into the Docker build context. This keeps the build context upload small and fast while preventing secret leaks.

### Card 5: What is a "Chiseled" Ubuntu container image in the context of .NET?
> **Answer**: Chiseled images are ultra-minimal, distroless container images developed by Canonical and Microsoft. They contain no package manager (no `apt`), no shell (no `bash` or `sh`), and only the absolute minimum shared libraries required to run .NET. They shrink image sizes down to ~100MB and virtually eliminate CVE vulnerabilities.

---

## 5. Verification Checklist
- [ ] Understand the role separation between `dotnet/sdk` and `dotnet/aspnet` base images.
- [ ] Optimize Docker layer caching using the "Restore Before Source" pattern.
- [ ] Understand why non-root execution (`USER app`, UID 1654) is a mandatory cloud security baseline.
- [ ] Answer all 5 active-recall flashcards from memory.

---

[Index](index.md) | [Previous](day-25.md) | [Next](day-27.md)
