# Build journal: what I actually did

## Start with the machine, not the installer

I started with Proxmox already installed. I checked lsblk, pvesm status, memory,
and existing guests. That caught something important: my 1 TB drive already had
a ZFS pool from an earlier TrueNAS setup. An empty storage list did not mean an
empty disk. I checked pool discovery and confirmed backups before deciding how
to present it to a new guest.

## Fix the host foundation

The first update task had been interrupted. Running apt directly then exposed
401 errors from subscription-only repositories. I backed up the source settings,
disabled the enterprise PVE and unused Ceph sources, and enabled the signed
no-subscription source. I simulated the upgrade before applying it. After reboot,
I checked the new kernel, packages, failed services, and storage again.

## Bring TrueNAS up without touching the data disk

I verified the installer checksum, uploaded it, and built VM 100 with a separate
32 GiB boot disk. I left the HDD disconnected during installation so there was no
chance of selecting it as the OS destination. The console was initially garbled;
changing the virtual graphics adapter made the installer readable. Later, stale
console output looked like a failed boot, but the web login proved the NAS was up.

I logged in with truenas_admin, shut the guest down cleanly, disabled ballooning,
and attached the whole HDD by stable device ID. I matched the discovered pool
identity and imported nas through the web UI. It came online without reported
errors. I then organized photos, media, and projects and created an SMB-only user.
The final tree was visible, but the original dataset replacement was not recorded
well enough to claim a verified migration of its earlier contents.

## Get Debian and Docker working

VM 101 is minimal Debian with SSH, not a desktop. I verified DHCP, sudo, free disk
space, and failed services. The package name docker-compose-v2 was wrong for this
Debian release; apt-cache policy identified docker-compose as the v2 package.
The corrected installation passed hello-world.

## Make NAS access reproducible

I tested SMB interactively before saving credentials in a root-only file. My first
fstab edit had real line breaks inside an entry. Validation caught the errors and
one malformed input also triggered a findmnt crash. I restored the backup and
constructed one logical line instead of guessing at edits. A saved-login failure
was diagnosed from STATUS_LOGON_FAILURE and fixed without loosening NAS permissions.
Then desktop-created music/videos folders appeared through the read-only guest mount.

## Containers and the startup race

I deployed Jellyfin and Navidrome with named data volumes, a non-root UID, memory
and CPU limits, and bounded logs. NAS media is mounted read-only; writable databases
stay on the VM's SSD. I configured separate video libraries and logged into both apps.

The first automatic-start test failed. I did not count a running container before
reboot as proof of persistence. Logs showed network unreachable when the NAS mount
started. Enabling wait-online alone was insufficient; ens18 was allow-hotplug.
Changing it to auto while keeping DHCP fixed the ordering in the next reboot test.

## Build a VPN in small steps

I created VM 102 rather than mixing VPN routing with Docker. This Debian install
had no sudo; I used the local root account through su to install sudo and add my
user, then reconnected. I generated the server key on the server, the iPhone key
on the iPhone, and the Windows key on the laptop. Only public keys crossed devices.

I first tested only the tunnel address on home Wi-Fi, then added an explicit LAN
forwarding allowlist. A successful connection with the VPN off was not accepted as
VPN evidence: Windows showed a Wi-Fi source address. After activating the tunnel,
Windows reported source 10.77.77.3 and the nftables counters confirmed the path.

I persisted the firewall rules and bound WireGuard startup to the firewall. The
VM reboot checks passed. The project currently demonstrates local VPN connectivity;
external access is the next expansion, not an already-completed feature.
