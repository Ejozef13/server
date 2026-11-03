# Architecture decisions

## Existing network, as reported

- Router and default gateway: `192.168.1.1/24`.
- Household subnet: `192.168.1.0/24`.
- Router DHCP pool: `192.168.1.2`–`192.168.1.254`; preserve it.
- Proxmox `pve`: `192.168.1.33`, with an existing DHCP reservation.
- TrueNAS: reservation `192.168.1.34`; guest NIC MAC must match before relying on it.
- DNS: router `192.168.1.1`; no router-wide DNS change.

The Docker and VPN addresses are unassigned. The DHCP pool covers nearly every
usable address, so a guessed static address is unsafe. Inspect router leases,
reservations, and local neighbor information before proposing addresses. A failed
ping does not prove an address is free. Router changes require owner review and
must never be automated.

## Storage access

NFS is the initial candidate for Linux Docker media access because it maps well
to Unix permissions and mount workflows. SMB is useful for Windows and mixed
desktop access. The final choice depends on clients and permissions tests.
Restrict any share to intended clients; never export to the entire Internet.

Plan read-only media access for Jellyfin and Navidrome where possible. Keep their
writable application databases and configuration on suitable persistent storage.
Before containers start, verify that the intended share is mounted: an empty local
mount directory must not silently substitute for unavailable NAS storage.

## Remote access

Use split tunneling to approved destinations. Routing, forwarding, firewall rules,
and any NAT are future reviewed changes. Check CGNAT by privately comparing the
router WAN address to the observed public address; do not commit either value.
Double NAT also requires investigation. Direct inbound WireGuard needs suitable
reachability and explicit port-forwarding approval. Evaluate an outbound overlay
or relay if inbound hosting is impractical. Do not deploy another VPN client as
part of this cloud setup or expose Proxmox/TrueNAS publicly.
