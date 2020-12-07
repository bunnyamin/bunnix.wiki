# boot mode
## UEFI
The boot mode is UEFI if the directory exists: `/sys/firmware/efi/efivars`.

### Boot manager
The boot index is represented as hex.

* Display current boot order `# efibootmgr`, o.e. `0001 0002 0003 0004`.
* Change boot order (`-o`), e.g. `# efibootmgr -o 0004,0003,0002,0001`.
* An active (`-a`) boot entry is marked with an asterisk. Deactivare (`-A`) it
  with `efibootmgr -b <boot hex> -A`.
* Delete (`-B`) a boot entry (`-b`) e.g. `# efibootmgr -b 0000 -B`.


| error | cause | consequence | remedy
| ----- | ----- | ----------- | ------
| `No bootable device found` | The `UUID` of the boot entry could be wrong. | | 
| Could not load `/boot` partition. | Arguments missing for `/boot` entry in [fstab](fstab). | Boot failure. | Add options in [fstab](fstab).

