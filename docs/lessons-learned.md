# Lessons I want to remember

- A visible UI is useful evidence, but a complete workflow needs stronger tests.
  I checked real mounts, tunnel source addresses, firewall counters, and reboots.
- Device names are scoped to a machine. A guest's sda is not automatically the
  host's sda. Stable disk IDs and checking size/model prevented a dangerous mix-up.
- DHCP client and DHCP server are different roles. My guests request addresses;
  the household router remains the only server.
- network-online.target is only useful when the appropriate wait implementation
  really waits for the interface I need. Enabling it alone did not fix hotplug DHCP.
- A directory existing does not prove the NAS is mounted there. The media service
  checks the actual CIFS filesystem before starting containers.
- Keys are identities. Each client owns its private key; the server needs only
  their public keys. Losing one client does not require replacing every identity.
- A WireGuard handshake proves cryptographic connectivity, not application routing.
  Testing with the VPN disabled originally took the direct Wi-Fi path.
- A failed port test is not by itself proof of firewall enforcement. Check whether
  the destination has a listener and inspect counters when designing negative tests.
- Root-only credential files keep secrets out of shell history and Git, but a
  client read-only mount does not reduce the underlying SMB account's permissions.
- One HDD is still one failure domain. ZFS, snapshots, and a green dashboard do
  not replace an independent backup or a restore test.
- Record migrations as carefully as installations. I cannot claim preservation
  of the old media contents solely from the new empty dataset tree.
