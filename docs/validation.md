# Validation record

Evidence here comes from command output and screenshots supplied during the build.
Commands were run by the owner on the actual homelab; the repository workspace did
not connect directly to the household network. No availability percentages or
performance benchmarks are inferred from a successful setup screen.

| Check | Result | Boundary |
| --- | --- | --- |
| Host disk/memory/storage inventory | Passed | Read-only inspection before attachment |
| Proxmox package upgrade and reboot | Passed | No failed units; expected kernel running |
| Installer SHA-256 comparisons | Passed | Official HTTPS checksum sources |
| TrueNAS dashboard authentication | Passed | LAN address matched existing reservation |
| Existing nas pool import | Passed | Online/no reported errors, not a fresh scrub |
| Dataset replacement file preservation | Unverified | Usage changed; original file restoration not demonstrated |
| Desktop SMB folder creation | Passed | music/videos visible from Debian |
| Docker and Compose install | Passed | hello-world ran |
| Saved SMB credential authentication | Passed after correction | File root:root 600; actual password never published |
| Read-only NAS mount after reboot | Passed | CIFS and ro confirmed |
| Media stack boot ordering | Passed after repair | auto ens18 + wait-online + mount dependencies |
| Jellyfin login and health check | Passed | Empty libraries; no playback claim |
| Navidrome initial account/login | Passed | Empty music library |
| iPhone WireGuard local handshake | Passed | Home Wi-Fi, private LAN endpoint |
| Windows WireGuard tunnel ping | Passed | 4 replies / 0% loss in that test only |
| Windows TCP 8096 through VPN | Passed | Homelab interface, source 10.77.77.3, success; nft counters increased |
| iPhone Navidrome over local tunnel | Owner confirmed | Does not establish external reachability |
| Windows SSH through VPN | Passed | Source 10.77.77.3; TCP 22 success |
| Denied TCP 445 to Docker guest | Connection failed | Not conclusive alone: target listener not independently established |
| VPN firewall/tunnel reboot persistence | Passed | Services active, forwarding 1, rules present, zero failed units |
| Post-reboot client application test | Owner confirmed expected Windows output | Local scope |
| WAN/cellular VPN access | Planned | No external test yet |
| Media playback, backup restore, cold host boot | Planned | Not executed |

VPN VM reboot checks:

```bash
systemctl is-active nftables wg-quick@wg0
sudo /usr/sbin/sysctl net.ipv4.ip_forward
sudo nft list chain inet homelab_vpn forward
systemctl --failed --no-pager
```

Media VM checks:

```bash
findmnt -rn -t cifs -M /mnt/nas-media
systemctl is-active homelab-media.service
cd /home/enrique/homelab
sudo docker compose ps
```
