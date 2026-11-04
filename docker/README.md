# Debian Docker media server

VM 101 runs minimal Debian 13 (SSH server and standard utilities, no desktop).
Root password was left blank in this install path so the first user had sudo.
Verified DHCP routing, no failed units, approximately 27 GB free root space, and
Docker's hello-world image download/execution.

```bash
sudo apt update
sudo apt install docker.io docker-compose cifs-utils
sudo systemctl enable --now docker
sudo docker version
sudo docker compose version
sudo docker run --rm hello-world
```

Debian's package is `docker-compose` (v2.26.1 during setup), not
`docker-compose-v2`. Docker was v26.1.5. Commands run inside this guest, not Proxmox.

## Read-only NAS mount

Created `/mnt/nas-media`. An interactive SMB 3.1.1 mount verified access before
saving credentials. Credentials live only in `/etc/samba/credentials/media`, owned
root:root mode 600, under a directory mode 700. Format: username and password on
separate lines. Do not commit that file or pass passwords in shell arguments.

Add one logical line to `/etc/fstab`, preserving existing filesystem entries:

```fstab
//192.168.1.34/media /mnt/nas-media cifs credentials=/etc/samba/credentials/media,ro,vers=3.1.1,nosuid,nodev,noexec,_netdev,nofail,x-systemd.automount,x-systemd.mount-timeout=30s 0 0
```

Back up fstab first, validate using `sudo findmnt --verify --verbose`, and reload
systemd after editing. Wrapped terminal display is fine; actual newlines inside
an entry are not. Trigger the mount by listing the directory and verify the actual
filesystem type is CIFS with `ro` before launching services.

Mount `ro` protects this client path. The saved SMB account itself can write from
other clients; a separate server-enforced read-only service account is future work.

## Compose workflow

The supplied [compose.yaml](compose.yaml) reconstructs the configuration used in
`/home/enrique/homelab`. It is not connected to the live VM by this repository.
Both services run as UID/GID 1000, verified with `id`. Keep the project directory
name `homelab`: changing it can change the named volumes selected by Compose.

```bash
cd /home/enrique/homelab
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose create
sudo docker compose run --rm --no-deps --user 0:0 --entrypoint /bin/sh jellyfin -c 'chown 1000:1000 /config /cache'
sudo docker compose run --rm --no-deps --user 0:0 --entrypoint /bin/sh navidrome -c 'chown 1000:1000 /data'
```

These ownership commands target the volume roots, not NAS files. Named volumes
hold Jellyfin config/cache and Navidrome's database. `latest` was used during the
build; these tags are mutable and do not guarantee the same future release.
Record tested image digests before establishing a repeatable update process.

## Boot dependency

Install [homelab-media.service](homelab-media.service) in `/etc/systemd/system/`.
This service requires the real NAS mount and checks its CIFS type before starting
Compose. No Docker restart policy bypasses that boot dependency.

The first reboot tests failed with network unreachable: ens18 was configured as
allow-hotplug, and wait-online returned before its DHCP route existed. Changed
only that guest stanza to `auto ens18`, keeping `iface ens18 inet dhcp`, and enabled
`ifupdown-wait-online.service`. A subsequent guest reboot passed.

```bash
sudo systemctl enable ifupdown-wait-online.service
sudo systemctl daemon-reload
sudo systemctl enable --now homelab-media.service
systemctl status homelab-media.service --no-pager
sudo docker compose ps
```

`active (exited)` is expected for the oneshot launcher. It does not supervise
individual container exits. BindsTo reacts to mount-unit deactivation, not every
NAS network outage. Automatic retry after a failed dependency is not implemented;
after restoring the NAS, inspect logs and restart the mount/media unit explicitly.

## Application setup

Jellyfin: `http://192.168.1.85:8096`, separate administrator account. Libraries map
Movies → `/media/videos/movies`, Shows → `/media/videos/shows`, Concerts →
`/media/videos/concerts`, personal videos → `/media/videos/myvideos`.
Keep media-folder metadata writes disabled. SMB real-time notifications are not
reliable; use library scans. Scheduled scan settings are not yet verified.

Navidrome: `http://192.168.1.85:4533`, first account becomes administrator.
Observed version 0.64.2. Music is `/music`; its writable data is `/data`.
Account creation and both web interfaces were verified. Libraries were empty;
playback, media scanning, and load behavior remain to be tested. No hardware
transcoding is configured. Review remote-access and automatic-port-mapping options
before any external deployment; no application router port forwards were added.

Back up Compose and stopped/consistent application data volumes. Never use
`docker compose down -v` as routine maintenance: it deletes named volumes.
