# Ubuntu Linux

`ubuntu_linux` runs as a virtual machine (the default) or as a Firecracker
[microVM](../../architecture/micro-vm.md).

| Kind              | Manifest                                         |
| ----------------- | ------------------------------------------------ |
| `virtual_machine` | `model = "ubuntu_linux"` (default)               |
| `micro_vm`        | `model = "ubuntu_linux"`, `kind = "micro_vm"`    |

## Virtual Machine

### Base Image

Base images can be downloaded from [Ubuntu Cloud Images](https://cloud-images.ubuntu.com/).

### Import Image

```bash
sherpa server image import \
  --src /some/path/<image_name>.qcow2 \
  --model ubuntu_linux \
  --version 24.04 \
  --default
```

### Default Node Parameters

| Property             | Value           |
| -------------------- | --------------- |
| Tested Version       | 24.04           |
| Kind                 | Virtual Machine |
| CPU                  | 1               |
| RAM                  | 1GB             |
| CDROM Driver         | SATA            |
| DISK                 | virtioa.qcow2   |
| DISK Driver          | virtio          |
| ZTP                  | `cloud-init`    |
| Management Interface | eth0            |
| Interface Driver     | virtio          |

### Example Manifest

```toml
name = "ubuntu-linux"

[[nodes]]
name = "dev01"
model = "ubuntu_linux"
```

### Node Access

=== "SSH"

    ```bash
    sherpa ssh <node-name>
    ```

=== "Console"

    ```bash
    sherpa console <node-name>
    ```

### Notes

- Approximate time for the system to be ready: `1 minute`

## MicroVM

Runs a minimal Ubuntu 26.04 LTS (`resolute`) `ext4` rootfs under Firecracker and `jailer`.
Requires a [`firecracker_kernel`](firecracker-kernel.md) image and `sherpa-firecrackerd` on the host.

### Base Image

Build a compatible Ubuntu 26.04 `rootfs.ext4` (and Linux 6.18 `vmlinux`) using
[bwks/firecracker-image](https://github.com/bwks/firecracker-image):

```bash
git clone https://github.com/bwks/firecracker-image
cd firecracker-image
make all
```

### Import Image

```bash
sherpa server image import \
  --src /tmp/rootfs.ext4 \
  --model ubuntu_linux \
  --kind micro_vm \
  --version 26.04 \
  --default
```

### Default Node Parameters

| Property             | Value        |
| -------------------- | ------------ |
| Tested Version       | 26.04        |
| Kind                 | MicroVM      |
| CPU                  | 1            |
| RAM                  | 512 MiB      |
| DISK                 | rootfs.ext4  |
| ZTP                  | `cloud-init` |
| Management Interface | eth0         |
| Data Interfaces      | eth1         |
| Interface MTU        | 9216         |

### Example Manifest

```toml
name = "ubuntu-microvm"

[[nodes]]
name = "agent1"
model = "ubuntu_linux"
kind = "micro_vm"
version = "26.04"
memory = 512
```

### Node Access

=== "SSH"

    ```bash
    sherpa ssh <node-name>
    ```

=== "Console"

    ```bash
    sherpa console <node-name>
    ```

### Notes

- Approximate time for the system to be ready: `15 seconds`
- P2P links between microVMs use eBPF redirect, but Firecracker virtio-net does not propagate
  host link-down carrier events to the guest
