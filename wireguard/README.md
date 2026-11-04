# WireGuard: locally tested split tunnel

VM 102: Debian 13, 1 GiB RAM, 1 vCPU, 8 GiB boot disk, DHCP on ens18.
Installed `wireguard` and `nftables`. Initial forwarding was 0 and ruleset empty.
Server and client keys were generated on their respective devices. Actual keys,
MAC addresses, and public endpoints are deliberately excluded from this repo.

## Identities and local test configuration

| Peer | Tunnel address | Client platform |
| --- | --- | --- |
| Server | 10.77.77.1/24 | Debian |
| Phone | 10.77.77.2/32 | iPhone WireGuard app |
| Laptop | 10.77.77.3/32 | Windows WireGuard app |

Server file contains ONE Interface and TWO Peer sections. Client Interface
sections belong only on their client devices, never appended to the server.
Use [server.conf.example](server.conf.example) and
[client.conf.example](client.conf.example). Replace every placeholder privately.
Keys are not transferable shared passwords: only public keys cross devices.

The first test routed only 10.77.77.1/32 and validated a local handshake and laptop
ping. Then client AllowedIPs expanded to the exact three LAN host /32 addresses.
Endpoint remains the private LAN address 192.168.1.86:51820 for current testing.
No client DNS override, default route, or automatic connect-on-demand is configured.

## Restricted forwarding

[homelab.nft](homelab.nft) permits only:

| Destination | TCP ports |
| --- | --- |
| Proxmox 192.168.1.33 | 8006 |
| TrueNAS 192.168.1.34 | 443, 445 |
| Docker 192.168.1.85 | 22, 8096, 4533 |

Return established/related traffic is allowed; the forward default policy is drop.
NAT is restricted to the two peers headed to these three hosts. No router static
route is required for the tested return path. Forwarding restrictions do not
restrict traffic terminating on the VPN VM itself; this is not an input firewall.

## Persisted startup

Backed up `/etc/nftables.conf` and configured it to load the reviewed rules:

```nft
#!/usr/sbin/nft -f
flush ruleset
include "/etc/wireguard/homelab.nft"
```

This full-ruleset replacement is appropriate only for the inspected dedicated VPN
VM, which originally had no rules. Never run it on Proxmox or the Docker VM.
Syntax was checked with `sudo nft --check --file /etc/nftables.conf` before loading.

Install [override.conf.example](override.conf.example) as
`/etc/systemd/system/wg-quick@wg0.service.d/override.conf`. The dependency orders
nftables before WireGuard; ExecStartPost enables IPv4 forwarding only after tunnel
startup, and ExecStopPost disables it. Do not additionally persist forwarding via
an early sysctl file without reviewing ordering.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now nftables.service
sudo systemctl enable wg-quick@wg0.service
sudo systemctl restart wg-quick@wg0.service
```

After VM reboot, both units were active, forwarding was 1, restricted rules were
present, and no failed units were listed. Fresh client handshakes and a Windows
application test with expected tunnel source were confirmed.

## Validate and stop

```bash
sudo wg show
sudo nft list chain inet homelab_vpn forward
sudo /usr/sbin/sysctl net.ipv4.ip_forward
```

`wg show` hides the private key by default. Do not use `wg showconf`, `wg ... dump`,
or print wg0.conf in screenshots. On Windows with Homelab active:

```powershell
Test-NetConnection 192.168.1.85 -Port 8096
```

Check InterfaceAlias Homelab, SourceAddress 10.77.77.3, TcpTestSucceeded True and
increasing server forwarding counters. A successful test over Wi-Fi with the VPN
off proves ordinary LAN connectivity only.

Immediate rollback:

```bash
sudo systemctl stop wg-quick@wg0
sudo /usr/sbin/sysctl net.ipv4.ip_forward
```

Expect forwarding 0. To keep the tunnel disabled after reboot, also disable its
unit. BindsTo stops WireGuard if nftables is stopped through systemd, but manually
flushing/deleting rules does not trigger that dependency. Do not edit live rules
casually while forwarding is on. Review and test changes with rollback available.

## Add or remove a device

Generate a unique keypair on the new client, assign an unused /32, add its public
key to the server, and explicitly extend the firewall/NAT source set. Adding a
peer alone is insufficient because the current rules name only .2 and .3.

To revoke: remove the corresponding Peer block from the protected server config,
remove its address from rules, and apply the reviewed changes. A WireGuard restart
briefly interrupts remaining peers. If a private key is exposed, replace that
identity and its public-key registration; do not merely rename the tunnel.

## Future external expansion

A private comparison found the router WAN IPv4 matched the observed public IPv4;
this suggests inbound hosting may be possible, not that it is verified. Future
work: stable DHCP reservations, review host input exposure, approve a single UDP
51820 port forward, set public/DDNS endpoints, and test over cellular. Preserve
router DHCP/DNS/gateway behavior. Never forward NAS, Proxmox, SMB, or media ports
directly to the Internet. Public IP changes and overlapping remote LAN subnets
must be considered. Current examples demonstrate local connectivity only.
