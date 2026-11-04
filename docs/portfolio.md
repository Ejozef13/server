# Portfolio wording

## Resume

- Built a three-VM Proxmox homelab on a 16 GB host, integrating TrueNAS ZFS storage,
  a Debian Docker media server, and a dedicated WireGuard gateway.
- Deployed Jellyfin and Navidrome with persistent volumes, read-only SMB media
  mounts, resource limits, and systemd mount dependencies; validated automatic
  service startup after guest reboots.
- Configured separate iPhone and Windows WireGuard peers with split tunneling and
  an nftables port allowlist; verified local tunneled application access using
  client source addresses and forwarding counters.

Do not claim external remote-access validation, production availability, tested
backup recovery, or performance improvements until those checks are actually run.

## LinkedIn draft

I've been building a self-hosted homelab to understand infrastructure beyond just
running an app on my computer.

On one 16 GB machine, I now have three Proxmox VMs: TrueNAS for storage, Debian
running Jellyfin and Navidrome through Docker Compose, and a dedicated WireGuard
VM with separate identities for my iPhone and Windows laptop.

The most useful part wasn't the install screens. It was diagnosing a DHCP startup
race that prevented my media mount from coming online after a reboot, and learning
to prove VPN traffic actually crossed the tunnel instead of taking the direct
Wi-Fi route. I used logs, systemd dependencies, Windows network tests, and nftables
counters to check the results.

The VPN currently works locally; outside-home access is my next expansion. Media
playback and backup recovery are also on the validation roadmap.

This is a learning project, and I'm documenting both the working configuration
and the mistakes so I can reproduce it and explain the tradeoffs.

Repository: https://github.com/Ejozef13/server

Before posting, attach only reviewed screenshots with unrelated personal details
removed. Use the validation record to keep future wording accurate.
