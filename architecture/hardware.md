# Hardware and resource planning

The inventory in the README is owner supplied, not independently measured.
Disk model, serial, filesystem, contents, and Proxmox usage must be inspected
before choosing a passthrough device. Do not identify a disk only by `/dev/sdX`:
those names can change across boots.

## Provisional memory budget

| Component | Initial budget | Conditions |
| --- | --- | --- |
| Proxmox and overhead | 4 GiB reserved | Measure actual use; reduce guests if needed |
| TrueNAS | 8 GiB | Verify current release requirements before creation |
| Debian Docker VM | 2 GiB | Direct-play media first; limited concurrent services |
| WireGuard VM | 512 MiB | Minimal Debian guest; validate selected release requirements |
| Unassigned margin | 1.5 GiB | Not a guarantee against workload spikes |

This is a planning ceiling, not approval to launch all guests. Start only with
TrueNAS after disk review. Guest and hypervisor overhead must fit physical memory;
do not rely on ballooning to reclaim TrueNAS memory. CPU proposals are 2 vCPUs for
TrueNAS, 2 for Docker, and 1 for WireGuard, subject to host inspection.

Do not allocate virtual disks until free SSD space and existing Proxmox storage
are known. The 1 TB HDD is a candidate, not an available blank disk.

## Storage tradeoffs

TrueNAS in a VM adds dependencies on the hypervisor and its device presentation.
Whole-controller passthrough can give direct disk visibility but requires suitable
IOMMU grouping and must never take the host boot controller away from Proxmox.
Whole-disk mapping has different monitoring and failure-handling limitations;
evaluate it only after inventory. Avoid building a plan around nested ZFS pools
on virtual disks without understanding their failure and caching behavior.

A single HDD ZFS pool can provide checksums and snapshots but cannot repair all
corruption without a redundant copy, and it does not survive disk loss. A mirror
requires another drive, which is not currently available. Deduplication is out of
scope on this memory budget. An independent backup destination is still missing;
do not treat the HDD as the only copy of irreplaceable data.
