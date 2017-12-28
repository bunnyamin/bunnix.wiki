# partition

After partition:
* Install [GRUB](grub) [EFI](grub#efi) and [MBR](grub#mbr), and [grub-mkconfig](grub#grub-mkconfig).
* [Format](#format) and add a label to the filesystem for partition:
  * (2) ESP filesystem as FAT32,
  * (3) swap,
  * (4) any additional partitions.
* Partition (1) `MBR`/`BIOS` should not be formatted. The partition can therefore not be assigned a label because the file system is unformatted.

## format
Make sure mounted devices are unmounted.

| command | example
| ------- | -------
| fat32   | `mkfs.msdos -F 32 /dev/<DEVICE>`
| fat32 label | `dosfslabel /dev/<DEVICE> <NAME>`
| swap | `mkswap /dev/<DEVICE>`
| swap label | `swaplabel -L <NAME> /dev/<DEVICE>`
| swap "mount" | `swapon`
| swap "umount" | `swapoff`
| ext4 | `mkfs.ext4 /dev/<DEVICE>`
| ext4 label | `e2label /dev/sd_4 <NAME>`

## multiboot
| number | start (sector) | end (sector) | size | file system (gdisk / parted) | name | flags (parted) | comment
| ------ | ----- | --- | ---- | ---------- | ---- | ---- | -------
| 1. | 2048 | 4095 | 1MiB | EF02 BIOS boot partition / unformatted | bios | bios_grub | The BIOS boot partition. Used by GRUB to store the boot code. Only switching on the boot flag on the protective `MBR` partition might not be enough.
| 2. | 4096 | 1052671 | 512MiB | EF00 EFI System / fat32 | esp | boot, esp
| 3. | 1052672 | 9441279 | 4GiB | 8200 Linux swap / linux-swap(v1) | swap |
| 4. | 9441280 | ... | 2GiB | ext4 | data |

### gdisk
For a [Hybrid UEFI GPT + BIOS GPT/MBR boot](https://wiki.archlinux.org/index.php/Multiboot_USB_drive#Hybrid_UEFI_GPT_.2B_BIOS_GPT.2FMBR_boot), partitions 1-3 are required as minimum.

    # As root, start the gdisk prompt.
    gdisk /dev/<DEVICE>

    # Enter "recovery and transformation options (experts only)".
    Command (? for help): r

    # "make hybrid MBR" to begin an interactive session.
    Recovery/transformation command (? for help): h

    Type from one to three GPT partition numbers, separated by spaces,
    to be added to the hybrid MBR, in sequence: 1 2 3 4 ...

    Place EFI GPT (0xEE) partition first in MBR (good for GRUB)? (Y/N): N
    Creating entry for GPT partition #1 (MBR partition #1)

    # Accept the default.
    Enter an MBR hex code (default EF):     
    
    Set the bootable flag? (Y/N): N

    Creating entry for GPT partition #2 (MBR partition #2)

    # Accept the default.
    Enter an MBR hex code (default EF): 

    Set the bootable flag? (Y/N): N

    Creating entry for GPT partition #3 (MBR partition #3)

    # Accept the default.
    Enter an MBR hex code (default 82): 
    Set the bootable flag? (Y/N): Y

    # Enter "extra functionality (experts only)".
    Recovery/transformation command (? for help): x

    # "recompute CHS values in protective/hybrid MBR".
    Expert command (? for help): h

    # "write table to disk and exit"
    Expert command (? for help): w

    Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING PARTITIONS!!
    Do you want to proceed? (Y/N): Y

    # Re-enter
    gdisk /dev/<DEVICE>
    # "change a partition's name"
    # NOTE "name" is not the same as "label".
    Command (? for help): c

### GNU parted

    # As root, start the gdisk prompt.
    gdisk /dev/<DEVICE>

    # Use the command "print" to inquire about device information.
    (parted) print

    # Set the default unit size.
    (parted) unit mib

    # Create a new disklabel (partition table).
    (parted) mklabel gpt

    # Create a new partition.
    # A value in percent (%) is calculated from the beginning of the device not "start".
    (parted) mkpart <primary, extended, logical> <ext2, fat16, fat32, hfs, hfs+, hfsx, linux-swap, NTFS, reiserfs, ufs, btrfs> <0> <0>

    # Remove partition.
    (parted) rm <PARTITION NUMBER REFERENCE>

    # Flag
    (parted) set <PARTITION NUMBER REFERENCE> <FLAG> <BOOL>

    # Name
    # NOTE "name" is not the same as "label".