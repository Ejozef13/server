# Network and service architecture

The household LAN is `192.168.1.0/24`. The router is `192.168.1.1`, the only LAN
DHCP server and gateway. Its DHCP pool and router-wide DNS were preserved.

| Host | Local address observed | Service |
| --- | --- | --- |
| Proxmox | 192.168.1.33 | HTTPS 8006 |
| TrueNAS | 192.168.1.34 | HTTPS 443, SMB 445 |
| Docker VM | 192.168.1.85 | SSH 22, Jellyfin 8096, Navidrome 4533 |
| WireGuard VM | 192.168.1.86 | Local WireGuard UDP 51820 |

The Docker and VPN addresses were DHCP leases during testing; their reservations
were not verified. Example MACs, public IPs, and device identifiers are intentionally
omitted. The existing TrueNAS reservation was matched to its virtual NIC.

WireGuard uses `10.77.77.0/24`: server `.1`, iPhone `.2/32`, Windows `.3/32`.
Clients route only the tunnel-server address and the three approved homelab hosts
through the VPN. No default route or client DNS override is configured.

An nftables forward chain drops traffic unless it matches the explicit TCP allowlist.
NAT applies only to the two VPN client addresses headed to approved LAN hosts.
This avoids requiring static return routes on the household router, but destination
logs see the VPN VM's LAN address rather than the original client VPN address.

The input path to the VPN VM is not hardened by this forwarding chain. Before any
future Internet exposure, review the VM's listening services, host/Proxmox firewall,
updates, endpoint stability, and the intended single UDP port forward.

Local WireGuard tests are complete. WAN ingress and cellular access are not yet
configured or verified. Do not expose Proxmox, NAS administration, or SMB directly.
