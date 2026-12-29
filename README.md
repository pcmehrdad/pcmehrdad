# Mehrdad Amini

**Senior DevOps & Platform Engineer** in Istanbul. I run infrastructure from bare metal to Kubernetes and write the Go services that live on it — mostly for crypto and blockchain products.

[LinkedIn](https://www.linkedin.com/in/pcmehrdad/) · [neo24.net](https://neo24.net) · pcmehrdad@gmail.com · open to remote, hybrid (Istanbul) and B2B roles · UTC+3

### Now

- **CoinRocket** — DevOps & Infrastructure Engineer (Istanbul)
- **Arzinja** — DevOps & Infrastructure Consultant: 100+ VMs on 11 Proxmox hosts, 10+ MikroTik routers on a WireGuard network, Talos Kubernetes, GitLab CI, a Go order-matching engine
- **Neo24.net** — my own product: reads 32 blockchains block by block and delivers incoming payments by API, WebSocket, webhook and Telegram

### How I build

Every service is containerized, configured by environment and ready to run as many replicas on any host. Databases and Redis stay separate services; nothing is hard-coded to one machine or domain. I like dockerizing and automating things more than anything else in this job.

### Featured

| Project | What it does |
|---|---|
| [proxmox-hetzner](https://github.com/ariadata/proxmox-hetzner) | Install Proxmox VE on Hetzner dedicated servers without a KVM console · 336★ |
| [neo24.net](https://neo24.net) | Multi-chain payment watch for 32 chains (EVM, Bitcoin family, Tron, Solana, TON, Cardano, XRP) |
| [argo-mcp](https://github.com/pcmehrdad/argo-mcp) | Single-tenant MCP gateway in Go exposing Proxmox, Kubernetes, MikroTik, Cloudflare, Hetzner & more behind one bearer token with audit logging |
| [neo-mirror](https://github.com/pcmehrdad/neo-mirror) | Lightweight pull-through cache for Docker/OCI registries and apt, dnf, apk mirrors — a small Nexus alternative, in Go |
| [neo-cdn](https://github.com/pcmehrdad/neo-cdn) | Self-hosted public CDN in Go with an S3-compatible API, multi-master sync and on-the-fly image transforms |
| [neo-fs](https://github.com/pcmehrdad/neo-fs) | Self-hosted multi-master file server in Go with tokenized download links and modular access rules |
| [neo-proxy](https://github.com/pcmehrdad/neo-proxy) | HTTP + SOCKS5 proxy in Go that forwards through a single VLESS/VMess/Trojan/WireGuard link, with a TUN gateway mode |
| [traefik-proxy-manager](https://github.com/ariadata/traefik-proxy-manager) | Web UI and control plane for Traefik: proxy hosts, ACME SSL, access lists, WAF, TCP/UDP streams |
| [go-socks5-proxy](https://github.com/ariadata/go-socks5-proxy) | SOCKS5 server with user authentication, in Go |
| [tongen](https://github.com/ariadata/tongen) | TON wallet address generator, in Go |
| [dc-gitlab](https://github.com/ariadata/dc-gitlab) | GitLab CE with Docker Compose behind a reverse proxy |
| [md-viewer-lite](https://github.com/ariadata/md-viewer-lite) | Offline Markdown viewer for Windows, in Rust and Tauri |

More Docker Compose stacks at [github.com/ariadata](https://github.com/ariadata). Most of my work lives on a private Gitea; I publish tools here one by one.

### Stack

**Infra** — Proxmox VE · Hetzner · Kubernetes (Talos, k3s) · Argo CD · Docker · Terraform · Ansible · GitLab CI
**Network** — MikroTik RouterOS · WireGuard · NetBird · Traefik · Nginx · Cloudflare
**Code** — Go · PHP / Laravel · Python · Bash
**Data** — PostgreSQL · ClickHouse · Redis · RabbitMQ · NATS · MongoDB
**Blockchain** — full nodes, RPC gateways, per-block transfer indexing, wallet backends
**AI** — MCP servers that let AI agents operate infrastructure with an audit log
