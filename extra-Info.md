Cloud, DevOps & Backend Architecture — Interview Revision Notes

A practical, GitHub-ready guide covering cloud hosting models (VMs vs. Serverless), Nginx, Jenkins CI/CD, Kubernetes, observability (Grafana/Prometheus/Loki), message queues (Celery + RabbitMQ vs. Redis), and core backend system fundamentals.

(Companion guides: Docker notes live in docker_revision_notes.md, and Django ORM/model notes live in django_orm_revision_notes.md.)

Table of Contents
Hosting Models: VMs vs. Serverless (GCP Cloud Run)
Nginx (Reverse Proxy, Static Files & Load Balancing)
Jenkins & CI/CD (GitHub Webhooks)
Kubernetes (K8s) Essentials
Monitoring, Logging & Alerting (Grafana, Prometheus, Loki, Sentry)
Background Jobs & Messaging (Celery + RabbitMQ vs. Redis)
Core Backend, SQL & API Interview Essentials
1. Hosting Models: VMs vs. Serverless (GCP Cloud Run)

In a typical backend, you usually run 4–5 services: Nginx, Web App (Django/FastAPI + Gunicorn/Uvicorn), PostgreSQL, Redis, and a Background Worker (Celery). Here is how the common cloud deployment options compare:

1.1 Comparing VM Setups vs. Serverless
Architecture	How It Works	Pros	Cons
1 VM (Direct on OS)	Install Nginx, Python, Redis, Postgres directly on one Ubuntu VM	Cheap (1 server)	OS dependency clashes, hard to rebuild ("snowflake server"), no process isolation
Multiple VMs (1 per service)	VM1 = Web, VM2 = Postgres, VM3 = Redis, connected via private VPC firewall	Isolated per machine	Expensive (4x OS CPU/RAM overhead), slow manual setup across 4 VMs
1 VM + Containers (Compose)	1 VM running all 5 services isolated on a private bridge network	Cheap (1 VM), 1-command rebuild, only Nginx exposed	Limited to 1 VM; if that VM dies or traffic outgrows it, manual scaling
Serverless (GCP Cloud Run)	GCP spins your app container up on demand per HTTP request and shuts it down when idle	Zero VM management, auto-scales (0 -> N), pay-per-request	Cold starts (5–10s warmup from 0); must be 100% stateless
1.2 Serverless Rules (GCP Cloud Run / Cloud Functions)
Cold Starts & Keeping Warm: Scaling down to 0 saves money when idle, but the next request waits 2–10s for a fresh instance to boot. Setting min-instances = 1 keeps one instance warm to eliminate cold starts.
Containers MUST Be Stateless: Because Cloud Run destroys idle containers and spawns multiple parallel instances under load, never store persistent databases or user uploads on local disk:
Database 
→
→ Cloud SQL (managed, always-on 24/7 PostgreSQL/MySQL)
Uploaded Files / Media / PDFs 
→
→ Google Cloud Storage (GCS) (or AWS S3)
Cache / Sessions 
→
→ Memorystore (managed Redis)
2. Nginx (Reverse Proxy, Static Files & Load Balancing)

In production, never expose Gunicorn/Uvicorn directly to the internet—put Nginx in front of it:

