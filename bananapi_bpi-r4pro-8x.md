# BPI-R4 Pro (8X)
* [Banana Pi BPI-R4 Pro Wifi7 Router board design with Mediatek MT7988A](https://docs.banana-pi.org/en/BPI-R4_Pro/BananaPi_BPI-R4_Pro)
* [MediaTek Filogic 880](https://www.mediatek.com/products/broadband-wifi/mediatek-filogic-880)

| Hardware           | Implementation
| ------------------ | -------
| Chipset            | MediaTek MT7988A (Filogic 880)
| CPU                | Quad-core Arm Cortex-A73, 1.8GHz processor
| RAM                | 8GB DDR4
| M.2 E-Key 2230 (2x)| PCIe3.0 1-lane interface for NVME SSD

## Network
Hardware and driver mapping
| Group    | DTB Interface Name | OS Renamed To     | Speed   | Driver / Underlying Hardware
| -------- | ------------------ | ----------------- | ------- | ----------------------------
| CPU Link | eth0               | eth0              | 10Gbps  | mtk_soc_eth (Internal link to MT7530)
| CPU Link | eth1               | lan               | 10Gbps  | mtk_soc_eth (Direct link to WAN Mux)
| CPU Link | eth2               | eth2              | 10Gbps  | mtk_soc_eth (Internal link to MxL86252C)
| 1G LAN   | lan0@eth0          | lan5@eth0         | 1Gbps   | MediaTek MT7530 (Internal PHY)
| 1G LAN   | lan3@eth0          | lan3@eth0         | 1Gbps   | MediaTek MT7530 (Internal PHY)
| 2.5G LAN | mxl_lan0@eth2      | lan1@eth2         | 2.5Gbps | MaxLinear MxL86252C (Internal GPY PHY)
| 2.5G LAN | mxl_lan1@eth2      | lan2@eth2         | 2.5Gbps | MaxLinear MxL86252C (Internal GPY PHY)
| 2.5G LAN | mxl_lan2@eth2      | mxl_lan2@eth2     | 2.5Gbps | MaxLinear MxL86252C (Internal GPY PHY)
| 2.5G LAN | mxl_lan3@eth2      | lan4@eth2         | 2.5Gbps | MaxLinear MxL86252C (Internal GPY PHY)
| 10G WAN  | eth1 (Mux Ch0)     | lan               | 10Gbps  | Aeonsemi AS21xxx (phy@28)
| 10G WAN  | eth1 (Mux Ch1)     | lan               | 10Gbps  | SFP+ Module (sfp2 / sfp@5f)
| 10G LAN  | mxl_lan5@eth2 (Mux Ch1)| mxl_lan5@eth2 | 10Gbps  | Aeonsemi AS21xxx (phy@24)
| 10G LAN  | mxl_lan5@eth2 (Mux Ch0)| mxl_lan5@eth2 | 10Gbps  | SFP+ Module (sfp1 / sfp@57)

Port numbered from left (1) to right, where the last right port is next to DC12V connection.

Architecture and routing
| RJ45 | Interface Name | Logical Type    | Intermediary Switch / Mux | Physical Endpoint
| ---- | -------------- | --------------- | ------------------------- | -----------------
| -    | eth0           | CPU Master Port | None (Direct to Switch)   | SoC Internal -> MT7530 Switch
| 7    | eth1 (lan)     | 10G WAN Shared  | ethernet-mux@1 (GPIO 3)   | RJ45: Aeonsemi PHYSFP+: SFP Cage 2
| -    | eth2           | CPU Master Port | None (Direct to Switch)   | SoC Internal -> MxL86252C Switch
| 5    | lan0@eth0      | 1G User Port    | MediaTek MT7530           | MT7530 Port 0
| -    | lan3@eth0      | 1G User Port    | MediaTek MT7530           | MT7530 Port 3
| 1    | mxl_lan0@eth2  | 2.5G User Port  | MaxLinear MxL86252C       | MxL86252C Port 0
| 2    | mxl_lan1@eth2  | 2.5G User Port  | MaxLinear MxL86252C       | MxL86252C Port 1
| 3    | mxl_lan2@eth2  | 2.5G User Port  | MaxLinear MxL86252C       | MxL86252C Port 2
| 4    | mxl_lan3@eth2  | 2.5G User Port  | MaxLinear MxL86252C       | MxL86252C Port 3
| -    | mxl_lan4@eth2  | Disabled in DTB | MaxLinear MxL86252C       | MxL86252C Port 4 (Unused)
| 6    | mxl_lan5@eth2  | 10G LAN Shared  | MxL86252C Port 6 -> ds-mux@0 (GPIO 54) | RJ45: Aeonsemi PHYSFP+: SFP Cage 1

# Partition
* BPI-R4Pro-8X-BE14-MT76-OpenWRT24.10-DSA-sdcard-251229

| # | Sector Start | Sector Stop | Size    | Name       | Content
| 1 | 34           | 8191        | 4.0 MiB | bl2        | idbloader.img
| 2 | 8192         | 9215        | 512 KiB | ubootenv   | U-Boot env (empty)
| 3 | 9216         | 13311       | 2.0 MiB | factory    | Factory data (empty)
| 4 | 13312        | 21503       | 4.0 MiB | fip        | fip-full.bin (BL31+U-Boot)
| 5 | 24576        | 286719      | 128 MiB | recovery   | Recovery squashfs
| 6 | 286720       | 327679      | 20  MiB | install    | SPINAND installer
| 7 | 327680       | 1245183     | 448 MiB | production | Root filesystem

Partition overview:
```
Dec      Hexa       Description
--------------------------------------------------------------
0        0x0       Device tree blob (DTB), version: 17, CPU ID: 0,
                   total size: 4096 bytes
4096     0x1000    gzip compressed data, operating system:
                   Unix, timestamp: 1970-01-01 00:00:00,
                   total size: 6744914 bytes
6750208  0x670000  Device tree blob (DTB), version: 17, CPU ID: 0,
                   total size: 55905 bytes
6807552  0x67E000  Device tree blob (DTB), version: 17, CPU ID: 0,
                   total size: 1550 bytes
6811648  0x67F000  Device tree blob (DTB), version: 17, CPU ID: 0,
                   total size: 289 bytes
6815744  0x680000  Device tree blob (DTB), version: 17, CPU ID: 0,
                   total size: 1478 bytes
6819840  0x681000  Device tree blob (DTB), version: 17, CPU ID: 0,
                   total size: 2293 bytes
6823936  0x682000  SquashFS file system, little endian, version: 4.0,
                   compression: xz, inode count: 3874,
                   block size: 262144,
                   image size: 105268801 bytes, created: 2025-06-17 03:09:13
```
Where the DTBs:
```
Name  Position      Description
      0x0.dtb       FIT image metadata (describes kernel image), not a hardware DTB – Can be ignored
main  0x670000.dtb  Main board DTB – contains most hardware (CPU, PCIe, Ethernet, I2C, etc.) but no MMC node.
emmc  0x67E000.dtb  Overlay that configures mmc0 for eMMC (8‑bit, HS400).
rtc   0x67F000.dtb  Overlay to enable the RTC (pcf8563).
sd    0x680000.dtb  Overlay that configures mmc0 for SD card (4‑bit, CD pin, etc.). This is what you need.
wifi  0x681000.dtb  Overlays for WiFi regulators and PCIe WiFi nodes
```

## Extract
### Partition 7
1. Write the official SD-card system image
  `dd if=BPI-R4Pro-8X-BE14-MT76-OpenWRT24.10-DSA-sdcard-251229.img of=/dev/sd? bs=1M count=20 conv=fsync`
2. Repair the partition, e.g.
   * `gdisk /dev/sd?`
   * `Warning! Secondary header is placed too early on the disk! Do you want to correct this problem? (Y/N): n`
3. Extract partition 7
  `dd if=/BPI-R4Pro-8X-BE14-MT76-OpenWRT24.10-DSA-sdcard-251229.img of=prod.bin bs=512 skip=327680 count=$((546816 - 327680)) status=progress`

## Create partition on SD
1. Make sure the storage device is unmounted `lslbk -f`
2. Wipe the existing partition table `sgdisk -Z /dev/sd?`
3. Ensure the beginning of the device is empty `dd if=/dev/zero of=/dev/sd? bs=1M count=20`

I could not recreate a working partition map and boot process. The approach taken:
1. Write the official SD-card system image
  `dd if=BPI-R4Pro-8X-BE14-MT76-OpenWRT24.10-DSA-sdcard-251229.img of=/dev/sd? bs=1M count=20 conv=fsync`
2. Delete partitions 5, 6, 7, e.g.
   * `fdisk /dev/sdb?` and `d`
3. Create a new partition; it becomes the fifth, e.g.
   * `fdisk /dev/sdb?` and `n`
4. Format the partition 5 to ext4
   `mkfs.ext4 -L root /dev/sd?5`
5. Make a note of the PARTUUID:
   `blkid /dev/sdb5`

# Boot-loader
## Copy from BPI-R4Pro-8X-BE14-MT76-OpenWRT (24.10-DSA-251229)
I tried many different methods to extract the boot loader from the image.
They all failed. The successful solution was to boot the OS and copy:
* `/sys/firmware/fdt`
* Rename it to `mt7988a-bananapi-bpi-r4-pro-8x-sd.dtb`

# Linux
## Boot kernel - Probe and test
Boot up with the SD-card. The official boot menu should come up:
```
      ( ( ( OpenWrt ) ) )  [SD card]       U-Boot 2024.10-OpenWrt-unknown (Jun 17 2025 - 03:09:13 +00
    1. Run default boot command.
    2. Boot system via TFTP.
    3. Boot production system from SD card.
    4. Boot recovery system from SD card.
    5. Load production system via TFTP then write to SD card.
    6. Load recovery system via TFTP then write to SD card.
    7. Install bootloader, recovery and production to NAND.
    8. Reboot.
    9. Reset all settings to factory defaults.
    0. Exit


Press UP/DOWN to move, ENTER to select, ESC to quit
```
7. Exit the menu (0)

Confirm root and boot:
* `ls mmc 0:5`
* `ls mmc 0:5 /boot`

Test kernel boot:
`setenv kernel_addr_r  0x50000000`
`setenv fdt_addr_r     0x60000000`
`setenv ramdisk_addr_r 0x62000000`

1. Load the Kernel (usually around 20-30MB)
`ext4load mmc 0:5 ${kernel_addr_r} /boot/Image`      # Linux 7.x-aarch64-ARCH
`ext4load mmc 0:5 ${kernel_addr_r} /boot/Image.owrt` # Linux 6.6.93

2. Load the Device Tree Blob (the hardware map)
`ext4load mmc 0:5 ${fdt_addr_r} /boot/dtbs/mediatek/mt7988a-bananapi-bpi-r4-pro-8x-sd.dtb`     # ARM 7.x-aarch64-ARCH
`ext4load mmc 0:5 ${fdt_addr_r} /boot/dtbs/mediatek/mt7988a-bananapi-bpi-r4-pro-8x-sd-rtc.dtb` # Custom from OpenWRT

3. Set the Kernel command line
`setenv bootargs "console=ttyS0,115200 root=/dev/mmcblk0p5 rw rootwait"`
`setenv bootargs "console=ttyS0,115200 root=/dev/mmcblk0p5 rw rootwait earlycon=uart8250,mmio32,0x11000000"`

4. Boot the ARM64 kernel image
`booti ${kernel_addr_r} - ${fdt_addr_r}`

### Configuration
The OpenWRT U-boot does not support "sysboot".

If using initrd:
* `setenv boot_arch 'setenv kernel_addr_r 0x50000000; setenv fdt_addr_r 0x60000000; setenv ramdisk_addr_r 0x62000000; ext4load mmc 0:5 ${kernel_addr_r} /boot/Image; ext4load mmc 0:5 ${fdt_addr_r} /boot/dtbs/mediatek/mt7988a-bananapi-bpi-r4-pro-8x-sd.dtb; ext4load mmc 0:5 ${ramdisk_addr_r} /boot/uInitrd; setenv bootargs "console=ttyS0,115200 pci=rescan root=/dev/mmcblk0p5 rw rootwait earlycon=uart8250,mmio32,0x11000000"; booti ${kernel_addr_r} ${ramdisk_addr_r} ${fdt_addr_r}'`
* The NVMe modules are however loaded before the PCI bridge. The kernel command
  line "pci=rescan" scans the bus after the modules loaded. However, it rescans
  for all modules. If required to only load specific modules, use initramfs "hooks".
Else:
* `setenv boot_arch 'setenv kernel_addr_r 0x50000000; setenv fdt_addr_r 0x60000000; ext4load mmc 0:5 ${kernel_addr_r} /boot/Image; ext4load mmc 0:5 ${fdt_addr_r} /boot/dtbs/mediatek/mt7988a-bananapi-bpi-r4-pro-8x-sd.dtb; setenv bootargs "console=ttyS0,115200 root=/dev/mmcblk0p5 rw rootwait earlycon=uart8250,mmio32,0x11000000"; booti ${kernel_addr_r} - ${fdt_addr_r}'`

Test run:
* `run boot_arch # test that boot_arch works`

Permanently store the settings:
```
setenv bootcmd "run boot_arch"
setenv bootdelay 2
saveenv
```
## Arch Linux Arm
### Official version (Linux kernel 6.18.3-1-aarch64-ARCH updated to 7.0.3)
As if writing (2026-06) the mainline support for the board is still in progress
and is still not sufficient for the system to boot up. The working approach to
achieve full support for DTB, SystemD, NVMe and Ethernet ports was to compile
the official SINOVOIP [BPI-R4Pro-8X-BE14-MT76-OpenWRT (24.10-DSA-251229)](#BPI-R4Pro-8X-BE14-MT76-OpenWRT-(24.10-DSA-251229))
and use its DTB, firmware, Image, modules.

1. Mount the root partition `mount /dev/sd?5 /mnt`
2. Extract Arch Linux ARM distribution to mount point as root user and not as
`sudo` in order to preserve the extended attributes and ACL:
  * `tar -xvpf ArchLinuxARM-aarch64-latest.tar -C /mnt` or
  * `bsdtar -xpf ArchLinuxARM-aarch64-latest.tar -C /mnt` and
  * `sync`
3. `arch-chroot`
  * Setup the system and install necessary packages:
    * `pacman-key --init`
    * `pacman-key --populate archlinuxarm`
    * `pacman --disable-sandbox -Syy`
    * `pacman --disable-sandbox -Sy archlinux-keyring`
    * `pacman --disable-sandbox -Syu`
    * `pacman --disable-sandbox -S linux-firmware-mediatek linux-firmware-other libgpiod`
  * Recommended packages:
    * `pacman --disable-sandbox -S dtc ethtool libgpiod uboot-tools usbtools`
4. If pre-configuring the system:
   * [Basic system configuration](#basic-system-configuration)
   * [Initialize key ring](#initialize-key-ring)
   * [System update](#system-update)
   * Install necessary packages, for example to read manuals, compile, copy files, network.
   * Exit `arch-chroot`
5. If intending to install on the eMMC (8GB) or SPI NAND (256MB).
   * Copy `ArchLinuxARM-aarch64-latest.tar` or ensure that `rsync` is installed
   * Boot with SD-Card then mount local eMMC or SPI NAND:
     * [Partition](#partition) the eMMC, for example `mmcblk0`
     * Extract Arch Linux Arm to mounted root (step 2 above) or
     * Copy OS from SD to local eMMC `rsync -avxHAXhn --exclude='/mnt' / /mnt`
     * Remember to update PARTUUID for extlinux!
6. [BPI-R4Pro-8X-BE14-MT76-OpenWRT (24.10-DSA-251229)](#BPI-R4Pro-8X-BE14-MT76-OpenWRT-(24.10-DSA-251229))]
   * Copy the Image: `build_dir/target-aarch64_cortex-a53_musl/linux-mediatek_filogic/linux-6.6.93/arch/arm64/boot/Image /mnt/boot/`
   * Copy modules:
     * `cp build_dir/target-aarch64_cortex-a53_musl/linux-mediatek_filogic/packages/ipkg-aarch64_cortex-a53/*/lib/modules/6.6.93/* /mnt/lib/modules/6.6.93/`
     * `cp build_dir/target-aarch64_cortex-a53_musl/linux-mediatek_filogic/linux-6.6.93/modules.builtin /mnt/lib/modules/6.6.93/`
     * `cp build_dir/target-aarch64_cortex-a53_musl/linux-mediatek_filogic/linux-6.6.93/modules.order /mnt/lib/modules/6.6.93/`
   * Copy firmware:
     * `cp build_dir/target-aarch64_cortex-a53_musl/linux-firmware-20241110/mediatek /mnt/lib/firmware/`
   * Copy Aeonsemi AS21xxx module and firmware
     * `cp build_dir/target-aarch64_cortex-a53_musl/linux-mediatek_filogic/phy-as21xxx/ipkg-aarch64_cortex-a53/as21xxx-firmware/lib/firmware/as21x1x_fw.bin /mnt/lib/firmware/`
     * `cp build_dir/target-aarch64_cortex-a53_musl/linux-mediatek_filogic/phy-as21xxx/ipkg-aarch64_cortex-a53/kmod-phy-as21xxx/lib/modules/6.6.93/aeon_as21xxx.ko /mnt/lib/modules/6.6.93/`
   * Build module dependency map `depmod -a 6.6.93`
   * Load modules:
     * Test: `modprobe nvme`
     * Test: `modprobe aeon_as21xxx`
     * `echo "aeon_as21xxx" > /mnt/etc/modules-load.d/10-ethernet.conf`
     * `echo "nvme" > /mnt/etc/modules-load.d/20-nvme.conf`
     * `echo "nvme" > /mnt/etc/modules-load.d/15-usb.conf`
   * `arch-chroot`
     * "Mask" EFI mounting:
       * `systemctl mask efi.mount`
       * `systemctl mask efi.automount`
     * If intending to mount root on NVMe then initramfs/initrd is necessary:
       * Add NVMe modules `MODULES=(nvme nvme-core)`
       * `mkinitcpio -k 6.6.93 -g /boot/initramfs-linux.img`
       * Verify `lsinitcpio /boot/initramfs-linux.img | grep -i nvme`
       * The U-boot does not support initramfs. Create InitRD from InitRamFS:
       * `mkimage -A arm64 -O linux -T ramdisk -C none -n "Arch Linux ARM initramfs" -d /boot/initramfs-linux.img /boot/uInitrd`
     * Exit `arch-chroot`
7. `unmount /mnt`
8. The system should boot, with working NVMe and Ethernet.
   * User account and password: alarm
   * Root password: root
9. Full [system update](#system-update) to the latest Linux kernel but with risk
   that boot will fail or break NVMe or Ethernet.

## BPI-R4Pro-8X-BE14-MT76-OpenWRT (24.10-DSA-251229)
* [BPI-R4PRO-8X-OPENWRT-V24.10.0-Master-Devel](https://github.com/BPI-SINOVOIP/BPI-R4PRO-8X-OPENWRT-V24.10.0-Master-Devel)

### Build
Overview:
1. Do not follow the official documentation
   * `git pull` or `./scripts/feeds update -a` can introduce errors
2. Build toolchain
   * Need to patch cmake
   * Need to fix GCC errors
3. Compile firmware
4. Compile Image
5. Compile modules
6. Compile out-of-tree module and firmware
   * as21xxx

On Arch Linux with GCC version 16.1.1 2026-04-30:
* `pacman -S --needed base-devel git bzip2 gawk gettext grep libunistring unzip which python perl wget subversion rsync time`

When running code ensure as same user as owner of downloaded repository, for example
* `sudo -u nobody ... V=sc`
* `sudo -u nobody sh -c '...' # Requires "user" sudo permission for "su"`

1. Configure kernel
* `make menuconfig`
* Enable `devtmpfs`, necessary for SystemD
  * Global build settings / Kernel build options /
    * Enables devtmpfs support `CONFIG_DEVTMPFS=y`
    * Automatically mounts devtmpfs on /dev `CONFIG_DEVTMPFS_MOUNT=y`
* Enable NVMe support
  * Kernel modules / Block devices: kmod-nvme / M or *
  * Kernel modules / Hardware Monitoring Support / M or *
2. Update config: `make defconfig`
3. Build toolchain
   * Patch cmake
   * If running gnu++20 (GCC version 16), either
     * patch GCC errors or
     * fix them when they occur
   * `make toolchain/compile V=sc`
4. Build firmware: `make package/firmware/linux-firmware/compile V=sc`
5. Build image: `make target/linux/compile -j1 V=sc`
6. Build modules: `make package/kernel/linux/compile -j1 V=sc`
   * `build_dir/target-aarch64_cortex-a53_musl/linux-mediatek_filogic/packages/ipkg-aarch64_cortex-a53/`
7. Build out-of-tree firmware and modules: `make package/kernel/as21xxx/compile -j1 V=sc`

#### Patch CMake
Error:
```
FAILED: cmake
staging_dir/host/bin/g++ ...
/usr/bin/ld: cmake.o: in function `cmake::CreateGlobalGenerator(std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&, bool)':
cmake.cxx:(.text+0xcebd): undefined reference to `cmGlobalGhsMultiGenerator::cmGlobalGhsMultiGenerator(cmake*)'
/usr/bin/ld: cmake.o: in function `cmake::AppendGlobalGeneratorsDocumentation(std::vector<cmDocumentationEntry, std::allocator<cmDocumentationEntry> >&)':
cmake.cxx:(.text+0xde76): undefined reference to `cmGlobalGhsMultiGenerator::GetDocumentation()'
/usr/bin/ld: cmake.o: in function `cmGlobalGeneratorSimpleFactory<cmGlobalGhsMultiGenerator>::GetDocumentation() const':
cmake.cxx:(.text._ZNK30cmGlobalGeneratorSimpleFactoryI25cmGlobalGhsMultiGeneratorE16GetDocumentationEv[_ZNK30cmGlobalGeneratorSimpleFactoryI25cmGlobalGhsMultiGeneratorE16GetDocumentationEv]+0x17): undefined reference to `cmGlobalGhsMultiGenerator::GetDocumentation()'
/usr/bin/ld: cmake.o: in function `cmGlobalGeneratorSimpleFactory<cmGlobalGhsMultiGenerator>::CreateGlobalGenerator(std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&, bool, cmake*) const':
cmake.cxx:(.text._ZNK30cmGlobalGeneratorSimpleFactoryI25cmGlobalGhsMultiGeneratorE21CreateGlobalGeneratorERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEbP5cmake[_ZNK30cmGlobalGeneratorSimpleFactoryI25cmGlobalGhsMultiGeneratorE21CreateGlobalGeneratorERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEbP5cmake]+0xd6): undefined reference to `cmGlobalGhsMultiGenerator::cmGlobalGhsMultiGenerator(cmake*)'
collect2: error: ld returned 1 exit status
ninja: build stopped: subcommand failed.
```
Remedy:
`tools/cmake/patches/170-kitware-disable-devirtualization.patch`
```
--- a/Source/cmake.cxx
+++ b/Source/cmake.cxx
@@ -129,7 +129,7 @@
-#endif
 
 // NOTE: the __linux__ macro is predefined on Android host too, but
 // main CMakeLists.txt filters out this generator by host name.
-#if (defined(__linux__) && !defined(__ANDROID__)) || defined(_WIN32)
-#  include "cmGlobalGhsMultiGenerator.h"
-#endif
+#  if (defined(__linux__) && !defined(__ANDROID__)) || defined(_WIN32)
+#    include "cmGlobalGhsMultiGenerator.h"
+#  endif
+#endif

```
If access to the cmake.cxx source file, test that the patch works:
`patch --dry-run build_dir/host/cmake-3.30.5/Source/cmake.cxx -p1 < tools-cmake\ 170-kitware-disable-devirtualization.patch`

#### Fix GCC error
To cumbersome to create patches; fix when they appear:

* `error: no matching function for call to 'S2C(const char8_t)`:
  * Remedy: `sed -i 's/u8"/"/g' build_dir/toolchain-aarch64_cortex-a53_gcc-13.3.0_musl/gcc-13.3.0/libcody/*.cc build_dir/toolchain-aarch64_cortex-a53_gcc-13.3.0_musl/gcc-13.3.0/libcody/*.hh`

* "locale_facets.h" errors:
  * Remedy: `sed -i '1i #ifdef __cplusplus\n#include <locale>\n#include <memory>\n#include <string>\n#endif' build_dir/toolchain-aarch64_cortex-a53_gcc-13.3.0_musl/gcc-13.3.0/gcc/system.h`

#### Clean kernel compilation
1. Remove the kernel source tree and compiled objects
* `make target/linux/clean`

2. Remove the packaged .ipk kernel modules and their staging files
* `make package/kernel/linux/clean`

The toolchain, host tools, and non‑kernel packages should remain.

### Error
```
depmod -a 6.6.93
depmod: WARNING: could not open modules.order at /lib/modules/6.6.93: No such file or directory
depmod: ERROR: Invalid modules.builtin line: 8250.ko

depmod: ERROR: Invalid modules.builtin line: 8250_base.ko

depmod: ERROR: Invalid modules.builtin line: 8250_fsl.ko

depmod: ERROR: Invalid modules.builtin line: 8250_mtk.ko

depmod: ERROR: Invalid modules.builtin line: 8250_of.ko

depmod: ERROR: Invalid modules.builtin line: 8021q.ko
```
Remedy:
* `cp build_dir/target-aarch64_cortex-a53_musl/linux-mediatek_filogic/linux-6.6.93/modules.builtin /mnt/lib/modules/6.6.93/`
* `cp build_dir/target-aarch64_cortex-a53_musl/linux-mediatek_filogic/linux-6.6.93/modules.order /mnt/lib/modules/6.6.93/`

# Network

| RJ45 | Interface Name | Description                | `Property=OF_FULLNAME=`
| ---- | -------------- | -------------------------- | -----------------
| -    | eth0           | Internal link to MT7530.   | `/soc/ethernet@15100000/mac@0`
| -    | mxl_lan4@eth2  | None                       | Disabled in DTB
| -    | eth2           | Internal link to MxL86252C | `/soc/ethernet@15100000/mac@2`
| -    | lan3@eth0      | Internal 1G SWITCH         | `/soc/switch@15020000/ports/port@3`
| 1    | mxl_lan0@eth2  | 2.5G LAN RJ45              | `/soc/ethernet@15100000/mdio-bus/switch@16/ports/port@0`
| 2    | mxl_lan1@eth2  | 2.5G LAN RJ45              | `/soc/ethernet@15100000/mdio-bus/switch@16/ports/port@1`
| 3    | mxl_lan2@eth2  | 2.5G LAN RJ45              | `/soc/ethernet@15100000/mdio-bus/switch@16/ports/port@2`
| 4    | mxl_lan3@eth2  | 2.5G LAN RJ45              | `/soc/ethernet@15100000/mdio-bus/switch@16/ports/port@3`
| 5    | lan0@eth0      | 1G User Port               | `/soc/switch@15020000/ports/port@0`
| 6    | mxl_lan5@eth2  | 10G LAN RJ45               | `/soc/ethernet@15100000/mdio-bus/switch@16/ports/port@6`
| 7    | eth1           | 10G WAN RJ45               | `soc/ethernet@15100000/mac@1`

Query property name:
* `udevadm info -q property -p /sys/class/net/<interface>`

Basic template:
```
# /etc/systemd/network/20-lanN.link
[Match]
Property=OF_FULLNAME=...

[Link]
Name=lanN
Description=...
MACAddressPolicy=random
```

# UART
An ordinary USB-C cable should suffice:
* [\[BPI-R4 Pro\]USB TypC Debug Console connector](https://forum.banana-pi.org/t/bpi-r4-pro-usb-typc-debug-console-connector/26204/6)
* `picocom -b 115200 /dev/ttyACM0`

