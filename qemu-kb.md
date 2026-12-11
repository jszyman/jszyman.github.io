# QEMU KB

## QEMU setup within WSL

```shell
sudo apt update
sudo apt-get install qemu-system
apt list --installed "qemu*"
# should show similar output:
# qemu-block-extra/resolute-updates,now 1:10.2.1+ds-1ubuntu3.4 amd64 [installed,automatic]
# qemu-efi-aarch64/resolute-updates,now 2025.11-3ubuntu7.4 all [installed,automatic]
# qemu-efi-riscv64/resolute-updates,now 2025.11-3ubuntu7.4 all [installed,automatic]
# [cut]
# qemu-system-x86/resolute-updates,now 1:10.2.1+ds-1ubuntu3.4 amd64 [installed,automatic]
# qemu-system/resolute-updates,now 1:10.2.1+ds-1ubuntu3.4 amd64 [installed]
# qemu-utils/resolute-updates,now 1:10.2.1+ds-1ubuntu3.4 amd64 [installed]

qemu-system-aarch64 --version
# should show similar output:
# QEMU emulator version 10.2.1 (Debian 1:10.2.1+ds-1ubuntu3.4)
# Copyright (c) 2003-2025 Fabrice Bellard and the QEMU Project developers

```

## Prepare ARM64 Linux VM files

```shell
mkdir -p ~/vms/debian-arm64
cd ~/vms/debian-arm64

# Download the Debian ARM64 netinst ISO
wget -O debian-13.8.0-arm64-netinst.iso  https://cdimage.debian.org/debian-cd/current/arm64/iso-cd/debian-13.8.0-arm64-netinst.iso
ls -lah  debian-13.8.0-arm64-netinst.iso && file debian-13.8.0-arm64-netinst.iso
# should show similar output:
# -rw-r--r-- 1 kuba kuba 704M Nov 21 12:45 debian-13.8.0-arm64-netinst.iso
# debian-13.8.0-arm64-netinst.iso: ISO 9660 CD-ROM filesystem data (DOS/MBR boot sector) 'Debian 13.8.0 arm64 n' (bootable)

# Create a 20 GB virtual hard drive
qemu-img create -f qcow2 debian-arm64.qcow2 20G

# Copy the writable UEFI variable store into your current directory
cp /usr/share/AAVMF/AAVMF_VARS.fd ./AAVMF_VARS.fd
```

`AAVMF_VARS.fd` is a local, writable UEFI NVRAM variable store file for an ARM64 QEMU virtual machine.

- Stores persistent boot entries: When the Debian installer finishes, it writes the UEFI boot entry (`debian / grubaa64.efi`), boot order, and firmware settings into `./AAVMF_VARS.fd` so the VM can boot from your virtual hard drive afterward.
- Pairs with `AAVMF_CODE.fd`: QEMU splits ARM64 UEFI into two flash drives `AAVMF_CODE.fd` (mounted `readonly=on`) holds the actual UEFI firmware code, while `./AAVMF_VARS.fd` (mounted `read-write`) acts as the virtual motherboard's NVRAM chip.
- The system's original file at `/usr/share/AAVMF/AAVMF_VARS.fd` is a clean template owned by root; copying it to `~/vms/debian-arm64/AAVMF_VARS.fd` gives this VM its own writable copy without modifying system files.

## Boot ARM64 Linux installer from ISO

```shell
# ./boot-from-cd.sh
qemu-system-aarch64 \
  -machine virt \
  -cpu cortex-a72 \
  -smp 4 \
  -m 4G \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/AAVMF/AAVMF_CODE.fd \
  -drive if=pflash,format=raw,file=./AAVMF_VARS.fd \
  -drive if=none,file=debian-arm64.qcow2,format=qcow2,id=hd0 \
  -device virtio-blk-pci,drive=hd0 \
  -drive if=none,file=debian-13.8.0-arm64-netinst.iso,format=raw,readonly=on,id=cd0 \
  -device virtio-scsi-pci \
  -device scsi-cd,drive=cd0 \
  -netdev user,id=net0 \
  -device virtio-net-pci,netdev=net0 \
  -device virtio-gpu-pci \
  -device qemu-xhci \
  -device usb-kbd \
  -device usb-tablet \
  -display gtk
```

## Boot ARM64 Linux VM from `vda` device

```shell
# ./boot-from-hd.sh
qemu-system-aarch64 \
  -machine virt \
  -cpu cortex-a72 \
  -smp 4 \
  -m 4G \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/AAVMF/AAVMF_CODE.fd \
  -drive if=pflash,format=raw,file=./AAVMF_VARS.fd \
  -drive if=none,file=debian-arm64.qcow2,format=qcow2,id=hd0 \
  -device virtio-blk-pci,drive=hd0 \
  -netdev user,id=net0,hostfwd=tcp::2222-:22 \
  -device virtio-net-pci,netdev=net0 \
  -device virtio-gpu-pci \
  -device qemu-xhci \
  -device usb-kbd \
  -device usb-tablet \
  -display gtk
```

Connecting device `hd0` to VirtIO block controller

```text
-drive if=none,file=debian-arm64.qcow2,format=qcow2,id=hd0 \
-device virtio-blk-pci,drive=hd0 \
```

is much faster in QEMU than using SATA controller emulation. Hard drive
will be visible as `/dev/vda[0-9]` instead of `/dev/sda[0-9]`

Similarly connecting network interface `net0`

