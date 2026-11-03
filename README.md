# Self-Hosted Homelab

A resource-conscious homelab for learning virtualization, Linux administration,
container orchestration, network security, and infrastructure automation. This
project is also a portfolio of reproducible decisions and verified results.

## Status

**Phase 0: repository foundation.** Proxmox installation and dashboard access
are reported complete by the owner; this cloud session has not inspected the host.
No VMs, containers, shares, or VPN connections are claimed as deployed.

| Completed | In progress | Planned |
| --- | --- | --- |
| Initial project documentation | Hardware and storage verification | TrueNAS, Debian Docker host, WireGuard |
| Owner-reported Proxmox installation | Resource planning | Backups, automation, monitoring |

## Architecture

Solid lines show the reported existing LAN. Dashed lines show planned connections.
VPN traffic will require a separately reviewed forwarding and access policy.

```mermaid
flowchart TB
    clients[Trusted household clients] --- router[NETGEAR RAXE500 router\n192.168.1.1\nOnly LAN DHCP server]
    router --- pve[Proxmox host pve\n192.168.1.33\nOwner reports installed]
    pve -. hosts .-> nas[Planned TrueNAS VM\nReservation 192.168.1.34]
    pve -. hosts .-> apps[Planned Debian Docker VM\nJellyfin and Navidrome]
    pve -. hosts .-> vpn[Planned WireGuard VM]
    apps -. proposed NFS media access .-> nas
    remote[Remote VPN clients] -. encrypted tunnel; ingress pending review .-> vpn
    vpn -. approved destinations only .-> nas
    vpn -. approved destinations only .-> apps
    vpn -. approved administration .-> pve
```

This is a logical diagram, not a deployed bridge or firewall configuration.
See [architecture](docs/architecture.md) and [network safety](docs/security.md).

## Hardware

| Component | Reported specification |
| --- | --- |
| CPU | Intel Core i7-10700F |
| Memory | 16 GB total |
| Motherboard | ASRock B460M |
| Boot SSD | Neo Forza 240 GB |
| Additional HDD | Western Digital 1 TB; ownership and contents unverified |
| Hypervisor | Proxmox VE 9.2, as reported; verify on host |

See [hardware and resource budget](architecture/hardware.md). The CPU has no
integrated graphics; hardware media transcoding must not be assumed available.

## Technology stack

Existing, owner-reported: Proxmox VE. Planned: TrueNAS, Debian Linux, Docker,
Docker Compose, WireGuard, Bash, and Git. Ansible and OpenTofu/Terraform will be
evaluated after manual deployments work. Monitoring is a later milestone.

## Roadmap

1. **Foundation:** document inventory, architecture, safety rules, and evidence.
2. **TrueNAS:** inspect disks, approve storage ownership and VM budget, deploy,
   create shares, and verify access. No disk changes before explicit approval.
3. **Docker:** deploy Debian, install Docker and Compose, mount storage, deploy
   Jellyfin and Navidrome, and validate persistence and restart behavior.
4. **WireGuard:** check CGNAT and router capabilities, review ingress and routing,
   approve any port forwarding, and verify remote access and household stability.
5. **Automation:** start with reviewed Bash tasks, then evaluate Ansible and IaC.
6. **Monitoring:** add lightweight monitoring, alerts, and tested recovery.
7. **Portfolio:** add real screenshots, measured outcomes, lessons, and accurate
   resume bullets after each verified milestone.

Plex and Portainer are optional. AM remains on a separate gaming desktop; April
remains a separate Raspberry Pi project. Neither is allocated this host's memory.

## Working on this project

Start with [getting started](docs/getting-started.md). Work one verified milestone
at a time. Use this task's existing checkout; do not create a Git worktree unless
explicitly requested. This phase has no application dependencies or running
services. No Docker deployment or cloud access to the household LAN is required.

## Security and evidence

The router remains the sole household DHCP server. Administrative interfaces stay
private. Read the [security guidelines](docs/security.md) before infrastructure
work. Never commit credentials, private keys, live environment files, or unredacted
diagnostic output. Snapshots are not independent backups.

Current skills demonstrated by these artifacts: architecture documentation,
resource planning, Git workflows, and explicit network safety constraints.
Deployment and recovery skills will be claimed only after testing.

Screenshots and operational metrics will be added when captured from actual
deployments. See [lessons and decisions](docs/lessons-learned.md).
