# Troubleshooting notes

| Symptom | Evidence and diagnosis | Correction |
| --- | --- | --- |
| Proxmox update failed | First task interrupted; retry showed enterprise 401 | Back up sources, disable subscription entries, use signed no-subscription source |
| Garbled installer display | Reconnecting noVNC did not help | VMware-compatible virtual display made installer readable |
| Console appears frozen | SSH or NAS HTTPS still responds | Diagnose display independently; do not infer OS failure from stale output |
| Debian sudo missing | sudo: command not found; su succeeded | Install sudo as root, add enrique to sudo, reconnect |
| Compose package absent | docker-compose-v2 unavailable | Inspect apt-cache; install Debian docker-compose v2 |
| fstab errors | Mount entry split into multiple logical lines | Restore backup; append one correctly formatted entry; validate before reboot |
| SMB error 13 | Kernel STATUS_LOGON_FAILURE | Correct protected credential file, not blanket permission changes |
| Media stack inactive after boot | Mount error 101: network unreachable | Enable matching ifupdown wait service; auto ens18 with DHCP; retest reboot |
| Standalone unit verifier cannot find NAS mount | Mount exists in /run/systemd/generator and runtime deps resolve | Check systemctl show/load state and actual reboot behavior |
| WireGuard handshake but no app proof | Forward counters zero | Activate client, verify /32 routes and tunnel source in Test-NetConnection |
| sysctl not found | User PATH lacks /usr/sbin | Use sudo /usr/sbin/sysctl |
| Pasted commands combine unexpectedly | Trailing backslash or password prompt consumes next line | Run one command at a time, wait for prompt; never put secrets in commands |

WireGuard rollback inside VM 102:

```bash
sudo systemctl stop wg-quick@wg0
```

The configured ExecStopPost disables IPv4 forwarding. Verify with sysctl. If needed,
explicitly set `sudo /usr/sbin/sysctl -w net.ipv4.ip_forward=0`. For any unexpected
household connectivity problem, turn client tunnels off and stop the VPN guest;
investigate before adding further changes. Do not reset the router as a diagnostic shortcut.
