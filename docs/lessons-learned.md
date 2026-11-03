# Lessons and decision log

## Initial foundation

- A prior deployment coincided with household connectivity problems. DHCP or DNS
  misconfiguration is suspected, not confirmed. The router remains the only LAN
  DHCP server and gateway; DNS changes require explicit review.
- Only 16 GB of RAM and one additional HDD are reported. Resource estimates are
  provisional, and a single data disk provides no disk-failure redundancy.
- Proxmox installation is owner reported. Guest deployment, service availability,
  VPN connectivity, and backup recovery have not been tested.
- Documentation distinguishes proposed connections from observed infrastructure.
  Record commands, sanitized results, and recovery evidence as milestones complete.
