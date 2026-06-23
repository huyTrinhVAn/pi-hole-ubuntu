# Homelab — Self-Hosted Network Services

A personal homelab running on Ubuntu Server 26.04 LTS in VirtualBox, managed entirely via SSH and Linux CLI.

## Services
- **Pi-hole** — network-wide DNS ad blocker, running in Docker

## Stack
- Ubuntu Server 26.04 LTS (no GUI)
- Docker + Docker Compose
- Bridged networking (VM has dedicated LAN IP: 192.168.1.102)

## Architecture
See [docs/architecture.md](docs/architecture.md)

## Runbook
See [docs/runbook.md](docs/runbook.md)

## Incident Log
See [logs/incident-log.md](logs/incident-log.md)
