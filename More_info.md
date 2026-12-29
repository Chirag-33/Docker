Docker & Containers — Interview & Production Revision Notes

A practical, GitHub-ready guide to Docker fundamentals, Dockerfile best practices, docker-compose.yml patterns for Django/FastAPI backends, production gotchas, and essential commands.

Table of Contents
Core Concepts (Images, Containers, Isolation, Registries)
Storage: Named Volumes vs. Bind Mounts
Networking & Port Mapping
Dockerfile Mastery (Caching, ARG vs ENV, ENTRYPOINT vs CMD, Multi-Stage)
Django + Docker Setup (PYTHONDONTWRITEBYTECODE, 0.0.0.0, Pipenv, settings.py)
Docker Compose & Production Reliability
Logging, Security & Hygiene# Docker & Containers — Interview & Production Revision Notes

A practical, GitHub-ready guide to Docker fundamentals, `Dockerfile` best practices, `docker-compose.yml` patterns for Django/FastAPI backends, production gotchas, and essential commands.

---

## Table of Contents

1. [Core Concepts (Images, Containers, Isolation, Registries)](#1-core-concepts-images-containers-isolation-registries)
2. [Storage: Named Volumes vs. Bind Mounts](#2-storage-named-volumes-vs-bind-mounts)
3. [Networking & Port Mapping](#3-networking--port-mapping)
4. [Dockerfile Mastery (Caching, `ARG` vs `ENV`, `ENTRYPOINT` vs `CMD`, Multi-Stage)](#4-dockerfile-mastery)
5. [Docker Compose & Production Reliability](#5-docker-compose--production-reliability)
6. [Logging, Security & Hygiene](#6-logging-security--hygiene)
7. [Docker Command Cheat Sheet](#7-docker-command-cheat-sheet)
8. [Essential Linux & Shell (`.sh`) Basics](#8-essential-linux--shell-sh-basics)

---

## 1. Core Concepts (Images, Containers, Isolation, Registries)

### 1.1 Docker Images (Immutable Blueprints & Layers)
- A **Docker image** is a read-only, immutable template (blueprint) containing your app code, runtime, libraries, and OS dependencies.
- **Immutable means you cannot edit an existing image.** Every time you change a `Dockerfile` and rebuild, Docker creates a **new** image (leaving old unused images on disk until you prune them).
- **Layered Architecture:** Almost every instruction in a `Dockerfile` (`FROM`, `RUN`, `COPY`, `ADD`) creates a new read-only layer stacked on top of the previous one:
  - Because layers are append-only, deleting a big file in a *later* `RUN rm ...` instruction does **not** shrink the earlier layer—that's why cleanup commands should be chained inside the same `RUN` step (or handled with multi-stage builds).

### 1.2 Docker Containers (Running Instances)
- A **container** is a live, running instance created from an image (like an object created from a class).
- Each container has a unique **Container ID**, its own isolated filesystem/network/processes, and holds temporary writable data only while it exists.
- You can spin up **multiple independent containers from the same image**.
- Stopped containers still occupy disk space until removed (`docker rm` / `docker container prune`).

### 1.3 How Docker Achieves Isolation
Even though containers share the **same host OS kernel** (unlike Virtual Machines, which boot separate OS kernels), each container feels like its own lightweight machine thanks to two Linux kernel features:
1. **Namespaces:** Isolate what a container can *see*—its own **PIDs** (process tree), **network stack / IP**, **filesystem mount**, and **hostname**.
2. **cgroups (Control Groups):** Limit how much **CPU** and **RAM** a container can *use*, preventing one container from starving the host.

### 1.4 Docker Hub & Container Registries
- A **registry** is where images are stored, versioned, and shared (like GitHub for container images).
- **Docker Hub** is the default public registry maintained by Docker (hosting official images like `python`, `postgres`, `nginx`, `redis`, plus community/private repos). Other common production registries include **AWS ECR**, **GCP Artifact Registry**, and **GitHub Container Registry (GHCR)**.

---

## 2. Storage: Named Volumes vs. Bind Mounts

Without external storage, **all data inside a container vanishes** if the container is deleted or recreated. Docker solves this with **Volumes** and **Bind Mounts**.

| Feature | Named Volume (`my_vol:/var/lib/postgresql/data`) | Bind Mount (`./src:/app`) |
| :--- | :--- | :--- |
| **Where it lives** | Managed by Docker inside `/var/lib/docker/volumes/` | Any host path you specify on disk |
| **Safety** | Safe from accidental host path mistakes; works cleanly across OSes | Risky in prod—easy to break permissions or delete/move host paths |
| **Best used for** | **Databases** (`postgres`, `redis`), persistent prod uploads | **Local development** (live code hot-reloading without rebuilding) |

```yaml
services:
  db:
    image: postgres:16
    volumes:
      - postgres_data:/var/lib/postgresql/data   # Named volume (safe for prod)

  web:
    build: .
    volumes:
      - ./app:/code                              # Bind mount (dev hot-reload only)

volumes:
  postgres_data:
```

> **Production rule:** Use **named volumes** (or managed cloud DBs/object storage like S3) in production; avoid bind mounts in prod because host file permissions (`UID`/`GID` mismatches) and missing directories cause hard-to-debug failures.

---

## 3. Networking & Port Mapping

### 3.1 Docker Network Drivers
- **`bridge` (Default & Most Common):** Creates an isolated private virtual network on the host. Containers on the same custom bridge network (such as a `docker-compose.yml` project) talk to each other automatically using their **service name as a DNS hostname** (e.g., `DB_HOST=postgres` or `REDIS_HOST=redis`).
- **`host`:** Removes network isolation between the container and the host—the container shares the host machine's IP and ports directly (used when you need maximum network performance or host-level access).
- **`none` / `overlay`:** Niche/advanced (`none` = no network at all; `overlay` = multi-host networking for Docker Swarm).

### 3.2 Port Mapping (`HOST:CONTAINER`)
Syntax: `-p <host_port>:<container_port>` (left side = host, right side = container).

```bash
docker run -d -p 8000:8000 my-django-app
```

**Cloud VM Mental Model (e.g., GCP / AWS EC2):**
Suppose your Django app listens on port `8000` inside the container, and you open TCP port `8000` in your GCP VM firewall:
1. External traffic hits `GCP_VM_IP:8000`.
2. If you **forgot** `-p 8000:8000` in Docker, the VM receives the request, **but nothing forwards it into the container**—the connection fails/refuses.
3. With `-p 8000:8000` (or Nginx proxying to it), traffic flows cleanly: `Internet -> Cloud Firewall (8000) -> Docker Host (8000) -> Container (8000)`.

> **Security Rule — Never expose internal services to the public internet:**
> Do **not** add `ports:` for internal services like PostgreSQL (`5432`) or Redis (`6379`) in production `docker-compose.yml`. Your `web` container can still reach `postgres:5432` over the internal Docker bridge network without exposing your database to attackers on the internet!

---

## 4. Dockerfile Mastery

### 4.1 Layer Caching (Order Matters!)
Docker reads a `Dockerfile` **top to bottom**. Once a layer changes, Docker invalidates the cache and **rebuilds every line below it**.

Put things that rarely change (`requirements.txt`, OS packages) **above** things that change every commit (`COPY . .`):

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# 1. Copy ONLY dependencies first (cached unless requirements.txt changes!)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 2. Copy application code LAST (changes frequently)
COPY . .
```

### 4.2 `.dockerignore`
Works like `.gitignore`—prevents Docker from copying huge or sensitive folders into the build context before `COPY . .` runs. Without it, builds become slow, images bloat, and cache invalidates constantly.

```text
# .dockerignore
.git
__pycache__/
*.pyc
.venv/
venv/
.env
.env.*
node_modules/
*.log
```

### 4.3 `ARG` vs `ENV` (Common Source of Bugs & Secret Leaks)
| Instruction | Available During | Survives Into Running Container? | Use For |
| :--- | :--- | :---: | :--- |
| **`ARG`** | `docker build` **only** | No (unless reassigned to `ENV`) | Build flags like `PYTHON_VERSION=3.11` |
| **`ENV`** | Build **and** Runtime | **Yes** (baked into image metadata!) | Non-secret runtime defaults (`PYTHONDONTWRITEBYTECODE=1`) |

> **Never pass secrets (`DB_PASSWORD`, API keys) via `ARG` or `ENV` in a `Dockerfile`!** Anyone with `docker history` or `docker inspect` can read baked-in `ENV` values (and `ARG` values appear in image layer history). Inject secrets at **runtime** via `env_file` or a secrets manager.

### 4.4 `ENTRYPOINT` vs `CMD`
- **`ENTRYPOINT`:** The fixed executable that always runs when the container starts.
- **`CMD`:** Default arguments passed to `ENTRYPOINT` (or the default command if no `ENTRYPOINT` is set), **easily overridden** at `docker run` time.

```dockerfile
# If you use CMD alone:
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000"]
# `docker run my-image bash` -> cleanly overrides CMD and opens a bash shell for debugging!

# If you combine ENTRYPOINT + CMD:
ENTRYPOINT ["python", "manage.py"]
CMD ["runserver", "0.0.0.0:8000"]
# `docker run my-image migrate` -> runs `python manage.py migrate`
```

### 4.5 Exec Form vs. Shell Form (`PID 1` Problem)
Inside a container, your main process runs as **`PID 1`**. In Linux, `PID 1` has special signal-handling rules (`SIGTERM` for graceful shutdown).

- **Bad (Shell form):** `CMD gunicorn config.wsgi:application`
  Wraps your app inside `/bin/sh -c "..."`. The shell becomes `PID 1` and often **does not forward `SIGTERM`** to Gunicorn—causing 10-second hangs and ungraceful `SIGKILL` crashes during deploys, plus zombie processes.
- **Good (Exec form — JSON array):** `CMD ["gunicorn", "config.wsgi:application"]`
  Runs Gunicorn directly as `PID 1` so `docker stop` triggers a clean, graceful shutdown.
- **Extra safety:** Run with `docker run --init` (or `init: true` in Compose / `tini`) so `tini` handles signal forwarding and reaps zombie child processes cleanly.

### 4.6 Multi-Stage Builds (Smaller & Safer Prod Images)
Compile/install heavy build dependencies (`gcc`, `build-essential`) in Stage 1 (`builder`), then copy only the installed packages and app code into a clean Stage 2 image—cutting image size dramatically and reducing attack surface.

```dockerfile
# Stage 1: Builder
FROM python:3.11-slim AS builder
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends gcc libpq-dev
COPY requirements.txt .
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

# Stage 2: Final Lightweight Runtime
FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir /wheels/* && rm -rf /wheels
COPY . .
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000"]
```

---

## 5. Docker Compose & Production Reliability

`docker-compose.yml` defines and connects all services (`web`, `postgres`, `redis`, `nginx`) on a shared bridge network with a single `docker compose up` command.

### 5.1 Production-Ready `docker-compose.yml` Example
Notice three critical production habits below:
1. **`env_file` for secrets** (`.env.runtime` injected by Jenkins/CI at deploy time, never committed to Git) + non-secret config in `environment`.
2. **`healthcheck` + `condition: service_healthy`** instead of plain `depends_on`! Plain `depends_on: postgres` only waits for the container to *start*, **not** for PostgreSQL to finish initializing—causing Django to crash on boot. Docker checks exit codes: **`0` = healthy**, **any non-zero = unhealthy**.
3. **`restart: unless-stopped`** so containers recover automatically after crashes or server reboots.

```yaml
services:
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    env_file:
      - .env.runtime
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 5s
      retries: 5
    # No `ports:` exposed -> only accessible inside Docker network!

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

  web:
    build: .
    restart: unless-stopped
    init: true
    env_file:
      - .env.runtime
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
      REDIS_URL: redis://redis:6379/0
    ports:
      - "8000:8000"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8000/health/ || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 3

volumes:
  postgres_data:
```

### 5.2 Automating Startup With `.sh` Entrypoint Scripts
Instead of manually running `docker exec -it ...` to migrate and collect static files on every deploy, automate it with a shell script (`entrypoint.sh`):

```bash
#!/bin/sh
set -e  # Exit immediately if any command fails

python manage.py migrate --noinput
python manage.py collectstatic --noinput

# `exec` replaces the shell so gunicorn becomes PID 1!
exec gunicorn config.wsgi:application --bind 0.0.0.0:8000 --workers 3
```

---

## 6. Logging, Security & Hygiene

### 6.1 Logging Strategy
- **Log to `stdout` / `stderr`** (standard `print()` or Python `logging` to console)—do **not** write log files inside the container filesystem (they disappear on container removal or silently fill up the disk).
- Configure **log rotation** on Docker's `json-file` driver so container logs don't eat all VM disk space:
  ```yaml
  logging:
    driver: "json-file"
    options:
      max-size: "10m"
      max-file: "3"
  ```

### 6.2 Container Security Basics
- **Don't run as `root`:** Create and switch to a non-root user in your `Dockerfile`:
  ```dockerfile
  RUN useradd --create-home appuser
  USER appuser
  ```
- **Use minimal base images** (`python:3.11-slim` instead of full `python:3.11`—fewer installed OS tools = fewer CVEs/vulnerabilities).
- **Scan images for CVEs** in CI/CD (e.g., `docker scout cves my-image` or `trivy image my-image`).

---

## 7. Docker Command Cheat Sheet

### Images
```bash
docker pull python:3.11-slim          # Download image from registry
docker build -t myapp:latest .        # Build image from Dockerfile in current dir
docker images                         # List local images
docker history myapp:latest           # Inspect layers & sizes
docker rmi myapp:latest               # Delete an image
```

### Containers
```bash
docker run -d -p 8000:8000 --name web myapp   # Run detached (-d) with port mapping
docker run -it myapp bash                     # Run interactively with a shell
docker ps                                     # List running containers
docker ps -a                                  # List all containers (including stopped)
docker stop web / docker start web            # Stop / start a container
docker rm web                                 # Remove a stopped container
docker logs -f web                            # Stream container logs
docker exec -it web sh                        # Open shell inside a running container
```

### Volumes & Networks
```bash
docker volume ls                              # List volumes
docker volume create my_vol                   # Create a named volume
docker run -v my_vol:/data myapp              # Attach volume to container
docker volume rm my_vol                       # Remove volume

docker network ls                             # List networks
docker network create app_net                 # Create custom bridge network
docker run --network app_net myapp            # Attach container to network
docker network inspect app_net                # Debug connected containers & DNS/IPs
```

### Docker Compose
```bash
docker compose up -d                          # Build (if needed) and start in background
docker compose down                           # Stop and remove containers & default network
docker compose down -v                        # Same as above + DELETE named volumes (careful!)
docker compose build --no-cache               # Force full rebuild without cache
docker compose ps                             # Status of compose services
docker compose logs -f web                    # Tail logs for `web` service
docker compose exec web python manage.py migrate  # Run one-off command in running service
```

### Debugging & Cleanup
```bash
docker inspect web                            # Full JSON metadata (IP, env, mounts, health)
docker stats                                  # Live CPU, RAM, network I/O usage
docker top web                                # Processes running inside container
docker exec -it web ping postgres             # Test container-to-container DNS resolution

docker container prune                        # Remove all stopped containers
docker image prune                            # Remove dangling/unused images
docker system prune                           # Clean stopped containers, unused networks, dangling images
```

---

## 8. Essential Linux & Shell (`.sh`) Basics

Handy commands when working inside containers (`docker exec -it ... sh`) or writing deployment scripts:

| Command | Purpose | Common Example |
| :--- | :--- | :--- |
| `pwd` | Print current working directory | `pwd` |
| `ls` | List files (`-a` shows hidden like `.env`, `-l` shows permissions/sizes) | `ls -la` |
| `cd` | Change directory | `cd /app` |
| `mkdir` | Create directory (`-p` creates nested parents) | `mkdir -p logs/app` |
| `touch` | Create an empty file (or update its timestamp) | `touch .env.runtime` |
| `cat` | Print file contents to terminal | `cat .env.runtime` |
| `echo` | Print text or write to a file | `echo "DEBUG=False" > .env` |
| `rm` | Remove files (`-rf` removes folders recursively—use carefully!) | `rm -rf __pycache__` |
| `chmod +x` | Make a `.sh` script executable | `chmod +x entrypoint.sh` |
Docker Command Cheat Sheet
Essential Linux & Shell (.sh) Basics
1. Core Concepts (Images, Containers, Isolation, Registries)
1.1 Docker Images (Immutable Blueprints & Layers)
A Docker image is a read-only, immutable template (blueprint) containing your app code, runtime, libraries, and OS dependencies.
Immutable means you cannot edit an existing image. Every time you change a Dockerfile and rebuild, Docker creates a new image (leaving old unused images on disk until you prune them).
Layered Architecture: Almost every instruction in a Dockerfile (FROM, RUN, COPY, ADD) creates a new read-only layer stacked on top of the previous one:
Because layers are append-only, deleting a big file in a later RUN rm ... instruction does not shrink the earlier layer—that's why cleanup commands should be chained inside the same RUN step (or handled with multi-stage builds).
1.2 Docker Containers (Running Instances)
A container is a live, running instance created from an image (like an object created from a class).
Each container has a unique Container ID, its own isolated filesystem/network/processes, and holds temporary writable data only while it exists.
You can spin up multiple independent containers from the same image.
Stopped containers still occupy disk space until removed (docker rm / docker container prune).
1.3 How Docker Achieves Isolation

Even though containers share the same host OS kernel (unlike Virtual Machines, which boot separate OS kernels), each container feels like its own lightweight machine thanks to two Linux kernel features:

Namespaces: Isolate what a container can see—its own PIDs (process tree), network stack / IP, filesystem mount, and hostname.
cgroups (Control Groups): Limit how much CPU and RAM a container can use, preventing one container from starving the host.
1.4 Docker Hub & Container Registries
A registry is where images are stored, versioned, and shared (like GitHub for container images).
Docker Hub is the default public registry maintained by Docker (hosting official images like python, postgres, nginx, redis, plus community/private repos). Other common production registries include AWS ECR, GCP Artifact Registry, and GitHub Container Registry (GHCR).
1.5 Containers vs. Virtual Machines (VMs)

One of the most common warm-up interview questions:

Feature	Docker Container	Virtual Machine (VM)
OS Kernel	Shares the host OS kernel	Boots its own full guest OS kernel
Size	Megabytes (typically 50–300 MB)	Gigabytes (10+ GB)
Startup Time	Milliseconds to seconds	Minutes
Isolation	Process-level (Linux Namespaces + cgroups)	Hardware-level (Hypervisor)
Best for	Microservices, web apps, CI/CD parity	Running different OS kernels, strict multi-tenant isolation
2. Storage: Named Volumes vs. Bind Mounts

Without external storage, all data inside a container vanishes if the container is deleted or recreated. Docker solves this with Volumes and Bind Mounts.

Feature	Named Volume (my_vol:/var/lib/postgresql/data)	Bind Mount (./src:/app)
Where it lives	Managed by Docker inside /var/lib/docker/volumes/	Any host path you specify on disk
Safety	Safe from accidental host path mistakes; works cleanly across OSes	Risky in prod—easy to break permissions or delete/move host paths
Best used for	Databases (postgres, redis), persistent prod uploads	Local development (live code hot-reloading without rebuilding)
yaml
services:
  db:
    image: postgres:16
    volumes:
      - postgres_data:/var/lib/postgresql/data   # Named volume (safe for prod)
  web:
    build: .
    volumes:
      - ./app:/code                              # Bind mount (dev hot-reload only)
volumes:
  postgres_data:

Production rule: Use named volumes (or managed cloud DBs/object storage like S3) in production; avoid bind mounts in prod because host file permissions (UID/GID mismatches) and missing directories cause hard-to-debug failures.

3. Networking & Port Mapping
3.1 Docker Network Drivers
bridge (Default & Most Common): Creates an isolated private virtual network on the host. Containers on the same custom bridge network (such as a docker-compose.yml project) talk to each other automatically using their service name as a DNS hostname (e.g., DB_HOST=postgres or REDIS_HOST=redis).
host: Removes network isolation between the container and the host—the container shares the host machine's IP and ports directly (used when you need maximum network performance or host-level access).
none / overlay: Niche/advanced (none = no network at all; overlay = multi-host networking for Docker Swarm).
3.2 Port Mapping (HOST:CONTAINER)

Syntax: -p <host_port>:<container_port> (left side = host, right side = container).

bash
docker run -d -p 8000:8000 my-django-app

Cloud VM Mental Model (e.g., GCP / AWS EC2): Suppose your Django app listens on port 8000 inside the container, and you open TCP port 8000 in your GCP VM firewall:

External traffic hits GCP_VM_IP:8000.
If you forgot -p 8000:8000 in Docker, the VM receives the request, but nothing forwards it into the container—the connection fails/refuses.
With -p 8000:8000 (or Nginx proxying to it), traffic flows cleanly: Internet -> Cloud Firewall (8000) -> Docker Host (8000) -> Container (8000).

Security Rule — Never expose internal services to the public internet: Do not add ports: for internal services like PostgreSQL (5432) or Redis (6379) in production docker-compose.yml. Your web container can still reach postgres:5432 over the internal Docker bridge network without exposing your database to attackers on the internet!

4. Dockerfile Mastery
4.1 Layer Caching (Order Matters!)

Docker reads a Dockerfile top to bottom. Once a layer changes, Docker invalidates the cache and rebuilds every line below it.

Put things that rarely change (requirements.txt, OS packages) above things that change every commit (COPY . .):

dockerfile
FROM python:3.11-slim
WORKDIR /app
# 1. Copy ONLY dependencies first (cached unless requirements.txt changes!)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
# 2. Copy application code LAST (changes frequently)
COPY . .
4.2 .dockerignore

Works like .gitignore—prevents Docker from copying huge or sensitive folders into the build context before COPY . . runs. Without it, builds become slow, images bloat, and cache invalidates constantly.

text
# .dockerignore
.git
__pycache__/
*.pyc
*.pyo
*.pyd
*.sqlite3
.venv/
venv/
env/
.env
.env.*
node_modules/
*.log

Syntax Tip: Dockerfile instructions (FROM, WORKDIR, COPY, RUN, CMD, ENV) are technically case-insensitive, but UPPERCASE is the universal convention for readability and editor highlighting. Always leave a space between the instruction and argument (WORKDIR /code, not WORKDIR/code).

4.3 COPY vs. ADD

Both copy files into the image, but interviewers often ask the difference:

COPY (Preferred): Only copies local files/directories from your build context into the container. Predictable and explicit.
ADD (Avoid unless needed): Does everything COPY does, plus automatically extracts local .tar archives and can fetch remote URLs (which hurts caching and security). Use COPY by default.
4.4 ARG vs ENV (Common Source of Bugs & Secret Leaks)
Instruction	Available During	Survives Into Running Container?	Use For
ARG	docker build only	No (unless reassigned to ENV)	Build flags like PYTHON_VERSION=3.11
ENV	Build and Runtime	Yes (baked into image metadata!)	Non-secret runtime defaults (PYTHONDONTWRITEBYTECODE=1)

Never pass secrets (DB_PASSWORD, API keys) via ARG or ENV in a Dockerfile! Anyone with docker history or docker inspect can read baked-in ENV values (and ARG values appear in image layer history). Inject secrets at runtime via env_file or a secrets manager.

4.5 ENTRYPOINT vs CMD
ENTRYPOINT: The fixed executable that always runs when the container starts.
CMD: Default arguments passed to ENTRYPOINT (or the default command if no ENTRYPOINT is set), easily overridden at docker run time.
dockerfile
# If you use CMD alone:
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000"]
# `docker run my-image bash` -> cleanly overrides CMD and opens a bash shell for debugging!
# If you combine ENTRYPOINT + CMD:
ENTRYPOINT ["python", "manage.py"]
CMD ["runserver", "0.0.0.0:8000"]
# `docker run my-image migrate` -> runs `python manage.py migrate`
4.6 Exec Form vs. Shell Form (PID 1 Problem)

Inside a container, your main process runs as PID 1. In Linux, PID 1 has special signal-handling rules (SIGTERM for graceful shutdown).

Bad (Shell form): CMD gunicorn config.wsgi:application Wraps your app inside /bin/sh -c "...". The shell becomes PID 1 and often does not forward SIGTERM to Gunicorn—causing 10-second hangs and ungraceful SIGKILL crashes during deploys, plus zombie processes.
Good (Exec form — JSON array): CMD ["gunicorn", "config.wsgi:application"] Runs Gunicorn directly as PID 1 so docker stop triggers a clean, graceful shutdown.
Extra safety: Run with docker run --init (or init: true in Compose / tini) so tini handles signal forwarding and reaps zombie child processes cleanly.
4.7 Multi-Stage Builds (Smaller & Safer Prod Images)

Compile/install heavy build dependencies (gcc, build-essential) in Stage 1 (builder), then copy only the installed packages and app code into a clean Stage 2 image—cutting image size dramatically and reducing attack surface.

dockerfile
# Stage 1: Builder
FROM python:3.11-slim AS builder
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends gcc libpq-dev
COPY requirements.txt .
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt
# Stage 2: Final Lightweight Runtime
FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir /wheels/* && rm -rf /wheels
COPY . .
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000"]
5. Django + Docker Setup
5.1 Complete Django Dockerfile (Dev vs. Prod)
dockerfile
FROM python:3.11-slim
# 1. Keep Python clean & logs real-time in containers
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
# 2. Set working directory inside the container
WORKDIR /code
# 3. Install dependencies first (leverages Docker layer cache)
COPY requirements.txt /code/
RUN pip install --no-cache-dir -r requirements.txt
# 4. Copy project files
COPY . /code/
# Dev only: CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
# Production:
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000"]
PYTHONDONTWRITEBYTECODE=1: Stops Python from writing .pyc compiled bytecode files (__pycache__/*.pyc) inside the container, keeping the image cleaner.
PYTHONUNBUFFERED=1: Sends stdout/stderr directly to the terminal without buffering so docker logs shows errors and prints in real time.
Why 0.0.0.0:8000 (and NOT 127.0.0.1:8000)? Inside a container, 127.0.0.1 (localhost) only listens to traffic coming from inside that same container—meaning Docker port mapping (-p 8000:8000) won't reach your app! 0.0.0.0 listens on all network interfaces so host traffic can enter.
5.2 If Using Pipenv Instead of requirements.txt
dockerfile
RUN pip install --no-cache-dir pipenv
COPY Pipfile Pipfile.lock /code/
RUN pipenv install --system --deploy
--system: Installs packages directly into the container's system Python instead of creating an unnecessary virtualenv (the container itself is already isolated).
--deploy: Fails the build immediately if Pipfile.lock is missing or out of sync with Pipfile—preventing "works on my machine" surprises.
5.3 Connecting Django settings.py to Postgres in Compose

If HOST is left empty or set to localhost, Django tries to connect to a local Unix socket / localhost inside the web container and crashes. Set HOST to the Postgres Compose service name (e.g., postgres or db):

python
# settings.py
import os
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ.get("POSTGRES_DB", "app_db"),
        "USER": os.environ.get("POSTGRES_USER", "postgres"),
        "PASSWORD": os.environ.get("POSTGRES_PASSWORD", "postgres"),
        "HOST": os.environ.get("POSTGRES_HOST", "postgres"),  # Must match Compose service name!
        "PORT": os.environ.get("POSTGRES_PORT", "5432"),
    }
}

Common Postgres Container Clarifications:

POSTGRES_DB, POSTGRES_USER, and POSTGRES_PASSWORD only initialize the isolated PostgreSQL container—they never touch any Postgres installed on your host machine.
container_name in Compose is optional: setting it makes docker ps / docker logs easier to read, while omitting it lets Compose auto-name containers (required if you ever scale a service with --scale web=3).
6. Docker Compose & Production Reliability

docker-compose.yml defines and connects all services (web, postgres, redis, nginx) on a shared bridge network with a single docker compose up --build command.

Modern Compose v2 Note: Do not include version: "3.9" at the top of docker-compose.yml (it is obsolete in Compose v2), and use docker compose (with a space) instead of the legacy docker-compose command.

6.1 Production-Ready docker-compose.yml Example

Notice three critical production habits below:

env_file for secrets (.env.runtime injected by Jenkins/CI at deploy time, never committed to Git) + non-secret config in environment.
healthcheck + condition: service_healthy instead of plain depends_on! Plain depends_on: postgres only waits for the container to start, not for PostgreSQL to finish initializing—causing Django to crash on boot. Docker checks exit codes: 0 = healthy, any non-zero = unhealthy.
restart: unless-stopped so containers recover automatically after crashes or server reboots.
yaml
services:
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    env_file:
      - .env.runtime
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 5s
      retries: 5
    # No `ports:` exposed -> only accessible inside Docker network!
  redis:
    image: redis:7-alpine
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
  web:
    build: .
    restart: unless-stopped
    init: true
    env_file:
      - .env.runtime
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
      REDIS_URL: redis://redis:6379/0
    ports:
      - "8000:8000"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8000/health/ || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 3
volumes:
  postgres_data:
6.2 Serving Django Static Files With Nginx (Shared Volume)

Gunicorn should not serve static/media files directly in production—Nginx should. In Docker Compose, web runs collectstatic into a shared named volume that nginx mounts as read-only (:ro) and serves directly:

yaml
services:
  web:
    build: .
    volumes:
      - static_volume:/code/staticfiles
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - static_volume:/usr/share/nginx/html/static:ro
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      web:
        condition: service_healthy
volumes:
  static_volume:
6.3 Automating Startup With .sh Entrypoint Scripts & Migration Gotcha

For a single-container setup, you can automate migrate and collectstatic in an entrypoint.sh script:

bash
#!/bin/sh
set -e  # Exit immediately if any command fails
python manage.py migrate --noinput
python manage.py collectstatic --noinput
# `exec` replaces the shell so gunicorn becomes PID 1!
exec gunicorn config.wsgi:application --bind 0.0.0.0:8000 --workers 3

Production Scaling Gotcha (Zero-Downtime Deploys):

If you run multiple replicas (--scale web=3), putting migrate inside entrypoint.sh causes 3 containers to run migrations simultaneously (race conditions) and delays healthchecks.
Better in multi-container prod: Run python manage.py migrate --noinput once as a separate CI/CD release step before swapping traffic to the new containers, and write backward-compatible migrations (e.g., add nullable columns first before removing old ones) so old containers don't crash while new ones roll out.
7. Logging, Security & Hygiene
7.1 Logging Strategy
Log to stdout / stderr (standard print() or Python logging to console)—do not write log files inside the container filesystem (they disappear on container removal or silently fill up the disk).
Configure log rotation on Docker's json-file driver so container logs don't eat all VM disk space:
yaml
logging:
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "3"
7.2 Container Security Basics
Don't run as root: Create and switch to a non-root user in your Dockerfile:
dockerfile
RUN useradd --create-home appuser
USER appuser
Use minimal base images (python:3.11-slim instead of full python:3.11—fewer installed OS tools = fewer CVEs/vulnerabilities).
Scan images for CVEs in CI/CD (e.g., docker scout cves my-image or trivy image my-image).
8. Docker Command Cheat Sheet
Images
bash
docker pull python:3.11-slim          # Download image from registry
docker build -t myapp:latest .        # Build image from Dockerfile in current dir
docker images                         # List local images
docker history myapp:latest           # Inspect layers & sizes
docker rmi myapp:latest               # Delete an image
Containers
bash
docker run -d -p 8000:8000 --name web myapp   # Run detached (-d) with port mapping
docker run -it myapp bash                     # Run interactively with a shell
docker ps                                     # List running containers
docker ps -a                                  # List all containers (including stopped)
docker stop web / docker start web            # Stop / start a container
docker rm web                                 # Remove a stopped container
docker logs -f web                            # Stream container logs
docker exec -it web sh                        # Open shell inside a running container
Volumes & Networks
bash
docker volume ls                              # List volumes
docker volume create my_vol                   # Create a named volume
docker run -v my_vol:/data myapp              # Attach volume to container
docker volume rm my_vol                       # Remove volume
docker network ls                             # List networks
docker network create app_net                 # Create custom bridge network
docker run --network app_net myapp            # Attach container to network
docker network inspect app_net                # Debug connected containers & DNS/IPs
Docker Compose
bash
docker compose up -d --build                    # Build and start in background
docker compose down                           # Stop and remove containers & default network
docker compose down -v                        # Same as above + DELETE named volumes (careful!)
docker compose build --no-cache               # Force full rebuild without cache
docker compose ps                             # Status of compose services
docker compose logs -f web                    # Tail logs for `web` service
docker compose exec web python manage.py migrate  # Run one-off command in running service
Debugging & Cleanup
bash
docker inspect web                            # Full JSON metadata (IP, env, mounts, health)
docker stats                                  # Live CPU, RAM, network I/O usage
docker top web                                # Processes running inside container
docker exec -it web ping postgres             # Test container-to-container DNS resolution
docker container prune                        # Remove all stopped containers
docker image prune                            # Remove dangling/unused images
docker system prune                           # Clean stopped containers, unused networks, dangling images
9. Essential Linux & Shell (.sh) Basics

Handy commands when working inside containers (docker exec -it ... sh) or writing deployment scripts:

Command	Purpose	Common Example
pwd	Print current working directory	pwd
ls	List files (-a shows hidden like .env, -l shows permissions/sizes)	ls -la
cd	Change directory	cd /app
mkdir	Create directory (-p creates nested parents)	mkdir -p logs/app
touch	Create an empty file (or update its timestamp)	touch .env.runtime
cat	Print file contents to terminal	cat .env.runtime
echo	Print text or write to a file	echo "DEBUG=False" > .env
rm	Remove files (-rf removes folders recursively—use carefully!)	rm -rf __pycache__
chmod +x	Make a .sh script executable	chmod +x entrypoint.sh
