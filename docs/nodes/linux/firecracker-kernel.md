# Firecracker Kernel

`firecracker_kernel` is the base Linux kernel (`vmlinux`) used by
[microVM](../../architecture/micro-vm.md) nodes (`ubuntu_linux` and `generic` with
`kind = "micro_vm"`). It is not a runnable node: a manifest node with
`model = "firecracker_kernel"` is refused.

Without a `firecracker_kernel` image, `sherpa up` and `sherpa redeploy` refuse a lab containing
microVM nodes before creating any resources.

## Building a Kernel

Firecracker boots an uncompressed x86_64 ELF `vmlinux` directly without an initramfs. The kernel
must build in `CONFIG_PCI`, `CONFIG_VIRTIO_PCI`, `CONFIG_VIRTIO_BLK`, `CONFIG_VIRTIO_NET`,
`CONFIG_EXT4_FS`, `CONFIG_ISO9660_FS` (for `cloud-init` `NoCloud` seed ISOs),
`CONFIG_SERIAL_8250_CONSOLE`, `CONFIG_SERIO_I8042`, and `CONFIG_KEYBOARD_ATKBD` (for graceful
shutdown via `SendCtrlAltDel`).

Use [bwks/firecracker-image](https://github.com/bwks/firecracker-image) to build a compatible
Linux 6.18 `vmlinux`:

```bash
git clone https://github.com/bwks/firecracker-image
cd firecracker-image
make kernel
```

This produces `out/vmlinux` and writes its version to `out/kernel.version`.

## Import Image

Copy `vmlinux` to a path readable by the `sherpa` user (such as `/tmp/vmlinux`) and import it:

```bash
sherpa server image import \
  --src /tmp/vmlinux \
  --model firecracker_kernel \
  --kind micro_vm \
  --version 6.18.71 \
  --default
```

Sherpa stores the kernel at
`/opt/sherpa/images/firecracker_kernel/micro_vm/<version>/vmlinux`.

## Kernel Selection

When starting or redeploying a microVM node, Sherpa picks the `firecracker_kernel` version in
this order:

1. `nodes.micro_vm.kernel` in `manifest.toml`
2. `micro_vm.kernel` on the guest node's image (configured in **Admin > Images**)
3. The default `firecracker_kernel` (`micro_vm`) version

## Default Parameters

| Property       | Value                                |
| -------------- | ------------------------------------ |
| Tested Version | 6.18.71                              |
| Kind           | MicroVM                              |
| File           | `vmlinux` (uncompressed x86_64 ELF)  |