```text
-netdev user,id=net0,hostfwd=tcp::2222-:22 \
-device virtio-net-pci,netdev=net0 \
```

to VirtIO network controller is much faster than emulating real NIC in QEMU.

## Headless boot and shutdown

```bash
# headless-boot-from-hd.sh
qemu-system-aarch64 \
  -machine virt \
  -cpu cortex-a72 \
  -smp 4 \
  -m 4G \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/AAVMF/AAVMF_CODE.fd \
  -drive if=pflash,format=raw,file=./AAVMF_VARS.fd \
  -drive if=none,file=debian-arm64.qcow2,format=qcow2,id=hd0 \
  -device virtio-blk-pci,drive=hd0 \
  -netdev user,id=net0,hostfwd=tcp::2222-:22 \
  -device virtio-net-pci,netdev=net0 \
  -monitor unix:/tmp/qemu-monitor.sock,server,nowait \
  -nographic

```

Flag `-monitor` opens Unix-socket on WSL host which can be used to
control QEMU system via `netcat`, for example:

```bash
# send single command and immediately close connection
echo "system_powerdown" | nc -N -U /tmp/qemu-monitor.sock

# run interactive (qemu) console to issue multiple commands
nc -U /tmp/qemu-monitor.sock
# (qemu) info registers
# info registers

# CPU#0
#  PC=ffff800080f56688 X00=0000000000000005 X01=ffff0000ff5db690
# X02=0000000000036931 X03=0000000000000000 X04=ffff80007d647000
# X05=4000000000000000 X06=7fffffffffffffff X07=7fffffffffffffff
# [cut]
# Q26=6e2f646d65747379:732f6e75722f0001 Q27=0000000000000000:0000000000000000
# Q28=0000000000000000:0000000000000000 Q29=0000000000000000:0000000000000000
# Q30=0000000000000000:0000000000000000 Q31=000000002e1f4428:0000000000000503
# (qemu) x /8wx 0xffff800080f56688
# x /8wx 0xffff800080f56688
# ffff800080f56688: 0xd65f03c0 0xd503201f 0xd503233f 0xa9bf7bfd
# ffff800080f56698: 0x910003fd 0x97fffff9 0xa8c17bfd 0xd50323bf
# (qemu) system_powerdown
# system_powerdown
```

To exit interactive console push `ctrl + c`.

## QEMU process management

```shell
# show qemu process info
ps aux | grep [q]emu

# send SIGTERM to qemu process - gracefully quit
pkill -f "qemu-system-aarch64"
```

`grep [q]emu` trick explanation:

`[q]` is a RegExp literal for single `q` character. So grep looks for
`qemu` literal in `ps aux` output while its own command line argument has
literal `[q]emu` so it is not caught by RegExp.


## QEMU snapshots

> **Important**
>
> Shut down the guest and stop QEMU before creating or
> restoring a snapshot with `qemu-img`. Do not run these commands against a
> disk image that is in use. The UEFI variable store (`AAVMF_VARS.fd`) is
> separate from the disk image, so back it up and restore it separately if
> you want to preserve or roll back firmware settings too.

```bash
# create backup of disk...
qemu-img snapshot -c clean_install debian-arm64.qcow2
qemu-img info debian-arm64.qcow2
# should display image and snapshot info similar to this:
# [cut]
# Snapshot list:
# ID      TAG               VM_SIZE                DATE        VM_CLOCK     ICOUNT
# 1       clean_install         0 B 2026-12-09 14:48:24  0000:00:00.000          0
# [cut]
# ...and UEFI NVRAM
cp AAVMF_VARS.fd AAVMF_VARS.fd.bak

# restore snapshot...
qemu-img snapshot -a clean_install debian-arm64.qcow2
# ...and NVRAM file
cp AAVMF_VARS.fd.bak AAVMF_VARS.fd
```


## Linux network interfaces setup

```bash
# show list of available network interfaces with their state and IP address
ip addr
# bring up interface enp0s2
ip link set enp0s2 up
```

To boot with enp0s2 interface always UP add following lines to file `/etc/network/interfaces`

```text
auto enp0s2
iface enp0s2 inet dhcp
```

and reboot the machine

## Adding kernel module (for example: nbd)

### For single use

```bash
# add Network Block Device module to kernel
sudo modprobe nbd
ls -lah /dev/nbd*
# should display list similar to this:
# brw-rw---- 1 root disk 43,   0 Dec 10 20:53 /dev/nbd0
# brw-rw---- 1 root disk 43,  32 Dec 10 20:53 /dev/nbd1
# brw-rw---- 1 root disk 43, 320 Dec 10 20:53 /dev/nbd10
# [cut]
# brw-rw---- 1 root disk 43, 224 Dec 10 20:53 /dev/nbd7
# brw-rw---- 1 root disk 43, 256 Dec 10 20:53 /dev/nbd8
# brw-rw---- 1 root disk 43, 288 Dec 10 20:53 /dev/nbd9

# remove module from kernel
sudo modprobe -r nbd
```

### Permanent auto-load

> **Note**
>
> Make sure `systemd` processes `/etc/modules-load.d/`.
> This is ensured only if `systemd=true` is enabled in `/etc/wsl.conf`
> in section `[boot]`.

```bash
cat /etc/wsl.conf | grep "systemd="
echo "nbd" | sudo tee /etc/modules-load.d/nbd.conf
```

and reboot the machine

[Back to top](#qemu-kb)
