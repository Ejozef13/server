# Proxmox host and guest setup

Installed version observed after updates: pve-manager 9.2.25, kernel
`7.0.14-26-pve`. Host checks passed after reboot: `dpkg --audit`, `apt-get check`,
`systemctl --failed`, and active `local`/`local-lvm` storage.

## Package source correction

`apt-get update` initially failed with 401 responses from enterprise PVE and Ceph
sources. Backed up `/etc/apt/sources.list.d`, disabled the subscription-only entries
with `Enabled: no`, and added the `trixie` / `pve-no-subscription` source using the
installed Proxmox signing key. Debian sources were preserved. No signature checks
were disabled. The simulated upgrade proposed 193 upgrades, 2 new packages, and
zero removals; the actual upgrade and subsequent checks completed.

## Guest workflow

Used the existing Proxmox bridge, never added a household DHCP service. Created
virtual boot disks on local-lvm with no-cache defaults, discard and IO threads.
See [resource allocations](../architecture/hardware.md).

Verified the TrueNAS and Debian ISO SHA-256 values against their official HTTPS
sources. Reused the verified Debian 13.7.0 amd64 netinst ISO for both Debian VMs.
After installation, ejected ISO media and left scsi0 as the only boot target.

TrueNAS was installed with its physical data HDD disconnected. After checking no
host ZFS pool was imported and the HDD was not mounted, shut down TrueNAS and
attached the whole disk as scsi1. Example only:

```bash
qm set 100 --scsi1 /dev/disk/by-id/REPLACE_WITH_VERIFIED_WHOLE_DISK_ID,backup=0,cache=none
```

Do not run this without verifying ownership, backups, and the actual device.
The boot disk remains scsi0. `backup=0` excludes the physical disk from guest
backups; separate data protection is required. Never import that pool on the host
while TrueNAS owns it.

Virtual display problems were worked around using VMware-compatible display and
SSH. The physical GPU is not passed through. VM auto-start on a full host reboot
and full cold-start sequencing remain unverified.
