Errors that for the moment cannot be categorized to a specific article.

| error | cause | consequence | remedy
| ----- | ----- | ----------- | ------
| Application using `Qt5` is missing icons. | | | Install `qt5ct` and before running the application `export QT_QPA_PLATFORMTHEME=qt5ct`. Run qt5ct to customize style.
| `ACPI Error: Needed type [Reference], found [Integer] ffff909a64f14048 (20170531/exresop-103)`<br/>`ACPI Exception: AE_AML_OPERAND_TYPE, While resolving operands for [OpcodeName unavailable] (20170531/dswexec-461)`<br/>`ACPI Error: Method parse/execution failed \_PR.CPU0._PDC, AE_AML_OPERAND_TYPE (20170531/psparse-550)`<br/> | outdated `BIOS`, incompatibility issue | | **(1)** update BIOS  **(2)** adjust kernel parameters; `acpi=off` may have unintended consequences, for example `ASUS u500vz ch08m` the keyboard ceased to function.
| `Cannot switch tty (ctrl+alt+f[1-6])` | | | Ensure user `root` has permission `755` on root `/`.
| `EXT4-fs (sdc4): Delayed block allocation failed for inode 47189317 at logical offset 1132 with max blocks 4 with error 121`<br/>`EXT4-fs (sdc4): This should not happen!! Data will be lost` | | "This message means that data in memory will not be written to disk; we do not consider that grave unless the failure is silent." [Ben Hutchings, email reply to Gilberto Segundo (Sat, 02 Oct 2010 00:05:32 +0100)](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=597226#20) | The corrupted `inode` is each time `/var/log/journal/fcf64750dde34b52afe85358b303af52/system.journal` and `smartctl` (Extended/long test) reports no errors: `find / -inum <INODE> -print` and delete file.
| `org.freedesktop.DBus.Error.ServiceUnknown` | | | Ensure user `root` has permission `755` on root `/`.
| `sudo: can't open /etc/sudoers: Permission denied sudo: no valid sudoers sources found, quitting` | | | Ensure user `root` has permission `755` on root `/`.
| `The name org.kde.kuiserver was not provided by any .service files` | | | Ensure user `root` has permission `755` on root `/`.
