# Observability lab: Prometheus + Grafana

**Status: configuration reference; physical deployment and metrics validation pending.**

This optional stack is designed for a separate Linux machine (such as the Raspberry Pi 5) or a suitably resourced guest. It does not change the existing three-VM media/VPN topology or household router. Avoid deploying on the memory-constrained media VM without measuring headroom first.

```mermaid
flowchart LR
  node[Linux Node Exporter targets - future] -. restricted metrics requests .-> p[Prometheus]
  p --> g[Grafana]
  user[Administrator] -->|SSH port forwarding| g
```

## Start with a small, isolated deployment

Use Docker Compose v2.26+; review current supported multi-architecture releases and set explicit image tags or digests for `PROMETHEUS_IMAGE` (prom/prometheus) and `GRAFANA_IMAGE` (grafana/grafana). Put these variables and a unique `GRAFANA_ADMIN_PASSWORD` in a private mode-600 environment file outside the repository. Never commit that file or publish rendered Compose output containing secrets.

```bash
docker compose --env-file /path/to/private.env config --quiet
docker compose --env-file /path/to/private.env up -d
docker compose --env-file /path/to/private.env ps
```

Run commands from this directory. Ports bind to loopback only. For remote administration, use a trusted SSH connection from your workstation:

```bash
ssh -N -L 3000:127.0.0.1:3000 -L 9090:127.0.0.1:9090 user@monitoring-host
```

Open http://localhost:3000 for Grafana and http://localhost:9090 for Prometheus. Sign in and check the provisioned Prometheus data source. Start with Prometheus self-scraping, then use Grafana Explore to query `up` and `scrape_duration_seconds`.

## Expand safely

Install Node Exporter on selected Linux guests only after checking their release and firewall configuration. Limit TCP 9100 to the monitoring machine; do not expose metrics on the Internet. Add actual verified host addresses under a new Prometheus scrape job in compose.yaml; never publish private host identifiers or credentials. For Linux metrics, use queries such as:

- CPU busy: `100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))`
- RAM usage: `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)`
- Filesystem free bytes: `node_filesystem_avail_bytes`

## Acceptance checklist

- [ ] Compose configuration resolves, and both containers start on the selected hardware.
- [ ] Prometheus self-target reports UP; Grafana returns the same query results.
- [ ] Node Exporter targets report UP and show plausible CPU, memory and filesystem metrics.
- [ ] A controlled exporter stop changes target state; restart restores it.
- [ ] Restart the monitoring machine and verify dashboards/data persist.
- [ ] Record actual storage/memory usage, versions, and sanitized screenshots.
- [ ] Confirm no monitoring ports are reachable from untrusted networks.

Stop with `docker compose --env-file /path/to/private.env down`; do not add `-v` unless intentionally deleting monitoring data. This repository contains no live credentials or availability claims. Alerting, Proxmox-specific metrics and independent backup/restore validation are separate future milestones.
