# R5C
* Friendly Elec [NanoPi R5C](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R5C)
* 96rocks [Introduce Rockchip RK3568](https://www.96rocks.com/blog/2020/11/28/introduce-rockchip-rk3568/)
* [Rockchip-Linux](https://github.com/rockchip-linux)
* [Embedded Handbook/Bootloaders/Das U-Boot](https://wiki.gentoo.org/wiki/Embedded_Handbook/Bootloaders/Das_U-Boot#Building_U-boot_for_an_ARM64_Target)

| Property          |
| ----------------- | -------
| Chipset           | Rockchip RK3568B2
| CPU               | Quad-core ARM Cortex-A55 CPU, up to 2.0GHz (implements ARMv8.2-A 64-bit ISA)
| RAM               | 4GB LPDDR4X - [Rayson RS1G32LF4 D2BDS-53BT - 2222NNPF7](https://www.lcsc.com/product-detail/SDRAM_Rayson-RS1G32LF4D2BDS-53BT_C2840160.html)
| M.2 Wifi module   | RTL8822CE

## Light indicators
Progress        | SYS LED(Red) | LAN LED(Green) | WAN LED(Green)
| ------------- | ------------ | -------------- | --------------
| Power On      |  Solid On    | Off            | Off
| System Boot   |  Slow Flashing | Off          | Off
| Installation in Progress     | Fast Flashing  | Off | Off
| Installation Done | Slow Flashing | Solid On  | Solid On

## Partition
* Rockchip Wiki [Partitions#Default storage map](https://opensource.rock-chips.com/wiki_Partitions#Default_storage_map)

Partition      | Start Sector        | Number of Sectors | Partition Size          | PartNum in GPT | Requirements
-------------- | ------------------- | ----------------- | ----------------------- | -------------- | ------------
MBR            | 0        | 00000000 | 1      | 00000001 | 512       |     0.5 KiB |                |
Primary GPT    | 1        | 00000001 | 63     | 0000003F | 32256     |    31.5 KiB |                |
loader1        | 64       | 00000040 | 7104   | 00001bc0 | 4096000   | 3.90625 MiB | 1              | preloader (miniloader or U-Boot SPL)
Vendor Storage | 7168     | 00001c00 | 512    | 00000200 | 262144    |     256 KiB |                | SN, MAC and etc.
Reserved Space | 7680     | 00001e00 | 384    | 00000180 | 196608    |     192 KiB |                | Not used
reserved1      | 8064     | 00001f80 | 128    | 00000080 | 65536     |      64 KiB |                | legacy DRM key
U-Boot ENV     | 8128     | 00001fc0 | 64     | 00000040 | 32768     |      32 KiB |                |
reserved2      | 8192     | 00002000 | 8192   | 00002000 | 4194304   |       4 MiB |                | legacy parameter
loader2        | 16384    | 00004000 | 8192   | 00002000 | 4194304   |       4 MiB | 2              | U-Boot or UEFI
trust          | 24576    | 00006000 | 8192   | 00002000 | 4194304   |       4 MiB | 3              | trusted-os like ATF, OP-TEE
boot           | 32768    | 00008000 | 229376 | 00038000 | 117440512 |     112 MiB | 4              | kernel, dtb, extlinux.conf, ramdisk
rootfs         | 262144   | 00040000 | -      | -        | -         |           - | 5              | Linux system
Secondary GPT  | 16777183 | 00FFFFDF | 33     | 00000021 | 16896     |    16.5 KiB |

Note #1
* The original documentation calculated the "loader1" partition size of 4096000
  bytes to "2.5MB".

Note #2
The "boot" partition must:
* be set to Legacy, BIOS, bootable
* be have a filesystem readable by U-Boot
* contain a `boot.cmd`

### Create
The first partition starts at 16MB (32768 sectors for 512 byte sectors)

```
sfdisk /dev/sd? <<EOF
label: gpt
first-lba: 64
start=64 size=7104 name="loader1" type=L attrs="RequiredPartition"
start=16384 size=8192 name="loader2" type=L attrs="RequiredPartition"
start=24576 size=8192 name="trust" type=L attrs="RequiredPartition"
start=32768 size=229376 name="boot" type=L attrs="RequiredPartition LegacyBIOSBootable"
name="rootfs" type=L
EOF

```
Verify sectors created as intended:
* `sfdisk -uS -d /dev/sd?`

Format boot and root.
* `mkfs.ext4 /dev/sd?4 -L boot`
* `mkfs.ext4 /dev/sd?5 -L root`

## Boot loader
* friendlyarm [sd-fuse_rk3568](https://github.com/friendlyarm/sd-fuse_rk3568)
* Rockchip Wiki [Boot option](https://opensource.rock-chips.com/wiki_Boot_option)
* Rockchip Wiki [U-Boot](https://opensource.rock-chips.com/wiki_U-Boot)

There are two methods to boot Rockchip rk3568:
* U-Boot with SPL, TPL
* Rockchip MiniLoader

```
+--------+----------------+----------+-------------+---------+
| Boot   | Terminology #1 | Actual   | Rockchip    | Image   |
| stage  |                | program  |  Image      | Location|
| number |                | name     |   Name      | (sector)|
+--------+----------------+----------+-------------+---------+
| 1      |  Primary       | ROM code | BootRom     |         |
|        |  Program       |          |             |         |
|        |  Loader        |          |             |         |
|        |                |          |             |         |
| 2      |  Secondary     | U-Boot   |idbloader.img| 0x40    | Pre-loader
|        |  Program       | TPL/SPL  |             |         |
|        |  Loader (SPL)  |          |             |         |
|        |                |          |             |         |
| 3      |  -             | U-Boot   | u-boot.itb  | 0x4000  | Including u-boot and ATF
|        |                |          | uboot.img   |         | Only used with mini-loader
|        |                |          |             |         |
|        |                | ATF/TEE  | trust.img   | 0x6000  | Only used with mini-loader
|        |                |          |             |         |
| 4      |  -             | kernel   | boot.img    | 0x8000  |
|        |                |          |             |         |
| 5      |  -             | rootfs   | rootfs.img  | 0x40000 |
+--------+----------------+----------+-------------+---------+

Partition Map for MMC device 1  --   Partition Type: EFI

Part    Start LBA       End LBA         Name
        Attributes
        Type GUID
        Partition GUID
  1     0x00000040      0x00001bff      "loader1"
        attrs:  0x0000000000000001
        type:   0fc63daf-8483-4772-8e79-3d69d8477de4
        guid:   f1e7305b-043d-4102-afa7-7623a7426cc6
  2     0x00004000      0x00005fff      "loader2"
        attrs:  0x0000000000000001
        type:   0fc63daf-8483-4772-8e79-3d69d8477de4
        guid:   a578d45e-962e-49e7-a5e8-d0ed24cacfa2
  3     0x00006000      0x00007fff      "trust"
        attrs:  0x0000000000000001
        type:   0fc63daf-8483-4772-8e79-3d69d8477de4
        guid:   20243b80-27b1-433f-9807-ae08a8d6c59f
  4     0x00008000      0x0003ffff      "boot"
        attrs:  0x0000000000000005
        type:   0fc63daf-8483-4772-8e79-3d69d8477de4
        guid:   258bee33-bf04-4265-b8cd-4ab0fdaf4e49
  5     0x00040000      0x0ee1a7ff      "rootfs"
        attrs:  0x0000000000000000
        type:   0fc63daf-8483-4772-8e79-3d69d8477de4
        guid:   fd7874d3-1094-4400-bc9f-3cab42b3010e

```

| Boot order | eMMC (SPI)  | SD Card
| ---------- | ----------- | -------
| SD Card    | Unavailable | U-boot
| SD Card    | Unavailable | MiniLoader
| SD Card    | MiniLoader  | MiniLoader
| eMMC       | MiniLoader  | U-boot
| eMMC       | U-boot      | MiniLoader
| eMMC       | U-boot      | U-boot

### U-boot (SPL, TPL)
* U-Boot Board-specific doc [Rockchip](https://u-boot.readthedocs.io/en/latest/board/rockchip/rockchip.html)
* Download [U-Boot](https://github.com/u-boot/u-boot)

Boot content and flow overview
| Sector  | Partition     | File          | Content
| ------- | ------------- | ------------- | -------
| 0x40    | LOADER1_START | idbloader.img | u-boot-tpl.bin
|         |               |               | u-boot-spl.bin
| 0x4000  | LOADER2_START | u-boot.itb    | u-boot-nodtb.bin
|         |               |               | bl31.elf
|         |               |               | bl31_dram.elf
|         |               |               | bl31_sram.elf
|         |               |               | bl31_m0.elf
|         |               |               | bl32.bin
|         |               |               | tee.bin
|         |               |               | u-boot.dtb
| 0x6000  | TRUST_START   |               | (nothing)
| 0x8000  | BOOT_START    | boot.img      | extlinux/extlinux.conf
|         |               |               | zImage/Image - grub.efi
|         |               |               | rkxx.dtb - ramdisk
| 0x40000 | ROOTFS_START  | rootfs.img    |

#### TF-A (Trusted Firmware-A)
* [Trusted Firmware-A](https://github.com/ARM-software/arm-trusted-firmware)
* [Rockchip SoCs](https://github.com/ARM-software/arm-trusted-firmware/blob/master/docs/plat/rockchip.rst)

As of writing (2024-03-31) no support for RK3568. However, a patch has been
released and is being reviewed.
* [Patch](https://review.trustedfirmware.org/c/TF-A/trusted-firmware-a/+/21840)

For now, download the pre-compiled binaries from Rockchip.
* Rockchip [rkbin](https://github.com/rockchip-linux/rkbin)
  * [tools/ddrbin_tool_user_guide.txt](https://github.com/rockchip-linux/rkbin/blob/master/tools/ddrbin_tool_user_guide.txt)

#### Compile U-boot
* Requirements:
  * `python-pyelftools` for `rk3568_bl31_v1.43.elf`

All Rockchip platforms are now supporting a single boot image using binman, with
the exception for rk3128 which has no support for SPL.

Make U-boot Rockchip binary:

```
export ARCH=arm64
export DTC_FLAGS="-@"
export CFLAGS=""
export CPPFLAGS=""
export CROSS_COMPILE=aarch64-linux-gnu-
export PLAT=rk3568
export BL31=/path/to/rkbin/rk3568_bl31_v1.44.elf
export ROCKCHIP_TPL=/path/to/rkbin/rk3568_ddr_1560MHz_v1.21.bin

make nanopi-r5c-rk3568_defconfig
make
```

Write the U-boot Rockchip binary. Note, no device part number.

`sudo dd if=u-boot-rockchip.bin of=/dev/sd? bs=512 seek=64`
`sync`

It should be equivalent to the old method:
```
dd if=idbloader.img of=/dev/sd? bs=512 seek=64
dd if=u-boot.itb    of=/dev/sd? bs=512 seek=16384
```

Next
* [configure boot](#Boot-configuration)
* install Linux [OS](#OS)

#### Debug
Review Linux kernel configuration:
* Where the block U-boot is stored on SD Card:
  `CONFIG_SYS_MMCSD_RAW_MODE_U_BOOT_SECTOR=0x4000`
* Special boot process:
  `CONFIG_SPL_ROCKCHIP_BACK_TO_BROM is not set`
* U-boot support for Linux raw initrd image.
  `CONFIG_SUPPORT_RAW_INITRD=y`

#### Errors

```
Image 'simple-bin' is missing external blobs and is non-functional: rockchip-tpl atf-bl31

/binman/simple-bin/mkimage/rockchip-tpl (rockchip-tpl):
   An external TPL is required to initialize DRAM. Get the external TPL
   binary and build with ROCKCHIP_TPL=/path/to/ddr.bin. One possible source
   for the external TPL binary is https://github.com/rockchip-linux/rkbin.

/binman/simple-bin/fit/images/@atf-SEQ/atf-bl31 (atf-bl31):
   See the documentation for your board. You may need to build ARM Trusted
   Firmware and build with BL31=/path/to/bl31.bin

Image 'simple-bin' is missing optional external blobs but is still functional: tee-os

/binman/simple-bin/fit/images/@tee-SEQ/tee-os (tee-os):
   See the documentation for your board. You may need to build Open Portable
   Trusted Execution Environment (OP-TEE) and build with TEE=/path/to/tee.bin
```
The U-boot works with the OP-TEE error.
* `WARNING: No OPTEE provided by BL2 boot loader, Booting device without OPTEE initialization. SMC's destined for OPTEE will return SMC_UNK`
* `ERROR:   Error initializing runtime service opteed_fast`

### Rockchip MiniLoader
* [Rockchip Kernel](https://opensource.rock-chips.com/wiki_Rockchip_Kernel)
* [Using upstream u-boot 2021.01](https://forum.odroid.com/viewtopic.php?t=41777)

The method for building the Rockchip MiniLoader has not been confirmed. The
notes are kept as documentation.

Boot content and flow overview
| Sector  | Partition     | File          | Content
| ------- | ------------- | ------------- | -------
| 0x40    | LOADER1_START | idbloader.img | ddr.bin (rkxx_ddr_vx.xx.bin)
|         |               |               | rkxx_miniloader_vx.xx.bin
| 0x4000  | LOADER2_START | u-boot.img    | u-boot.bin or UEFI.FD
| 0x6000  | TRUST_START   | trust.img     | bl31.elf
|         |               |               | bl31_dram.bin
|         |               |               | bl31_sram.bin
|         |               |               | bl31_m0.bin
|         |               |               | rk3xxx_bl32_vx.xx.bin
|         |               |               | tee.bin
| 0x8000  | BOOT_START    | boot.img      | extlinux/extlinux.conf
|         |               |               | zImage/Image - grub.efi
|         |               |               | rkxx.dtb - ramdisk
| 0x40000 | ROOTFS_START  | rootfs.img    |

Copy the following files to a directory:
* `/path/to/rkbin/rk3568_ddr_1560MHz_v1.18.bin`
* `/path/to/rkbin/rk3568_miniloader_spinand_v1.15`
* `/path/to/rkbin/rk3568_bl31_v1.43.elf`
* `/path/to/rkbin/rk3568_bl32_v2.10.bin`
* `/path/to/rkbin/RKTRUST/RK3568TRUST.ini` (adjust paths to bl31 and bl32)
* `/path/to/rkbin/tools/mkimage`
* `/path/to/rkbin/tools/loaderimage`
* `/path/to/rkbin/tools/trust_merger`
* `/path/to/u-boot/idbloader.img`
* `/path/to/u-boot/u-boot-spl.bin`
* `/path/to/u-boot/u-boot-tpl.bin` -- not necessary?
* `/path/to/u-boot/u-boot.itb`
* `/path/to/u-boot/u-boot.bin`
* `/path/to/u-boot/u-boot.img`

1. idbloader.img

rkbintools/mkimage -> `Error: Bad parameters for image type` (rk3568)

```
tools/mkimage -n rk3568 -T rksd -d rk3568_ddr_1560MHz_v1.18.bin idbloader.img`
cat rk3568_miniloader_spinand_v1.15 >> idbloader.img
```
* `-n` name
* `-T rksd` Rockchip SD Boot Image, use `-T list` to show all available types.
* `-d datafile` use image data from 'datafile'.
* `<image>` that is the `idbloader.img`

2. u-boot.img

```
tools/mkimage -n rk3568 -T rksd -d u-boot-tpl.bin idbloader.img` # Note TPL
cat u-boot-spl.bin >> idbloader.img
```

```
tools/loaderimage --pack --uboot u-boot.bin uboot.img <CONFIG_SYS_TEXT_BASE>
```
Entry point address = 0xa00000 (reported for arch linux arm)
The closest possible value for `CONFIG_SYS_TEXT_BASE` found in:
`u-boot/source/configs/nanopi-r5c-rk3568_defconfig` TEXT_BASE 0x00a00000

3. trust.img

Create `trust.img`
`./trust_merger RK3568TRUST.ini`

4. boot.img

Boot partition
`boot.img` OR boot folder with `Image`, `dtb` and `exitlinux`.

5. Write
```
dd if=idbloader.img of=sdb bs=512 seek=64
dd if=u-boot.img    of=sdb bs=512 seek=16384
dd if=trust.img     of=sdb bs=512 seek=24576
dd if=boot.img      of=sdb bs=512 seek=32768  # Or partition start
dd if=rootfs.img    of=sdb bs=512 seek=262144 # Or partition start
sync
```

### Boot configuration
The standard format for boot configuration files is `extlinux.conf`, as
handled by U-Boot's "syslinux" (disk) or "pxe boot" (network). The official
U-Boot documentation " ...recommends that distros generate extlinux.conf rather
than boot.scr. extlinux.conf is intended to work across multiple bootloaders,
whereas boot.scr will only work with U-Boot. ..."
* [README.distro](https://u-boot.readthedocs.io/en/latest/develop/distro.html)

The Linux kernel `CONFIG_BOOTMETH_EXTLINUX=y` enables support for `extlinux/extlinux.conf`.

Configuration example:
```
mkdir /boot/extlinux
cat > /boot/extlinux/extlinux.conf << EOF

menu title ExtLinux Boot Options

timeout 10
default ArchLinuxArm

# Recommended to use the `linux` parameter rather than `kernel`
# https://wiki.syslinux.org/wiki/index.php?title=SYSLINUX#KERNEL_file
label ArchLinuxArm
  linux /Image
  fdtdir /dtbs/rockchip/
  fdt    /dtbs/rockchip/rk3568-nanopi-r5c.dtb
  initrd /initramfs-linux.img
  # Pass kernel parameters and arguments
  append root=PARTUUID=<PARTUUID> rootwait rootfstype=ext4 rw
  init=/usr/lib/systemd/systemd
EOF

```
In U-boot shell it is possible to replace or add additional parameters. For example:
* `setenv bootargs 'console=ttyS0,1500000n8 root=/dev/mmcblk1p5'`
* `setenv bootargs ${bootargs} console=tty0 earlyprintk=ttyS2,1500000n8 noinitrd video=HDMI-A-1:1920x1080@60`

## OS

### Compile kernel
The directory structure
```
/linux/
  <version>/
    build/
      nanopi-rc5/
    src/
      <linux source files>
    build.script
```

The build.script:
```
cd src

make O=../build/nanopi-rc5 mrproper

export ARCH=arm64
export DTC_FLAGS="-@"
export CFLAGS=""
export CPPFLAGS=""
export CROSS_COMPILE=aarch64-linux-gnu-
export PLAT=rk3568
export BL31="/path/to/rkbin-master/bin/rk35/rk3568_bl31_v1.44.elf"
export ROCKCHIP_TPL="/path/to/rkbin-master/bin/rk35/rk3568_ddr_1560MHz_v1.21.bin"

# The config files are found in `arch/arm64/configs/`
make O=../build/nanopi-rc5 nanopi5_linux_defconfig dtbs Image -j4

```

The build output of interest:
* `build/nanopi-rc5/arch/arm64/boot/dts/rockchip/rk3568-nanopi-r5c.dtb`
* `build/nanopi-rc5/arch/arm64/boot/Image`

As of writing (2024-04-01) the [ArchLinux Arm](Arch-inux-Arm) distribution is used.
Attempting to boot with the compiled Image to ArchLinuxARM with and without
`initramfs` fails.

```
label ArchLinux
  kernel /Image
  fdtdir /dtbs/rockchip/
  fdt    /dtbs/rockchip/rk3568-nanopi-r5c.dtb
  append root=PARTUUID=a69bdd02-d479-403c-cb0f1-8209ffb1e16 rootwait rootfstype=ext4 rw init=/usr/lib/systemd/systemd video=HDMI-A-1:1920x1080@60>
```

```
[   10.726337] platform fe720000.saradc: deferred probe pending: platform: wait for supplier /i2c@fdd40000/pmic@20/regulators/LDO_REG7
[   10.727528] platform fe2b0000.mmc: deferred probe pending: platform: wait for supplier /i2c@fdd40000/pmic@20/regulators/LDO_REG5
[   10.728591] platform hdmi-sound: deferred probe pending: asoc-simple-card: parse error
[   10.729327] platform fdc20000.syscon:io-domains: deferred probe pending: platform: wait for supplier /i2c@fdd40000/pmic@20/regulators/SWITCH_REG1
[   10.730575] platform fe0a0000.hdmi: deferred probe pending: platform: wait for supplier /i2c@fdd40000/pmic@20/regulators/LDO_REG9
```
#### Build modules
* [Building External Modules](https://docs.kernel.org/kbuild/modules.html)

1. cfg80211 - wireless configuration API (CFG80211)
2. Generic IEEE 802.11 Networking Stack (mac80211) (MAC80211)
3. Realtek 802.11ac wireless chips support (RTW88)
4. Realtek 8822CE PCI wireless network adapter (RTW88_8822CE)

```
Realtek 8822CE PCI wireless network adapter (RTW88_8822CE)

CONFIG_RTW88_8822CE:

Select this option will enable support for 8822CE chipset

802.11ac PCIe wireless network adapter

Symbol: RTW88_8822CE [=n]
Type : tristate
Defined at drivers/net/wireless/realtek/rtw88/Kconfig:70
Prompt: Realtek 8822CE PCI wireless network adapter
Depends on: NETDEVICES [=y] && WLAN [=y] && WLAN_VENDOR_REALTEK [=y] && RTW88 [=n] && PCI [=y]
Location:
-> Device Drivers
-> Network device support (NETDEVICES [=y])
-> Wireless LAN (WLAN [=y])
-> Realtek devices (WLAN_VENDOR_REALTEK [=y])
-> Realtek 802.11ac wireless chips support (RTW88 [=n])
-> Realtek 8822CE PCI wireless network adapter (RTW88_8822CE [=n])
Selects: RTW88_CORE [=n] && RTW88_PCI [=n] && RTW88_8822C [=n]
```

In the build script:
```
make O=../build/nanopi-rc5 nanopi5_linux_defconfig modules
```

#### Build initramfs
* Todo?

### Arch Linux Arm
* [Generic AArch64 Installation](https://archlinuxarm.org/platforms/armv8/generic)

1. Mount the root partition `# mount /dev/sd?5 /mnt`
2. Extract Arch Linux ARM distribution to mount point as root user and not as
`sudo` in order to preserve the extended attributes and ACL:
  * `tar -xvf ArchLinuxARM-aarch64-latest.tar -C /mnt`
  * `bsdtar -xpf ArchLinuxARM-aarch64-latest.tar -C /mnt`
  * `sync`
3. Move the content of the `boot` directory to a new directory `boot_orig`.
4. Mount the boot partition `# mount /dev/sd?4 /mnt/boot`
5. Create directory:
    `dtbs/rockchip/`
    `extlinux/`
6. Copy the `rk3568-nanopi-r5c.dtb` from the [compiled kernel](#Compile-kernel) to `dtbs/rockchip/`.
  * Permit it to execute `chmod +x rk3568-nanopi-r5c.dtb`.
7. Copy from the original boot directory. Note the limit space on the boot partition!
  * `Image`
    * `Image.gz` loads but fails at root mount?
  * `initramfs-linux.img`
8. Copy or create the `extlinux/extlinux.conf`
9. `unmount /mnt/boot`
10. `unmount /mnt`

The system should boot.
* User account and password: alarm
* Root password: root

#### Basic system configuration
A minimal configuration to expand depending on additional functional requirements.

* `arch-chroot /mnt`

| file | package | configure
| ---- | ------- | ---------
| `/etc/adjtime`     | (base) | Adjust the hardware clock from the system clock with the assumption that the hardware clock is in UTC: `# hwclock --systohc --utc`.
| `/etc/hostname`    | (base) | Edit file in a text editor; add `<hostname>`. Alternatively, use [SystemD](systemd) `# hostnamectl set-hostname <hostname>`.
| `/etc/hosts`       | (base) | Edit file in a text editor: `127.0.0.1 <hostname>.localdomain <hostname>`.
| `/etc/localtime`   | (base) | A syslink from the [Time Zone Database](https://www.iana.org/time-zones) database to localtime: `$ ln -sf /usr/share/zoneinfo/<region>/<city> /etc/localtime`.
| `/etc/locale.conf` | (base) | Add locale, for example, `LANG=en_US.UTF-8`.
| `/etc/locale.gen`  | (base) | Uncomment locale in `locale.gen` and generate [locale.conf](../blob/master/fhs/etc/locale.conf) and resources in `/usr/lib/locale` with `locale-gen`. Remember, any additional language later assigned requires to be uncommented in the `locale.gen` and `locale-gen` re-generated.
| [/etc/vconsole.conf](../blob/master/fhs/etc/vconsole.conf) | (base) | Add keyboard [loadkeys keymap](keyboard#loadkeys) as `KEYMAP`.

#### Initialize key ring

```
pacman-key --init
pacman-key --populate archlinuxarm
```

#### System update
Unmount the `/boot` because it could cause problems during the system update.
For example:

* Conflicting with the existing DTB.
`linux-aarch64: /boot/dtbs/rockchip/rk3568-nanopi-r5c.dtb exists in filesystem`

* Not enough space.
```
error: Partition /boot too full: 78626 blocks needed, 0 blocks free
error: not enough free disk space
error: failed to commit transaction (not enough free disk space)
Errors occurred, no packages were upgraded.
```

Start the system update:
* `pacman -Sy archlinux-keyring`
* `pacman -Syy`
* `pacman -Syu`

After the update is finished.

1. Rename the boot directory. For example, boot_YYYY-MM-DD
2. Re-mount the boot directory.
3. Copy the `rk3568-nanopi-r5c.dtb` from boot_YYYY-MM-DD to the mounted boot.
  * Ensure it is executable `chmod +x rk3568-nanopi-r5c.dtb`.
4. Copy from boot_YYYY-MM-DD to the mounted boot.
  * `Image`
  * `initramfs-linux.img`

Exit `arch-chroot` and boot up!

##### `mkinitcpio`
Cannot build mkinitcpio?
* `mkinitcpio -c /etc/mkinitcpio.conf -g /boot/initramfs-linux.img -k 6.8.2-1-aarch64-ARCH`

#### Install on MMC
If intending to install on the MMC.
* Copy the `u-boot-rockchip.bin` and `rkbintools`
* Install `rsync`
  * `rsync -avxHAXhn --exclude='/mnt' / /mnt`
* Install necessary packages, for example for compiling, networking.

#### On login
1. Change the root password.
2. Create new user account.
3. Remove the default "alarm" account

#### Troubleshoot
| Event | Error | Cause | Remedy
| ----- | ----- | ----- | ------
| arch-chroot | `chroot: failed to run command ‘/bin/bash’: Exec format error` | Trying to change root to a different executable environment. For example, from x86-64 to aarch64 | `pacman -S  qemu-user-static-binfmt qemu-user-static` and `systemctl start systemd-binfmt` then `ls -la /proc/sys/fs/binfmt_misc` should list `qemu-aarch64`
| boot | `"Bad ARM64 Image magic!"` | Either corrupt or compiled with wrong arch. For example, compiled as "arm" (32) instead of "arm64". |
| `Retrieving file: /boot/Image` | `Skipping ArchLinux for failure retrieving kernel`<br />`Boot failed (err=-14)` | The path to the Image file. |

#### Cannot mount root
The error occurs when using the compiled kernel Image without an `initramfs-linux.img`.
```
Waiting 10 seconds for device /dev/disk/by-partuuid/94ea79-08-9b5d-fccb-9f0e18201566 ...
[   10.731020] platform fe720000.saradc: deferred probe pending: platform: wait for supplier /i2c@fdd40000/pmic@20/regulators/LDO_REG7
[   10.732190] platform hdmi-sound: deferred probe pending: asoc-simple-card: parse error
[   10.732931] platform fdc20000.syscon:io-domains: deferred probe pending: platform: wait for supplier /i2c@fdd40000/pmic@20/regulators/SWITCH_REG1
[   10.734144] platform fe0a0000.hdmi: deferred probe pending: platform: wait for supplier /i2c@fdd40000/pmic@20/regulators/LDO_REG9
ERROR: device 'PARTUUID=94ea79-08-9b5d-fccb-9f0e18201566' not found. Skipping fsck.
:: mounting 'PARTUUID=94ea79-08-9b5d-fccb-9f0e18201566' on real root
mount: /new_root: can't find PARTUUID=94ea79-08-9b5d-fccb-9f0e18201566.
You are now being dropped into an emergency shell.
sh: can't access tty; job control turned off
[rootfs ]# ls /dev/disk
mount /dev/sda2 new_root
exit
```

# R5S
* Friendly Elec [NanoPi R5S](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R5S)

| Property          |
| ----------------- | -------
| Chipset           | Rockchip RK3568B2
| CPU               | Quad-core ARM Cortex-A55 CPU, up to 2.0GHz (implements ARMv8.2-A 64-bit ISA)


# Debug
* [UART](uart.md)

The level signal is 3.3V.

1. GND (USB) to GND (board, closest to USB-C power)
2. RX  (USB) to TX  (board, after GND)
2. TX  (USB) to RX  (board, after TX)