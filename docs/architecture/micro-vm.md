# MicroVM

MicroVMs run lightweight Linux guests on the [KVM](https://linux-kvm.org/page/Main_Page)
hypervisor using [Firecracker](https://firecracker-microvm.github.io/) and its `jailer` sandbox.
They provide hardware-virtualised kernel isolation with fast cold boots and low memory overhead,
making them well suited for running untrusted or agent workloads alongside network labs.

Sherpa supports `micro_vm` on two runnable models, plus the host kernel base image:

| Model | Kind | Description |
| ----- | ---- | ----------- |
| [`ubuntu_linux`](../nodes/linux/ubuntu-linux.md#microvm) | `micro_vm` | Minimal Ubuntu Linux rootfs with `cloud-init` |
| [`generic`](../nodes/generic/generic.md#microvm) | `micro_vm` | Any Linux `ext4` rootfs image |
| [`firecracker_kernel`](../nodes/linux/firecracker-kernel.md) | `micro_vm` | Uncompressed Linux `vmlinux` kernel (base image only; refused as a lab node) |

## Host Daemon (`sherpa-firecrackerd`)

`sherpad` runs as the unprivileged `sherpa` service account and cannot create host TAP devices or
enter `jailer` chroots. A companion root daemon, `sherpa-firecrackerd`, owns Firecracker microVM
processes and their PTY serial consoles:

- Listens on `/run/sherpa-firecrackerd/firecrackerd.sock` (owned `root:sherpa`, mode `0660`).
- Launches each microVM via Firecracker's `jailer` with a dedicated unprivileged UID/GID
  (`200000`–`259999`), `--new-pid-ns`, `--cgroup-version 2`, and `--enable-pci`.
- Stages the kernel (`vmlinux`), optional cloud-init `NoCloud` seed ISO (`cidata.iso`), and
  per-node `rootfs.ext4` into `/opt/sherpa/jailer/firecracker/<node-id>/root/`.
- Persists each node's spec under `/opt/sherpa/firecracker/state/` so running microVMs and
  their console relays survive `sherpad` restarts.

`sherpa-firecrackerd` requires the `firecracker` and `jailer` binaries at `/usr/local/bin/firecracker`
and `/usr/local/bin/jailer`. See [Automated Install](../install-update/install/automated.md#firecracker-microvms).

## How it Works

When a lab is created, Sherpa performs the following for each `micro_vm` node:

1. **Resolve kernel**: picks the `firecracker_kernel` version from `nodes.micro_vm.kernel`, the
   guest image's `micro_vm.kernel`, or the default `firecracker_kernel` image.
2. **Generate ZTP**: builds a `NoCloud` seed ISO (`cloud-init` or `nocloud`, when enabled) with
   network configuration, your personal login account, SSH keys, device password, and lab CA.
3. **Provision rootfs**: creates a per-node sparse copy (`--reflink=auto`) of the base
   `rootfs.ext4` under `/opt/sherpa/firecracker/disks/` and grows the filesystem with `e2fsck`
   and `resize2fs` if `boot_disk.size` is set larger than the base image.
4. **Launch jailed microVM**: `sherpa-firecrackerd` creates the node's host TAP interfaces, spawns
   `jailer` + `firecracker --enable-pci`, configures the machine, boot source, drives, and
   network interfaces over Firecracker's local API socket, and sends `InstanceStart`.
5. **Attach links and wait for readiness**: attaches eBPF redirect programs to P2P TAPs and
   waits for SSH (or `ready_check.port`).

## Resource Allocation

Default parameters for `micro_vm` nodes:

| Property | Default |
| -------- | ------- |
| CPU | 1 vCPU |
| RAM | 512 MiB |
| Data Interfaces | 1 |
| Management Interface | `eth0` |
| Interface MTU | 9216 |
| ZTP | `cloud-init` |

All running microVMs count toward server memory admission under
[`[host_memory]`](../configuration/sherpa.md#host_memory). CPU pinning and NUMA placement are
not supported for microVMs.

## Image Management

MicroVM images live under `images_dir` (default: `/opt/sherpa/images/`) in each model's
`micro_vm` folder:

| Path | Holds |
| ---- | ----- |
| `/opt/sherpa/images/firecracker_kernel/micro_vm/<version>/vmlinux` | Uncompressed x86_64 Linux ELF kernel |
| `/opt/sherpa/images/<model>/micro_vm/<version>/rootfs.ext4` | Raw `ext4` guest root filesystem |

To build compatible kernel and Ubuntu 26.04 rootfs images, see
[bwks/firecracker-image](https://github.com/bwks/firecracker-image).

## Networking

MicroVMs attach to the same [management network](networking/modes/management.md),
[point-to-point eBPF links](networking/modes/point-to-point.md), and
[private bridges](networking/modes/private-bridge.md) as virtual machines and containers.
Default boot arguments include `net.ifnames=0`, so virtio-net PCI interfaces appear inside the
guest as `eth0`, `eth1`, and so on.

!!! note "P2P link carrier limitation"

    Firecracker's virtio-net device does not support live host-driven link carrier toggling.
    Stopping or pausing a peer on a P2P link drops forwarded traffic, but the microVM's
    interface does not transition to `NO-CARRIER`.

## Console Access

`sherpa-firecrackerd` allocates a PTY for each microVM's serial console (`console=ttyS0`) and relays it
to `/opt/sherpa/run/console/<lab-id>/<node-index>.serial`. Connect with `sherpa console <node>`.
See [Serial Console](console.md).

!!! info

    MicroVMs have no VNC graphics adapter. Use `sherpa ssh` or `sherpa console`.

## Manifest Configuration

MicroVM nodes accept `[nodes.micro_vm]` to override the kernel version or kernel command line:

```toml
[[nodes]]
name = "agent1"
model = "ubuntu_linux"
kind = "micro_vm"
version = "26.04"
memory = 1024

[nodes.cpu]
count = 2

[nodes.micro_vm]
kernel = "6.18.71"
boot_args = "console=ttyS0 reboot=k panic=1 net.ifnames=0 quiet"
```

See [Manifest — `micro_vm`](../manifest.md#micro_vm-object) for all supported fields.

## Lifecycle

| Operation | Description |
| --------- | ----------- |
| Create (`up`) | Provisions `rootfs.ext4`, stages files in `jailer`, starts Firecracker, attaches P2P links |
| Stop (`down`) | Sends `SendCtrlAltDel` for graceful shutdown (15s timeout), then `SIGKILL` if still running; removes TAPs and jailer chroot while keeping `rootfs.ext4` |
| Resume (`resume`) | Re-launches Firecracker from the persisted spec and existing `rootfs.ext4`, re-attaches P2P links |
| Redeploy (`redeploy`) | Destroys the running microVM and its disk, regenerates ZTP, provisions a fresh `rootfs.ext4`, starts and re-attaches links |
| Destroy (`destroy`) | Stops the microVM, removes TAPs, jailer chroot, `rootfs.ext4`, seed ISO, and persisted spec |
