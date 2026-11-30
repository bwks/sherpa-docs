# Net BSD

## Base Image

Base images can be downloaded from [BSD Cloud Images](https://bsd-cloud-image.org/). Sherpa is
tested with the NetBSD 10.1 UFS image, `netbsd-10.1-2025-02-15.qcow2`, which ships cloud-init,
`sudo` and Bash from pkgsrc.

## Import Image

```
sherpa server image import \
  --src /some/path/<image_name>.qcow2 \
  --model net_bsd \
  --version 10.1 \
  --default
```

## Default Node Parameters

| Property             | Value           |
| -------------------- | --------------- |
| Kind                 | Virtual Machine |
| Tested Version       | 10.1            |
| CPU                  | 1               |
| RAM                  | 1GB             |
| CDROM Driver         | SATA            |
| DISK                 | virtioa.qcow2   |
| DISK Driver          | virtio          |
| ZTP                  | `cloud-init`    |
| Management Interface | eth0            |
| Interface Driver     | virtio          |

## Example Manifest

```toml
name = "net-bsd"

[[nodes]]
name = "dev01"
model = "net_bsd"
```


## Node Access

=== "SSH"

    ```
    sherpa ssh <node-name>
    ```

=== "Console"

    ```
    sherpa console <node-name>
    ```

## Notes

- Approximate time for the system to be ready: `1 minute`
- Interfaces are named `vioif0`, `vioif1` and so on on the node. `vioif0` is the management
  interface, `eth0` in the manifest; `eth1` in the manifest is `vioif1`.
- IPv4 only. The node is allocated an IPv6 management address, but it is not configured on the
  node. cloud-init's NetBSD network renderer does not configure IPv6 addresses, so Sherpa sends
  NetBSD nodes IPv4 settings only. The management address is set in `/etc/rc.conf`
  (`ifconfig_vioif0` and `defaultroute`).
- cloud-init leaves `/etc/hosts` as the image ships it: cloud-init has no hosts template for
  NetBSD, so Sherpa does not have it manage the file. The node's name resolves through the lab
  DNS.
- [Your account](../../architecture/personal-accounts.md) has the `sh` shell, a home under
  `/home`, and is in `wheel`. Admin rights use passwordless `sudo`, which the image includes
  from pkgsrc; its rule is in `/usr/pkg/etc/sudoers.d`. NetBSD has no `doas`.
- NetBSD's password hashing takes no SHA-crypt hash, and the image's cloud-init cannot hash a
  password itself, so Sherpa gives cloud-init your
  [device password](../../architecture/device-password.md) as an Argon2id hash, NetBSD's own
  default. Login names are at most 16 characters.
- Commands run over `ssh <node> <command>`, without a login shell, get sshd's `PATH`, which has
  no `/sbin` or `/usr/sbin`: use full paths such as `/sbin/ifconfig`, or `sh -l -c '...'`.
  An interactive `sherpa ssh` login has the full `PATH`.
- Bash is `/usr/pkg/bin/bash`; there is no `/bin/bash`, so start
  [startup scripts](../../manifest.md#startup_scripts-liststring) with `#!/bin/sh`.
- cloud-init reports `degraded done`: before it finds its seed on the CD-ROM it tries to mount
  the boot disk's partitions and logs a warning for each. The node is provisioned normally.
