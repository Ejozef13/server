# TrueNAS: existing storage to usable shares

Installed Community Edition 25.10.7 on a dedicated 32 GiB virtual boot disk. Created
`truenas_admin` for administration; root password login was disabled in that
installer path. The administrative account is separate from SMB file access.

## Preserve before importing

Read-only host inventory identified an existing ZFS signature on the 1 TB HDD.
`zpool status` showed no imported host pools; `zpool import` (without a pool name)
discovered `nas`, previously used by another TrueNAS installation. The owner
confirmed an independent backup existed. No force import on Proxmox was used.

After whole-disk attachment, used TrueNAS Storage → Import Pool and matched its
name and identifier to discovery output. Import completed online with no reported
errors. At that checkpoint the pool reported 6.81 GiB used, 892.44 GiB available,
and a single data disk. The last scrub shown was historical, not a new integrity test.

## Dataset reorganization

The imported layout was `nas/media/photos`. Later screenshots show a new layout:
`nas/photos`, `nas/media`, and `nas/projects`, using SMB presets. Media usage changed
from 4.86 GiB to 96 KiB, consistent with replacement/recreation. The intervening
migration/deletion was not captured or independently verified; no claim of verified
preservation or restoration of those original files is made.

Within media, desktop SMB operations created music and videos, then movies, shows,
concerts, and myvideos under videos. These ordinary folders do not need their own
ZFS datasets for the current workflow.

## Accounts and shares

Created `enrique` with SMB access, no TrueNAS administrative role, no shell/SSH
access, and a default `/var/empty` home. Preserved built-in system accounts.
Configured authenticated shares for the three top-level sections. Media was
verified with a `192.168.1.0/24` host allow restriction; equivalent restrictions on
the other shares and their final ACLs have not been independently audited.

Initial imported media permissions were root:root 777, and photos was 755.
After reorganization, SMB presets showed NFSv4 permissions. Do not recursively
reapply permissions based on the initial inventory: inspect the current ACLs.
Desktop folder creation and the Debian read-only mount worked, but this is not a
complete permission audit.

Open shares with Dolphin at `smb://enrique@192.168.1.34` or Windows Explorer at
`\\192.168.1.34`. Authenticate as the SMB user, not the NAS administrator.

## Remaining reliability work

Export a protected TrueNAS configuration backup; review current share ACLs;
configure snapshots and independent backup jobs; run a fresh scrub and a restore
test. Physical-disk backups are not covered by the Proxmox boot-disk backup.
