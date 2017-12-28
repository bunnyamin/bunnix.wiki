# partition 
## gdisk
### multiboot
For a [Hybrid UEFI GPT + BIOS GPT/MBR boot](https://wiki.archlinux.org/index.php/Multiboot_USB_drive#Hybrid_UEFI_GPT_.2B_BIOS_GPT.2FMBR_boot), partitions 1-3 are required as minimum.

| number | start (sector) | end (sector) | size | file system | name | flags | comment
| ------ | ----- | --- | ---- | ---------- | ---- | ---- | -------
| 1. | 2048 | 4095 | 1MiB | EF02 | mbr | bios_grub | The boot flag on the protective `MBR` partition might not be enough.
| 2. | 4096 | 1052671 | 512MiB | EF00 | esp | boot, esp
| 3. | 1052672 | 9441279 | 4GiB | [swap] | swap |
| 4. | 9441280 | ... | 2GiB | ext4 | data |

    # As root, start the gdisk prompt.
    gdisk /dev/sdX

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

Install [GRUB](grub) [EFI](grub#efi) and [MBR](grub#mbr).

## GNU parted
