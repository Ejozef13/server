# Getting started

## Phase 0 checkpoint

This repository currently contains documentation only. No application install,
VM creation, service startup, or router configuration is needed. Review the README,
resource budget, and security guidelines, then inspect the initial commit:

```bash
git show --stat HEAD
git status --short
```

The first command describes the committed files; the second should be empty for
a clean checkout. The cloud checkout is currently named `server`; renaming the
GitHub repository to `self-hosted-homelab` is a separate owner decision.

## Next checkpoint: read-only Proxmox inventory

After confirming Phase 0, open the existing Proxmox web shell on `pve` and run:

```bash
pveversion -v
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL
pvesm status
findmnt
qm list
pct list
```

These commands report installed versions, memory, block devices, configured storage,
mounts, and existing guests. They do not change networking or storage. Expected
output should account for the boot SSD and additional HDD and reveal whether any
guest or Proxmox storage already uses them. Missing or unexpected devices require
investigation, not formatting.

Review and redact output before sharing it. Do not paste credentials or unrelated
private device details. Wait for review of the inventory before disk passthrough,
VM creation, or storage changes. Later, inspect reservation metadata privately to
match the TrueNAS virtual NIC MAC; do not create a NIC or change router settings yet.
