# Self-Hosted Homelab

**Three VMs. One 16 GB server. Storage, streaming, and a locally tested VPN.**

I'm a computer science student at George Mason University, and I built this lab to
understand what happens behind the services I use: Linux, virtual machines,
storage, containers, and networking. I wanted something useful at home and a
project I could explain in an engineering interview—not just a list of installed apps.

The biggest constraint was simple: this runs on my family's network. The router
stays the only DHCP server and default gateway. Every networking change needed a
clear purpose, a small scope, and a way to undo it.

## Infrastructure engineering highlights

- **Virtualization:** three isolated VMs with explicit memory/CPU budgets on one 16 GB Proxmox host.
- **Linux operations:** resolved a DHCP/network-online race using systemd and CIFS mount dependencies; verified guest reboot startup.
- **Networking and access control:** WireGuard split tunneling, per-device keys, nftables allowlisting and tunnel-path validation with packet counters.
- **Storage and reliability:** imported an existing ZFS pool, separated writable app state from read-only media mounts, and documented the single-disk recovery limitations.
- **Observability:** optional [Prometheus + Grafana configuration and validation runbook](monitoring/README.md) for a separate Linux monitoring node (deployment pending).

## What I built

| Component | Implementation | Verified result |
| --- | --- | --- |
| Hypervisor | Proxmox VE 9.2.25 | Updated host, booted new kernel, active storage, no failed units |
| Storage | TrueNAS Community Edition 25.10.7 | Imported existing single-disk ZFS pool; SMB file access |
| Applications | Debian 13, Docker 26.1.5, Compose 2.26.1 | Jellyfin and Navidrome login and startup after VM reboot |
| VPN | Dedicated Debian VM, WireGuard, nftables | Separate iPhone and Windows peers; local encrypted access and reboot persistence |

**Current scope: local VPN connectivity.** I tested the tunnel on home Wi-Fi and
verified traffic used WireGuard rather than bypassing it over the LAN. Expanding
to access from outside home is a later milestone. Media playback, restore testing,
and full-host cold-start behavior are also future validation work.

## Architecture

```mermaid
flowchart TB
    clients[Desktop file managers] -->|Authenticated SMB| nas
    router[Home router: only DHCP server and gateway] --- pve
    subgraph pve[Proxmox host: 16 GB physical RAM]
        nas[VM 100: TrueNAS
8 GiB RAM / 2 vCPUs
32 GiB boot disk + physical HDD]
        apps[VM 101: Debian Docker
2 GiB RAM / 2 vCPUs
Jellyfin + Navidrome]
        vpn[VM 102: Debian WireGuard
1 GiB RAM / 1 vCPU
nftables restricted forwarding]
    end
    apps -->|Read-only SMB media mount| nas
    phone[iPhone: local VPN test] -->|WireGuard| vpn
    laptop[Windows laptop: local VPN test] -->|WireGuard| vpn
    vpn -->|Approved TCP ports only| apps
    vpn -->|Approved TCP ports only| nas
    vpn -->|Approved admin port| admin[Proxmox web administration]
    remote[Future outside-home clients] -. future expansion .-> router
```

[Network details](docs/architecture.md) · [Hardware and budget](architecture/hardware.md)

## Hardware and limits

- Intel Core i7-10700F, ASRock B460M, 16 GB installed RAM (about 15 GiB reported).
- Neo Forza 240 GB SSD: Proxmox and VM boot disks.
- Western Digital 1 TB HDD: existing `nas` ZFS pool, attached only to TrueNAS.
- No integrated GPU, so I am prioritizing direct playback instead of assuming
  hardware transcoding is available.
- One data disk means **no disk-failure redundancy**. Snapshots are not independent backups.

## Storage organization

```text
nas/
├── photos/
├── media/
│   ├── music/
│   └── videos/
│       ├── movies/
│       ├── shows/
│       ├── concerts/
│       └── myvideos/
└── projects/
```

The three top-level sections are SMB datasets/shares. The media subfolders are
ordinary directories. Jellyfin has Movies, Shows, Concerts, and personal-video
libraries. Navidrome reads music separately. Desktop SMB access can write files;
the application VM mounts media read-only and keeps databases on its SSD.

## How I built it

1. Inspected disks, memory, existing pools, and Proxmox storage before touching data.
2. Fixed subscription-only package sources, updated Proxmox, and verified a reboot.
3. Verified installer checksums, created TrueNAS, installed on a virtual boot disk,
   and only then attached the existing HDD and imported its pool.
4. Set up a dedicated SMB user and organized the three storage sections.
5. Installed minimal Debian, Docker, and Compose; verified `hello-world`.
6. Mounted NAS media using protected credentials, read-only SMB, and systemd automount.
7. Deployed Jellyfin and Navidrome with persistent volumes, CPU/memory limits,
   bounded logs, and no host networking.
8. Diagnosed a boot race and made the media stack depend on its actual NAS mount.
9. Built a separate WireGuard VM with per-device keys and a restrictive forwarding
   allowlist; tested handshakes, tunnel traffic, NAT counters, and service restart.

I built this step by step with AI-assisted guidance, using my actual command output
and screenshots to decide what to do next. The parts that taught me the most were
the failures: [build journal](docs/build-journal.md) and [troubleshooting](docs/troubleshooting.md).

## Configuration and guides

- [Proxmox host and VM configuration](proxmox/README.md)
- [TrueNAS storage and SMB setup](truenas/setup.md)
- [Docker Compose and startup configuration](docker/README.md)
- [WireGuard configuration, firewall, and revocation](wireguard/README.md)
- [Validation evidence and boundaries](docs/validation.md)
- [Security rules](docs/security.md)
- [Lessons learned](docs/lessons-learned.md)
- [Portfolio and resume wording](docs/portfolio.md)
- [Screenshot capture list](screenshots/README.md)

Configuration examples are sanitized references, not unattended provisioning scripts.
Never copy example keys or credentials into a live environment.

## Next milestones

- Add media and verify scanning, direct playback, and resource use.
- Expand the locally tested VPN to outside-home access and verify over cellular.
- Pin container images to tested digests and establish an update workflow.
- Test recovery from independent backups and document the results.
- Test NAS-unavailable recovery and full-host startup ordering.
- Add small, reviewed Bash automation before considering Ansible or OpenTofu.
- Deploy and validate the [optional Prometheus/Grafana monitoring reference](monitoring/README.md); add restricted Node Exporter targets and record real evidence.

AM (on a separate desktop) and April (on a Raspberry Pi) are separate projects;
future VPN integration is planned, not implemented here.
