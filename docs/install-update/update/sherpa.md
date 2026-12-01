# Sherpa

The update script replaces the Sherpa binaries with a release from GitHub and restarts `sherpad`,
taking a backup of the database and its key first.
It does not reinstall system packages or change users, and creates the
[blank disks](../install/automated.md#blank-disks) that are missing. It updates the `sherpa` CLI on the server
only: update it on every other client too, to the same version, as described in
[Client](client.md).

!!! danger

    Piping to sudo can be dangerous. You are strongly encouraged to review the below script
    before executing the below command.

Update to the latest release:

```
curl -fsSL https://raw.githubusercontent.com/bwks/sherpa/refs/heads/main/scripts/sherpa_update.sh | sudo bash
```

Update to a specific release, or reinstall the current one:

```
curl -fsSLO https://raw.githubusercontent.com/bwks/sherpa/refs/heads/main/scripts/sherpa_update.sh
sudo bash sherpa_update.sh --version v0.5.0
sudo bash sherpa_update.sh --force
```

`--version` needs a version: without one, the script says so, shows its usage and exits 1.

## Labs and the update

A lab's disks are built on the node images. The update refuses a server with a lab, whether the
lab is running or down, when the installed `sherpad` is older than v0.9.6 and the release it
updates to is v0.9.6 or later, as that release moves the images into
[kind folders](#images-move-into-kind-folders). It also refuses one when it cannot read the
installed `sherpad`'s version. It checks before it downloads anything or stops `sherpad`, changes
nothing, and names each lab by its ID:

```
[ERROR] v0.9.6 moves the images the labs' disks are built on, and the server has labs, running or down.
[ERROR] Nothing was changed.
  Lab 04fa6244
Destroy each lab with `sherpa destroy` in its lab folder, or as an admin with
`sherpa server clean <lab ID>`, then run this script again.
```

A lab is a folder in `/opt/sherpa/labs`, which `sherpad` makes when it builds the lab and removes
when it destroys it. Destroy each lab, then run the update again. Any other update keeps the labs.

An update with labs from a release older than v0.9.8 to v0.9.8 or later, which gives the images to
`sherpa:kvm`, goes ahead with a warning that names each lab. libvirt gives a lab's base images back
to `sherpa:sherpa` when the lab stops, so once those labs are destroyed run:

```
sudo sherpad doctor --images
```

## Images move into kind folders

At its first start, `sherpad` moves each image folder at `/opt/sherpa/images/<model>/<version>/`
into the folder of its kind, `/opt/sherpa/images/<model>/virtual_machine/<version>/` or
`/opt/sherpa/images/<model>/unikernel/<version>/`, as the image's record says, and the Aboot ISO
folder to `/opt/sherpa/images/arista_eos/virtual_machine/aboot_iso/`. It moves by rename, so every
file keeps its user, then sets each folder it moved to `775` and each file in it to `640` with
group `kvm`, the modes and group `sherpad doctor --images` sets, skipping symlinks. It never replaces or deletes a file. `blank_disk` and the
`sandbox` folders stay where they are. It leaves where it is, and names in its log, a version
folder with no image record, a file or link in a model's folder, a folder whose new place is
already taken, and anything in the images folder that is not a model's folder. Move a version
folder with no record into its kind's folder yourself and run `sherpa server image scan`. At the
next start there is nothing left to move.

An image file another account owns, such as `libvirt-qemu`, cannot be changed by `sherpad`,
which logs a warning for it during the move. Run `sherpad doctor --images` once after
the update to give every image file back to `sherpa:kvm` with mode `640`, and set every image
folder to `775`:

```
sudo sherpad doctor --images
```

## What the update does

1. It downloads the release while `sherpad` is still running. If a download fails, it stops and
   changes nothing, and `sherpad` keeps running.
2. It pulls the lab router image, `ghcr.io/bwks/sherpa-router`, by the digest the release pins,
   and tags it `ghcr.io/bwks/sherpa-router:latest`, the name `sherpad` runs it by. Labs started
   from then on use it; running labs keep the router they have. If the pull fails, it stops and
   changes nothing. The closing summary names the image by its digest.
3. It stops `sherpad` and copies the database, `/opt/sherpa/db/sherpa.sqlite` with its `-wal` and
   `-shm` files, and the [database key](../../architecture/database.md#database-key),
   `/opt/sherpa/.secret/db.key`, to a new folder, `/var/backups/sherpa/update-<UTC time>/`. Only
   root can read it. The script prints the folder's path, and at the end prints it again.
4. It installs the new binaries and starts `sherpad`. The new release counts as started once it
   has run for ten seconds without systemd restarting it.

If anything fails after `sherpad` stops, the script starts `sherpad` again. If the new release
does not start, for example because it cannot migrate the database, the script first puts back
the binaries that were installed, then restores the database and the key from the backup, and
starts the release you had. Anything the new release wrote in the seconds it ran is lost. The
script exits with an error and names the backup.

The script never removes its backups. The [uninstall script](../uninstall.md) keeps
`/var/backups/sherpa`, except with `--remove-all`, which removes it. Remove old backups yourself.
To restore one by hand, stop `sherpad` and copy the files back as `sherpa`, mode `600`. Delete
the database's `-wal` and `-shm` files first if the backup has none.

```
sudo systemctl stop sherpad
sudo rm -f /opt/sherpa/db/sherpa.sqlite-wal /opt/sherpa/db/sherpa.sqlite-shm
sudo install -o sherpa -g sherpa -m 600 /var/backups/sherpa/update-<time>/sherpa.sqlite* /opt/sherpa/db/
sudo install -o sherpa -g sherpa -m 600 /var/backups/sherpa/update-<time>/db.key /opt/sherpa/.secret/
sudo systemctl start sherpad
```

`sherpad` encrypts passwords in the database with the key and does not start on a database
without it, so a backup is only usable with the key from the same folder. For backups you keep
yourself, use [`sherpa server backup`](../../architecture/database.md#backups) and keep a copy of
the key apart from it. The update script creates `/opt/sherpa/.secret` (mode `700`, owned by
`sherpa`) if it is missing.

On every run, even when there is nothing to install, the update script adds `libvirt-qemu`, the
account QEMU runs as, and `sherpa` to the `kvm` group when either is not in it: QEMU reads the
node images through that group. It also pulls the router image
the release pins, and creates each
[blank disk](../install/automated.md#blank-disks) that is missing from
`/opt/sherpa/images/blank_disk/`, before it stops `sherpad`. It never changes a disk that is
there. Nodes that boot from one, such as Cumulus Linux, Juniper vEvolved, Cisco IOSv, IOSvL2 and
ISE, MikroTik CHR and Flatcar Linux, fail to start without it. If `qemu-img`, `mkfs.fat`,
`mkfs.vfat` or `mkfs.ext4` is missing, the script stops before changing anything and names the
packages to install, `qemu-utils`, `dosfstools` and `e2fsprogs`; if a disk cannot be made, it
stops before changing the binaries.

The update script installs no package for the
[`flatcar_sandbox`](../../nodes/linux/flatcar-sandbox.md) image, and downloads no image. The
install script installs `bzip2`, which unpacks it; on a server installed without it, install
`bzip2` before you unpack the image.

On every run, even when there is nothing to install, the update script makes `/opt/sherpa`,
`/opt/sherpa/bin` and `/opt/sherpa/libvirt` root's and `755`, creates the folders `sherpad`
writes that are missing, and stops if any of these paths has a symlink in it. It runs an
installed binary to read its version only when the binary is root's and no other account can
write it. A binary owned by `sherpa`, as older releases installed them, is never run and is
replaced, even at the version asked for. It sets `/opt/sherpa/config`,
`/opt/sherpa/env` and `/opt/sherpa/logs` to `750`, `sherpa.toml`, `sherpa.env` and
`sherpa.env.example` to `600`, and `sherpad.log` and its rotated copies to `640`, and makes
`sherpa` their owner. It changes no file's contents and leaves a symlink alone. Members of the
`sherpa` group cannot read `sherpa.toml` or `sherpa.env`: edit them with `sudoedit` or
`sudo -u sherpa`. See [file permissions](../install/automated.md#file-permissions).
