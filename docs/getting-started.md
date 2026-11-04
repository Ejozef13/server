# Working with this repository

This task uses an existing isolated checkout. Do not create Git worktrees unless
explicitly requested. The repository currently lives on GitHub as Ejozef13/server;
Self-Hosted Homelab is the project title, not a completed repository rename.

Start with the README and validation record. The guides describe commands executed
on distinct machines: Proxmox host, TrueNAS guest, Docker guest, VPN guest, and client
devices. Confirm the hostname/prompt before running administrative commands.

No software here automatically provisions VMs or changes a router. Configuration
examples must be reviewed and adapted to the actual environment. Do not place
real credentials, VPN exports, or private keys inside this checkout.

To review documentation locally:

```bash
git status --short
git diff --check
```

To use Compose examples, follow docker/README.md on the Debian Docker VM, preserving
existing data volumes and project naming. Do not run it blindly on your desktop.
