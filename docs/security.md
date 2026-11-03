# Security guidelines

## Household network boundary

The NETGEAR router is the only LAN DHCP server and household gateway. Preserve
the DHCP pool, existing reservations, and router-wide DNS. No Pi-hole, AdGuard,
DNS interception, or second DHCP service without explicit approval.

Before every networking change, describe its household impact, affected interfaces,
proposed rules, validation, and rollback. Review bridging, routing, forwarding,
firewall, and port-forwarding changes before execution. Never modify the router
automatically. Verify IP ownership and the TrueNAS reservation's MAC address.

## Host, service, and data boundaries

- Keep Proxmox and TrueNAS administration private; eventual remote access uses VPN.
- Use least privilege, strong unique authentication, and supported security updates.
- Review SSH keys and access before disabling any existing login method.
- Restrict container listening addresses and published ports to approved networks.
- Generate WireGuard private keys on the endpoint that owns them; restrict file
  permissions and share only public keys. Document peer revocation when deployed.
- Never wipe, format, repartition, or reassign disks without explicit owner approval.
- Review automation changes before running them; exclude destructive automation.
- Keep independent backups and test restoration. Snapshots alone are insufficient.

## Repository hygiene

Never commit passwords, API tokens, SSH/WireGuard private keys, sensitive
certificates, live `.env` files, public IP addresses, or private personal data.
Use sanitized examples. Inspect staged diffs before each commit; `.gitignore`
does not protect secrets already tracked or embedded in documentation.

Redact hardware serials, account names, public endpoints, credentials, and unrelated
household device details before sharing screenshots or command output. If a secret
is committed, revoke/rotate it promptly; deleting a file does not remove history.
