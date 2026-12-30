# Storage

Sherpa organises files across several directories under `/opt/sherpa/`.

## Directory Structure

```
/opt/sherpa/
├── config/
│   └── sherpa.toml          # Server configuration
├── images/                  # VM, unikernel, and microVM base images
├── containers/              # Container image archives
├── bins/                    # Unikernel binaries
├── firecracker/
│   ├── disks/               # Per-node microVM rootfs copies and seed ISOs
│   └── state/               # Persisted microVM specs (managed by sherpa-firecrackerd)
├── jailer/                  # Active Firecracker jailer chroots (managed by sherpa-firecrackerd)
├── labs/                    # Per-lab runtime files
│   └── <lab-id>/
│       ├── certs/           # Lab CA and node certificates
│       ├── ztp/             # Generated node configs
│       └── ...
├── libvirt/
│   └── images/              # Storage pool: VM disks and ZTP media
├── ssh/                     # SSH keys
└── .certs/                  # TLS certificates
    ├── server.crt
    └── server.key
```

## Images

Base images are stored in the `images_dir` directory (default: `/opt/sherpa/images/`). These are the source disk images imported via `sherpa server image import`.

Each model has a folder, and in it one folder per kind of image file:

| Path | Holds |
| ---- | ----- |
| `/opt/sherpa/images/<model>/virtual_machine/<version>/virtioa.qcow2` | a virtual machine image |
| `/opt/sherpa/images/<model>/unikernel/<version>/kernel.elf` or `disk.qcow2` | a [unikernel](unikernel.md#image-management) image |
| `/opt/sherpa/images/<model>/micro_vm/<version>/rootfs.ext4` | a [microVM](micro-vm.md#image-management) rootfs image |
| `/opt/sherpa/images/firecracker_kernel/micro_vm/<version>/vmlinux` | a [Firecracker kernel](../nodes/linux/firecracker-kernel.md) base image |
| `/opt/sherpa/images/<model>/sandbox/<version>/virtiob.qcow2` | the [Docker store](sandboxes.md#docker-stores) of a container version that runs in a sandbox |
| `/opt/sherpa/images/arista_eos/virtual_machine/aboot_iso/aboot.iso` | the [Aboot ISO](../nodes/arista/arista-eos.md#aboot-iso) vEOS boots from |
| `/opt/sherpa/images/blank_disk/` | the [blank disks](../install-update/install/automated.md#blank-disks) ZTP disks are copied from |

Container images are in Docker, so no model has a `container` folder. A virtual machine and a
unikernel of one model at the same version each have their own folder. Import and download put
an image in its kind's folder, as a file of mode `640` owned by `sherpa:kvm`, and delete removes its file, then its
version folder and its kind folder once each is empty, never another kind's files. To place an image by hand, install it into its kind's
version folder with that owner and mode, `sudo install -o sherpa -g kvm -m 640 <file> <path>`, and run [`sherpa server image scan`](../command-reference.md#sherpa-server-image-scan),
which reads each kind folder for that kind's file only. No image can have the version `sandbox`
or `aboot_iso`.

When a lab is created, Sherpa creates each VM's disk from the base image rather than modifying the original. This allows the same base image to be used across multiple labs simultaneously.

Supported disk formats: `qcow2`, `iso`, `raw`, `json`, `ign`, `img`.

Sherpa makes the Docker stores in a model's `sandbox` folder itself; they are not images, and
the image scan never records them.

### Boot Disk Overlays

By default, a virtual machine's boot disk is a QCOW2 overlay on top of the base image. The
overlay stores only the changes the VM makes, so creating a disk is fast and uses little space.
Set `boot_disk.clone_method = "copy"` in the [manifest](../manifest.md#boot_disk-object)
to create a full independent copy instead.

- Writes are kept when a lab is stopped and resumed. Redeploy replaces the disk using the
  requested method and the image version the node was created with.
- The base image must be a standalone, unencrypted QCOW2 file. If it is not, lab creation
  fails before any resources are created, and `copy` can be used instead.
- A base image cannot be deleted while any lab disk depends on it, including disks of stopped VMs.
  Destroy those labs first.
- Auxiliary disks and configuration media are always copied.

## Containers

Container image archives are stored in the `containers_dir` directory (default: `/opt/sherpa/containers/`). Container images can also be pulled directly from OCI registries via `sherpa server image pull`.

## Unikernels

Unikernel images are stored in the `images_dir` directory alongside VM images, organised by model and version. See [Unikernel](unikernel.md#image-management).

## Libvirt Storage Pool

Sherpa creates a libvirt storage pool named `sherpa-pool` that manages VM disk volumes. The pool is a directory-backed pool with autostart enabled.

The storage pool is used for:

- Cloning base images to lab-specific disks
- Resizing boot disks (via `boot_disk.size` in the manifest)
- Deleting disk volumes during lab destroy

You can inspect the pool with:

```bash
virsh pool-list --all --detailed
virsh pool-info sherpa-pool
```

## Lab Files

Each lab gets a dedicated directory at `/opt/sherpa/labs/<lab-id>/`. This directory contains:

- **ZTP configuration** the boot server serves while the lab exists: its DHCP and DNS config,
  and the TFTP and HTTP files of nodes that boot by them
- **Container configuration**: the files each container node mounts
- **TLS certificates**: the [lab CA](certificates.md) and the certificate of each container and
  VM node
- **Vault credentials**: the unseal key and root token of each
  [Vault](../nodes/hashicorp/hashicorp-vault.md) node Sherpa initialised
- **Keycloak users**: the users and passwords of each
  [Keycloak](../nodes/keycloak/keycloak-server.md) node's `sherpa` realm
- **Talos cluster secrets**: the secrets, talosconfig and kubeconfig of each Kubernetes cluster
  Sherpa built from Talos Linux nodes, in `clusters/<cluster>/`

The lab's manifest is not kept here: the server records it in its
[database](database.md#lab-definitions) as the lab's definition.

Nor are the lab info and SSH files. The lab's networks, its owner, each node's address and host
key, and the account each node's SSH config logs in with are in the database, and the server
builds `lab-info.toml`, the SSH config and `known_hosts` from it whenever `sherpa up`,
`sherpa download` or the web UI's lab download gives them to you.

Nor is a Talos cluster's plan: its members are in the lab's definition, and the addresses Sherpa
chose for it (its endpoint, shared address and load balancer addresses) in the database.

VM disks and the ISO images built from ZTP configuration are copied into the storage pool,
`/opt/sherpa/libvirt/images/`. A VM's boot files, such as its cloud-init `user-data` and the ISO
built from them, are removed from the lab directory once they are in the pool; if the copy
fails they are kept, in `vm-boot.d/<node>/`, until the lab is destroyed or the node redeployed, so the failure can be looked at.

When a lab is destroyed, its entire lab directory is cleaned up.

## Permissions

Lab files hold node configuration and the data from your manifest, so only Sherpa can read them:

| Directory | Owner | Mode | Readable by |
|---|---|---|---|
| `/opt/sherpa/labs/` | `sherpa:sherpa` | `2750` | The `sherpa` user and the `sherpa` group (administrators) |
| `/opt/sherpa/libvirt/images/` | `sherpa:kvm` | `2750` | The `sherpa` user, and QEMU, which runs in the `kvm` group |
| `/opt/sherpa/firecracker/disks/` | `sherpa:sherpa` | `750` | The `sherpa` user, the `sherpa` group, and `sherpa-firecrackerd` (root) |
| `/opt/sherpa/firecracker/state/` | `root:root` | `755` | Managed by `sherpa-firecrackerd` (root) |
| `/opt/sherpa/jailer/` | `root:root` | `755` | Managed by `sherpa-firecrackerd` (root); each per-VM jail root is mode `700` |

Volumes in the storage pool are created with mode `0600`. While a VM runs, libvirt hands its
disks, ISO and Flatcar's Ignition file to the QEMU user.

Every file in `/opt/sherpa/images` is owned by `sherpa:kvm` with mode `640`, and the blank disk
templates `400`. A lab disk is an overlay on its base image, and a sandbox's Docker disk an
overlay on its Docker store: QEMU, which runs as `libvirt-qemu`, a member of `kvm`, reads the
base image and the store through the group, and libvirt never changes their owner, so `sherpad`
can replace, move and delete them while labs use them. The install and update scripts add
`libvirt-qemu` and `sherpa` to `kvm` when either is not in it. If an image file has another
owner or mode, for example one copied in by hand,
[`sudo sherpad doctor --images`](../command-reference.md#sherpad-doctor) sets them.

`sherpad` applies these directory modes each time it starts, and the install and update
scripts set them too. If `sherpad` cannot apply them, for example because another user owns a
directory, it logs a warning and starts anyway. Fix the owner with:

```bash
sudo install -d -o sherpa -g sherpa -m 2750 /opt/sherpa/labs
sudo install -d -o sherpa -g kvm -m 2750 /opt/sherpa/libvirt/images
```

## Client Storage

The Sherpa client stores its configuration and credentials at `~/.sherpa/`:

```
~/.sherpa/
├── config/
│   └── sherpa.toml          # Client configuration
├── ssh/                     # SSH keys
├── images/                  # Local image cache
├── containers/              # Local container cache
└── bins/                    # Local binary cache
```
