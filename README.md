# Portfolio Infrastructure

I deploy my camera portfolio as an NGINX container on a VPS.

- **Deployment.** The [GitHub Actions workflow](.github/workflows/docker-image.yml) runs [HTTP smoke tests](scripts/smoke-test.sh) before publishing the image tagged with the commit SHA. The deploy job uses SSH over Tailscale to start that version with Docker Compose. [Build and deployment for `be2022c`](https://github.com/element665/Website/actions/runs/46858974964) both passed.
- **Rollback.** If Compose fails its startup checks, the workflow attempts to restart the previous image when a different tag was recorded. The deploy job reports failure so the release can be investigated.
- **Monitoring.** The [Prometheus alert rules](monitoring/alerts.yml) distinguish a disconnected Cloudflare tunnel from an unreachable metrics endpoint. The [recovery runbook](docs/runbook.md) lists the checks I use after a host restart.

<div align="center">

**Live site: [peterimkus.com](https://peterimkus.com)** — served from the infrastructure described below.

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Tunnel-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Status](https://img.shields.io/badge/status-production-brightgreen?style=flat-square)
[![CI](https://img.shields.io/github/actions/workflow/status/element665/Website/docker-image.yml?branch=main&style=flat-square&label=CI)](https://github.com/element665/Website/actions/workflows/docker-image.yml)

</div>

---

## What This Is

This repository hosts the infrastructure for my personal portfolio — a site I use with real clients as a **camera and Steadicam operator**.

The site itself is simple. The infrastructure is the point.

Every decision here — from container strategy to networking model — was made the same way I'd make it in a professional engineering environment: **weighing security, cost, reliability, and maintainability against each other**, and being able to defend the outcome.

This is a career-transition project. It is also a production system I actively depend on.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    PUBLIC INTERNET                      │
└──────────────────────────┬──────────────────────────────┘
                           │ HTTPS
                           ▼
                  ┌────────────────┐
                  │   Cloudflare   │  ← CDN + DDoS protection
                  │    Tunnel      │  ← Outbound-only connection from the server
                  └───────┬────────┘
                          │ Encrypted tunnel (outbound only)
                          ▼
            ┌────────────────────────────────────────────────┐
            │                   Cloud VPS                    │  ← No web port published
            │                                                │
            │  ┌──────────────────────────────────────────┐  │
            │  │              Docker Compose              │  │
            │  │                                          │  │
            │  │  ┌─────────────┐     ┌─────────────┐     │  │
            │  │  │ cloudflared │────▶│    NGINX    │     │  │  ← Tunnel in, static assets baked in
            │  │  └─────────────┘     └─────────────┘     │  │
            │  │                                          │  │
            │  │  ┌────────────────────────────────────┐  │  │
            │  │  │ Prometheus · Grafana · exporters   │  │  │  ← Metrics stay inside the stack
            │  │  │ Grafana is reached over Tailscale  │  │  │
            │  │  └────────────────────────────────────┘  │  │
            │  └──────────────────────────────────────────┘  │
            └────────────────────────────────────────────────┘
```

**No web traffic reaches the server directly.** Visitors only ever talk to Cloudflare. The server opens an outbound tunnel to Cloudflare, and nothing on it serves web traffic on a public port. This is zero-trust networking applied at the infrastructure layer — not bolted on as an afterthought.

---

## Engineering Decisions

> These aren't just implementation choices. They reflect how I approach real-world constraints.

---

### 🔒 Zero Inbound Exposure

| Approach | Why Not |
|---|---|
| Public IP + open ports | Widens attack surface. Requires careful firewall management. |
| Reverse proxy exposed directly | Unnecessary risk for a static site. |
| **Cloudflare Tunnel** ✓ | Outbound-only connection. Nothing is served on the server's public IP. Defense-in-depth. |

Cloudflare Tunnel means the site is **never served from a public port by design**, not by policy. NGINX publishes no host port at all, so there is no web port to open, watch, or forget, even though the VPS has a public IP address.

---

### 🔐 Private Network Access via Tailscale

CI/CD deployment is handled over a private WireGuard-based overlay network using Tailscale, rather than exposing SSH to the public internet.

**Why this matters:**
- Deploys reach the server over the private network, so SSH does not need to be exposed to the public internet
- The GitHub Actions runner joins the private network ephemerally for the duration of the deployment, then is automatically removed
- It authenticates with a Tailscale OAuth client rather than an auth key, so there is no 90-day expiry to break deployments
- The runner is a tagged node (`tag:ci`), so the tailnet ACL can limit what it is allowed to reach
- The deploy step authenticates with an SSH key, not a password
- Eliminates an entire class of brute force exposure

---

### 📦 Fully Baked Container Images

Content is copied into the image at build time. No volume mounts, no runtime file injection.

```dockerfile
# Assets baked in — not mounted at runtime
COPY --from=assemble /out/ /usr/share/nginx/html/
```

**Why this matters:**
- Every running container is built from **the exact commit CI tested**
- Rollbacks are a one-line change (the image tag in `.env`) and a `docker compose up -d` — no state to reconcile — and the deploy does it automatically if a new image fails its health check
- Deployment is deterministic and reproducible
- Eliminates an entire class of runtime configuration drift

I chose this to simulate how static content ships in real production pipelines.

---

### ⚖️ Docker Compose over Kubernetes (Intentionally)

Migrating from Kubernetes to Docker Compose was a deliberate infrastructure decision, not a step backwards.

The small server running this site has constrained resources. Kubernetes introduces significant overhead — control plane components, etcd, the scheduler, and associated memory usage — that is difficult to justify when the workload is a single NGINX container. Docker Compose provides the same declarative, reproducible deployment model with a fraction of the resource cost.

**The right tool for the right environment.** Knowing when *not* to use a technology is as important as knowing how to use it.

---

### 💰 Reliable, Inexpensive and Portable

The site first ran on a self-hosted home server. Recurring power outages there caused avoidable downtime, and a site used with real clients can't keep going offline, so it moved to a small cloud VPS. The trade was a small, predictable monthly cost for a dependable power and network connection. The plan is inexpensive, and there are no per-request or per-gigabyte charges, because Cloudflare serves and caches the traffic.

Because the whole stack is defined in the repository, the move meant changing the deploy target and its secrets and folding the monitoring into the Compose stack, not rebuilding the pipeline.

Real infrastructure work happens inside real budget constraints. Keeping the footprint small, with memory limits on every container and capped logs and metrics retention, is part of the design.

---

### 🛡️ Hardened and Tested, Not Just Configured

NGINX sends a strict Content-Security-Policy, HSTS, `nosniff` and frame-denial headers, and its metrics endpoint lives on an internal-only listener that is never published or tunnelled.

Configuration nobody tests tends to be wrong, so CI checks the running container: the security headers must be present on real pages, scripts and images (not just on error pages), the CSP must allow the embedded video players, cache headers must be sane, and `/stub_status` must not answer on the public port. A regression fails the build before anything is pushed.

---

### 🖼️ Smaller Images, Same Photos

Photos come straight off a phone at about 3000×4000 px, far larger than the cards that show them. A build stage downsizes and re-encodes the JPEGs and strips their EXIF metadata; the originals stay untouched in git.

| | Before | After |
|---|---|---|
| JPEG payload | 16.1 MB | 8.1 MB |
| Gear page (HTML, CSS and all images) | 16.6 MB | 8.6 MB |

Asset URLs also carry a content hash (`styles.css?v=…`), so an edited file reaches returning visitors immediately even though files are cached aggressively.

---

### 📊 Layered Monitoring, Each Layer Answers a Different Question

Several independent monitors watch different stages of the request path, so a failure points at a cause instead of just "the site is down".

| Layer | Tool | What it tells you |
|---|---|---|
| Public URL, from outside | UptimeRobot, with email alerts | Whether visitors can load the site at all. It still works if the whole server, and Prometheus with it, is offline |
| Edge and tunnel | Cloudflare tunnel health emails (down and restored), plus Cloudflare dashboards for traffic, cache performance and errors | Whether the tunnel is connected, and what visitors actually experience: cache hit ratio, status codes, traffic |
| Origin and host | Prometheus and Grafana (in the same Compose stack), with email alerts | NGINX health, tunnel connections, and host CPU, memory and disk |

The split helps with troubleshooting. If the tunnel alert fires, the problem is the connection to Cloudflare. If the tunnel is healthy but UptimeRobot reports the site down, NGINX or the container is the likely cause, and Prometheus confirms it through `nginx_up`. If only the dashboards look off, it is a performance or cache question, not an outage.

Prometheus and Grafana stay metrics-only on purpose: there is no log pipeline to run and maintain on a small server. The Cloudflare dashboards fill in the per-status-code and cache detail that NGINX's metrics don't have.

---

## Repository Layout

```
.
├── .github/workflows/      # CI/CD: build, smoke test, push, deploy
├── .github/dependabot.yml  # Weekly update PRs for base images, Compose images and Actions
├── site/                   # Static site content (HTML, CSS, media)
├── scripts/                # Image optimizer (build stage) and post-build smoke test
├── monitoring/             # Grafana dashboard, alert rules and monitoring notes
├── default.conf            # NGINX server config (security headers, caching)
├── Dockerfile              # Multi-stage build: optimize images, then bake into NGINX
├── docker/
│   ├── docker-compose.yaml # Site, tunnel and monitoring services (the server runs this file)
│   ├── prometheus.yml      # Scrape config for the monitoring stack
│   └── *.env.example       # Names of the secrets the server needs (values are never in git)
├── docs/runbook.md         # Reboot test checklist and dependency update process
└── README.md
```

---

## Deployment Model

| Property | Value |
|---|---|
| Hosting | Small, inexpensive cloud VPS (moved from a home server after power outages caused downtime) |
| Workload type | Docker Compose stack: site, tunnel and monitoring |
| Image strategy | Fully baked, versioned tags; third-party images pinned, with weekly Dependabot update PRs |
| External access | Cloudflare Tunnel (`cloudflared` runs in the same Compose stack; NGINX publishes no host port) |
| Remote access | Tailscale (WireGuard overlay network) |
| State | The site is stateless. Prometheus and Grafana keep their data in named volumes |
| CI/CD | GitHub Actions: build, smoke test, push, deploy over Tailscale |
| Rollback | Automatic on a failed health check; manual by pinning an earlier commit SHA |
| Observability | Layered: UptimeRobot (external), Cloudflare tunnel alerts and dashboards (edge), Prometheus and Grafana (origin), all with email alerts |
| Secrets required | Tunnel token in `tunnel.env` and Grafana credentials in `grafana.env`, both on the server (git-ignored, never in the image) |

---

## CI/CD Pipeline

Every push to `main` that changes the site, the image, the NGINX config, the scripts or the Compose file triggers a GitHub Actions workflow that:

1. Builds the Docker image (a build stage downsizes the photos, and every local asset URL in the HTML gets a content hash like `styles.css?v=1a2b3c4d5e`, so edits are never hidden by browser or Cloudflare caches; originals stay untouched in git)
2. Smoke-tests the running container: security headers are present on real pages, the CSP allows the embedded video players, cache headers are sane, and the internal metrics endpoint is not reachable on the public port. It also checks that the Compose file is valid and that its third-party images can be pulled
3. Pushes the image to Docker Hub, tagged with the git commit SHA (and `latest`)
4. Connects the runner to the private Tailscale network
5. SSHs into the server, resets its git checkout to the deployed commit (so the compose file always matches the image; `.env`, `tunnel.env` and `grafana.env` are git-ignored and untouched), pulls the new image, and runs `docker compose up -d --wait`. If the health check fails it rolls back to the previous SHA

Pull requests run steps 1-2 only. They never push an image or deploy.

```mermaid
flowchart LR
  A["Commit or<br/>pull request"] --> B["Build image"]
  B --> C["Smoke test<br/>headers · CSP · cache · compose"]
  C -->|pull request| Z["Stop: nothing is<br/>pushed or deployed"]
  C -->|push to main| D["Push image to Docker Hub<br/>tagged with the commit SHA"]
  D --> E["Runner joins the tailnet<br/>ephemeral, tag:ci"]
  E --> F["SSH: sync checkout, pull image,<br/>compose up --wait"]
  F -->|healthy| G["Deployed"]
  F -->|unhealthy| H["Roll back to<br/>previous SHA"]
```

The server is never exposed to the public internet at any point in this process.

---

## Monitoring

Prometheus, Grafana and node_exporter run in the same Compose stack as the site, with memory limits and 30 days of metrics retention. Prometheus scrapes the nginx exporter, `cloudflared`'s own metrics endpoint and the host over the internal Compose network, so none of the metrics ports are published. Grafana is bound to the server's loopback interface and is reached over Tailscale. nginx's `stub_status` listener is internal-only (port 8080, never published or tunnelled), and CI fails if it ever answers on the public port. The edge and the public URL are covered separately, see "Layered Monitoring" above. The scrape config is [`docker/prometheus.yml`](docker/prometheus.yml), and the dashboard and alert rules are in [`monitoring/`](monitoring/).

---

## What Went Wrong Along the Way

Real systems fail in specific ways. These are the ones this project taught me, and what changed because of them.

- **Security headers that quietly disappeared.** NGINX drops every server-level `add_header` inside any `location` block that sets its own, so the headers existed in the config but were only sent on error pages. Cache rules now use `expires`, and a CI check fails the build if the headers are missing on real responses.
- **A rollback that redeployed the broken image.** Docker Compose gives shell environment variables priority over the `.env` file, so the rollback kept the new tag. It was caught by testing the deploy script against a stubbed Docker before it ever ran in production; the rollback now overrides the tag explicitly.
- **Docker bypasses the host firewall.** Container ports published by Docker skip the host's `ufw` and INPUT rules, so the metrics ports were readable from the whole LAN. On the home server a boot-time unit added `DOCKER-USER` rules that allowed only Prometheus, and the block was verified from another device. After the move to a VPS with Prometheus in the same stack, the exporters publish no ports at all and Grafana listens on loopback only.
- **Server changes that a deploy would have erased.** While moving to the VPS, the monitoring services were first added to the server's own Compose file. Every deploy resets the server's checkout to the deployed commit, so the next one would have wiped them. The changes went through a branch and a pull request first, which is how the deploy is meant to work.
- **A setting that would have vanished at the first deploy.** Compose fills `${VAR}` references from the shell or from `.env`, not from `env_file`, and the deploy rewrites `.env` each time. A Grafana setting kept there would have come up empty. It was caught in review before merging, and such settings now live in the env file the container reads directly.
- **Caches that would have outlived the change.** One-year `immutable` headers on files whose names never change would have hidden every future edit from returning visitors. Asset URLs now carry a content hash.

---

## Roadmap

- [x] Run `cloudflared` as a Compose service alongside NGINX
- [x] Automated rollback on failed health check post-deploy
- [x] Pinned images with automated update pull requests
- [x] Move hosting from a home server to a cloud VPS
- [ ] Server configuration as code (Ansible)
- [ ] Provision Grafana datasource and dashboards from the repo
- [ ] GitOps-style deployment workflow

---

## Why This Project Exists

I'm transitioning from a decade of work as a camera and Steadicam operator into DevOps and platform engineering. This project is the evidence of that transition — not a tutorial I followed, but a system I designed, built, and actively use.

The portfolio it hosts shows where I came from. The infrastructure it runs on shows where I'm going.

---

<div align="center">

**Built from scratch · No tutorial · Actively maintained**

All rights reserved. The code and content are not licensed for reuse.

</div>
