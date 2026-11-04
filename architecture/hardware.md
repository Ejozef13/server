# Hardware and measured resource budget

| Hardware | Inventory |
| --- | --- |
| CPU | Intel Core i7-10700F, no integrated GPU |
| Motherboard | ASRock B460M |
| RAM | 16 GB installed; host reports approximately 15 GiB |
| SSD | Neo Forza 240 GB, approximately 223.6 GiB |
| HDD | Western Digital 1 TB, approximately 931.5 GiB |

| Guest | vCPUs | Fixed RAM | Virtual boot disk |
| --- | --- | --- | --- |
| 100 truenas | 2, CPU host | 8 GiB | 32 GiB |
| 101 docker | 2, CPU host | 2 GiB | 32 GiB |
| 102 wireguard | 1, CPU host | 1 GiB | 8 GiB |

All guests use q35, OVMF UEFI, VirtIO SCSI single, and a unique VirtIO NIC on the
existing vmbr0. Ballooning is disabled. Firmware pre-enrolled keys were intended
to remain disabled; no measured-boot or Secure Boot claim is made.

The SSD hosts Proxmox root, EFI, swap, and its local-lvm thin pool. Thin-pool free
space is actual allocated usage, not a reservation for every guest's full virtual
disk size. Monitor both the thin pool and root filesystem as images and logs grow.

During the two-VM check the host reported 3.8 GiB available RAM and zero swap use.
The third VM adds 1 GiB plus overhead; post-deployment load capacity has not been
benchmarked. The Docker services are limited to 1 GiB/1.5 CPUs (Jellyfin) and
384 MiB/0.5 CPUs (Navidrome), leaving limited guest headroom.

The data HDD is mapped as a whole block device using its stable by-id path, not
controller passthrough. TrueNAS sees a virtual SCSI device; physical SMART and
thermal visibility are limited (no disk temperature was shown in its dashboard).
The single-disk ZFS pool has checksums but no redundant device for repair or disk
failure survival. No additional drives are assumed available.
