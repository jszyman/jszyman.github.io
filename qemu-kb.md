# QEMU KB

## QEMU setup within WSL
```shell
sudo apt update
sudo apt-get install qemu-system
apt list --installed "qemu*"
# shall show similar output:
# qemu-block-extra/resolute-updates,now 1:10.2.1+ds-1ubuntu3.4 amd64 [installed,automatic]
# qemu-efi-aarch64/resolute-updates,now 2025.11-3ubuntu7.4 all [installed,automatic]
# qemu-efi-riscv64/resolute-updates,now 2025.11-3ubuntu7.4 all [installed,automatic]
# [cut]
# qemu-system-x86/resolute-updates,now 1:10.2.1+ds-1ubuntu3.4 amd64 [installed,automatic]
# qemu-system/resolute-updates,now 1:10.2.1+ds-1ubuntu3.4 amd64 [installed]
# qemu-utils/resolute-updates,now 1:10.2.1+ds-1ubuntu3.4 amd64 [installed]

qemu-system-aarch64 --version
# shall show similar output:
# QEMU emulator version 10.2.1 (Debian 1:10.2.1+ds-1ubuntu3.4)
# Copyright (c) 2003-2025 Fabrice Bellard and the QEMU Project developers

```