Reverse Proxy: Accepts public HTTP/HTTPS on ports 80/443 and forwards API requests internally to Gunicorn (127.0.0.1:8000 or web:8000).
Static & Media Files: Serves CSS, JS, and images directly off disk/volume far faster than Python ever could.
SSL/TLS Termination: Handles HTTPS certificates (e.g., Let's Encrypt) in one place before traffic reaches your app.
Slow-Client Buffering: Reads slow mobile/3G requests completely before handing them to Gunicorn, so slow clients don't tie up Python worker threads.
Load Balancing & Rate Limiting: Splits traffic across multiple backend workers/instances and blocks abusive bursts.

Classic Proxy Status Codes in Interviews:

502 Bad Gateway: Nginx is running, but your backend (Gunicorn) is down, crashed, or unreachable.
504 Gateway Timeout: Gunicorn accepted the request, but took too long to respond before Nginx's timeout expired.
3. Jenkins & CI/CD (GitHub Webhooks)
3.1 Manual Deploys vs. Automated Webhooks
Manual: Push code to GitHub 
→
→ log into Jenkins 
→
→ click Build Now.
Automated (Webhook):
Developer runs git push origin main.
GitHub Webhook automatically sends an HTTP POST event to Jenkins.
Jenkins runs the Jenkinsfile pipeline automatically:
CI (Continuous Integration): Pull latest code 
→
→ run linters & unit tests 
→
→ build artifact/container image 
→
→ push image to Registry (Docker Hub / GCP Artifact Registry).
CD (Continuous Deployment): Deploy the new version to your VM, Cloud Run, or Kubernetes cluster, and notify Slack on success/failure.
3.2 Secrets in CI/CD

Never commit .env secrets to Git. Store production credentials (DB_PASSWORD, API keys, JWT secrets) in Jenkins Credentials or a cloud secrets manager, and inject them only at deploy/runtime.

4. Kubernetes (K8s) Essentials

The problem it solves: Managing containers on 1 VM is easy, but once traffic outgrows 1 VM—or you cannot afford downtime if a VM crashes—you need multiple VMs working together as one cluster. Kubernetes automates that fleet.

4.1 The 4 Problems Kubernetes Solves
Self-Healing: Automatically restarts crashed containers—and if an entire VM dies, reschedules its containers onto healthy VMs.
Auto-Scaling: Scales replicas up during traffic spikes (3 -> 20) and back down when quiet.
Zero-Downtime Rolling Updates & Rollbacks: Replaces v1 with v2 gradually (routing traffic only after healthchecks pass), and rolls back automatically if v2 fails.
Service Discovery & Load Balancing: Gives replicas spread across many VMs one stable internal DNS name and splits traffic evenly.
4.2 The 4 Terms to Know for Interviews
Node: A single VM/server in the Kubernetes cluster.
Pod: Smallest deployable unit (wraps your running container).
Deployment: YAML spec declaring desired replicas (replicas: 3) and rolling-update strategy.
Service / Ingress: Service gives Pods a stable internal IP/DNS + load balancer; Ingress (often backed by Nginx) routes external HTTP/HTTPS domains (api.myapp.com) to Services.

Practical Judgment: Don't jump straight to Kubernetes for small apps—start with 1 VM + Compose or Cloud Run + Cloud SQL, and adopt K8s only when multi-node scale or many microservices justify its operational complexity.

5. Monitoring, Logging & Alerting (Grafana, Prometheus, Loki, Sentry)

Key distinction: Grafana does NOT collect or store logs or metrics itself. It is the visualization & alerting UI that queries underlying data stores and turns them into live charts and Slack/PagerDuty alerts.

5.1 The Observability Stack
Pillar	What It Answers	Collector / Store	UI / Alerts
Metrics	"Is CPU at 95%? Did 500 errors spike? What is p95 latency?"	Prometheus (scrapes & stores numbers)	Grafana
Logs	"What did the server print when user #42 failed?"	Loki (+ Promtail/Alloy) or Elasticsearch	Grafana (or Kibana in ELK)
Traces	"Which step took 3s: Nginx, Django, Postgres, or Redis?"	Tempo / Jaeger	Grafana
Error Tracking	"Which exact line of Python threw KeyError?"	Sentry SDK	Sentry dashboard

Interview Tip: Prometheus + Grafana monitors system/API health (latency, RPS, CPU, error rates), while Sentry captures code-level exceptions and stack traces. Real production teams use both together.

6. Background Jobs & Messaging (Celery + RabbitMQ vs. Redis)
6.1 Why Use a Task Queue?

Slow tasks (sending emails, generating PDFs, resizing images, calling slow external APIs) should never block an HTTP request.

Web App (Producer): Enqueues a job message (send_email.delay(order.id)) inside transaction.on_commit(...) and immediately returns 200 OK.
Message Broker (RabbitMQ or Redis): Safely holds pending job messages in a queue.
Worker (Celery Worker): Separate background process that pulls jobs, runs them, and retries on failure.
Scheduler (Celery Beat): Triggers recurring cron jobs (e.g., nightly reports).
6.2 Redis vs. RabbitMQ as Broker (Classic Interview Question)
Feature	Redis	RabbitMQ
Primary design	Ultra-fast in-memory key-value store / cache that also works as a simple queue	Dedicated enterprise message broker built around AMQP
Delivery guarantee	Fast, in-memory (risk of losing queued tasks if RAM fills/crashes without persistence tuning)	Per-message ACKs: keeps message until worker finishes & sends ACK; auto-requeues if worker crashes mid-job
Routing & DLQ	Simple FIFO queues	Rich Exchanges, pattern routing (orders.*), priority queues, Dead Letter Queues (DLQ) for repeated failures
Cross-service	Mostly same stack	Great for microservices across different languages (Python 
→
→ Go/Node/Java)
When to pick	Already running Redis for cache + straightforward background tasks	Mission-critical jobs (payments/orders), zero-loss requirements, complex routing
7. Core Backend, SQL & API Interview Essentials

Interviewers rarely ask you to write nginx.conf, celery.py, or Jenkinsfile boilerplate from memory—they test how components interact, failure modes, and these core fundamentals:

7.1 Database & Caching Performance
SQL & Indexes: INNER JOIN vs LEFT JOIN, GROUP BY / HAVING, composite index column order, and avoiding full table scans.
N+1 Query Problem: Fetching 100 orders and hitting the DB 100 extra times for order.customer. Fix with select_related() (SQL JOIN for ForeignKey/OneToOne) or prefetch_related() (separate batch query for ManyToMany/reverse FK).
Redis Caching: Cache-Aside pattern (check Redis 
→
→ on miss, query DB 
→
→ write to Redis with a TTL), cache invalidation on updates, and graceful fallback if Redis goes down.
7.2 REST APIs, Auth & Reliability
HTTP Methods & Idempotency: PUT (full replace) vs PATCH (partial update); idempotency keys so retried payment/webhook requests never double-charge.
Status Codes: 200/201, 400 Bad Request, 401 Unauthenticated vs 403 Forbidden, 404, 429 Rate Limited, 500, 502/504.
Auth: Session cookies (stateful lookup in DB/Redis, easy instant revoke) vs. JWT (stateless, access + short-lived refresh tokens) and CORS.
Pagination: Offset (LIMIT/OFFSET, simple but slow on deep pages) vs. Cursor/Keyset pagination (fast & consistent on large feeds).
