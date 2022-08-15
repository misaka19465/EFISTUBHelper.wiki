An example was provided in `example/`.

## efistub.conf
- start-bootnum: 0000 by default. If you have other EFI entries, you can enlarge the number and put other entries in front of it.
- disk: Disk of your ESP partition. _If you are installing from AUR, this would be auto-generated._
- partnum: Number of your ESP partition. _If you are installing from AUR, this would be auto-generated._
- default-cmdline: Default cmdline for all kernels that you did not provide specific config. _If you are installing from AUR, this would be auto-generated._

For example, if your ESP partition is /dev/sda1, `disk` should be set to `/dev/sda` and `partnum` should be set to `1`.

If you are using NVMe or eMMC disks, for example, if your ESP partition is /dev/nvme0n1p1, `disk` should be set to `/dev/nvme0n1` and `partnum` should be set to `1`. __NO p HERE__

default-cmdline should contain `root` flag, and should not contain `initrd` flag. ucode and initramfs will be auto detected.

## efistub.d
- label: Label that will be displayed in BIOS of this kernel.
- cmdline: Specific cmdline for this kernel.

Specific config for each kernel.

For example, if your kernel named `vmlinuz-linux`, then create a file named `linux.conf` here. _(Remove `vmlinuz-` in front.)_

cmdline should contain `root` flag, and should not contain `initrd` flag. ucode and initramfs will be auto detected.