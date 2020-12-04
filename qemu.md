# Qemu
* If in headless mode, to exit the VM instance press `Ctrl+A` and release `A`
but still holding `Ctrl`, then press `C`. A prompt should appear `(qemu)` in to
which the command `quit` ends the VM instance.

## Disk image
Create (`create`) a file in raw format (`-f`) and 4096 GB in size `$ qemu-img create -f raw <file> 4G`.

Show information about the image `qemu-img info <file>` e.o.

    file format: raw
    virtual size: 10 GiB (10737418240 bytes)
    disk size: 4 KiB

## IOMMU (Input–output Memory Management Unit)
Enable IOMMU in the Linux kernel:

* AMD `amd_iommu=on`
* Intel `intel_iommu=on`

Prevent devices which cannot be passed through `iommu=pt`.

## UEFI support

* [OVMF for virtual machines](https://wiki.archlinux.org/index.php/Unified_Extensible_Firmware_Interface#OVMF_for_virtual_machines)

* Arch Linux `pacman -S edk2-ovmf`
* Copy the non-volatile variable store `$ cp /usr/share/edk2-ovmf/x64/OVMF_VARS.fd OVMF_VARS.local.fd`.
* The ownership of `OVMF_VARS` has to be the same as the user who will execute the Qemu instance referencing the `OVMF_VARS`.
* Add to qemu arguments `-drive if=pflash,format=raw,readonly,file=/usr/share/edk2-ovmf/x64/OVMF_CODE.fd -drive if=pflash,format=raw,file=OVMF_VARS.local.fd`

## Example

### Headless instance daemonized for remote connection
With [UEFI support](#UEFI-support).

    qemu-system-x86_64 -boot order=d -name EXAMPLE \
      -enable-kvm -m 2G -cpu host -k sv \
      -daemonize \
      -drive if=pflash,format=raw,readonly,file=/usr/share/edk2-ovmf/x64/OVMF_CODE.fd \
      -drive if=pflash,format=raw,file=~/vm/OVMF_VARS.local.fd \
      -vnc :1 \
      -cdrom /obj/distro/release/2020.10.01-x86_64.iso \
      -drive file=~/vm/example.qemu.raw,format=raw,index=0,media=disk

THe [SSH](ssh) connection:

    ssh -vvx -p <SSH PORT>49999 \
      -i ~/.ssh/prv/user@host.domain \
      <SERVER IP>user@192.168.1.101 -L <SSH PORT>49999:localhost:<VNC PORT>5901

The [VNC](vnc) connection:

    /usr/bin/sh -c 'vncviewer -SecurityTypes None -AcceptClipboard -SetPrimary \
      -SendClipboard -SendPrimary -FullColor -PreferredEncoding Tight \
      -QualityLevel 9 -CompressLevel 9 -DotWhenNoCursor localhost::<SSH PORT>49999'
  

