# CUPS (Common Unix Printing System)
| distribution | package | init system | init
| ------------ | ------- | ----------- | ----
| Arch Linux | [cups](https://www.archlinux.org/packages/extra/x86_64/cups/) | systemd | `systemctl start org.cups.cupsd.service`

## source
* [CUPS documentation](https://www.cups.org/documentation.html)

## configure printer

### driver
1. Locate the latest driver PPD file.
2. Copy the PPD file `$ cp device.ppd /usr/share/cups/model/`.

### web interface
1. Enter location `http://localhost:631`.
2. Find and add printer.
   * When prompted for login, try the credentials for `root`.

### CLI
| command | example | comment
| ------- | ------- | -------
| print | `lp -d <PRINTER NAME> <FILE>` | `lp` and `lpr` are equivalent; they exist because of legacy and compatibility support. [lp vs lpr. What to use in case of CUPS and what historical difference?](https://superuser.com/questions/546472/lp-vs-lpr-what-to-use-in-case-of-cups-and-what-historical-difference)
| printer, add | `# lpadmin -p <PRINTER NAME> -D "<PRINTER DESCRIPTION>" -L "<PRINTER LOCATION>" -m "<PRINTER MODEL>• " -P <PRINTER PPD FILE> -v <PRINTER URI> -o printer-is-shared=false -E` | • `-p` printer name, for example, `glp3000`.<br/>• `-D` printer description, for example, `Generic Lazer Printer 3000`.<br/>• `-L` printer location description, for example, `The Room`.<br/>• `-m` printer model, for example, `Generic LP Series` or the PPD file name `generic_lp3000.ppd`. List modules `lpinfo -m`.<br/>• `-P` printer PPD file, for example, `/usr/share/cups/model/generic_lp3000.ppd`. CUPS uses a modified version of `/usr/share/cups/model/generic_lp3000.ppd` stored at `/etc/cups/ppd/sslc460fw.ppd`.<br/>• `-v` [printer URI](https://www.cups.org/doc/admin.html#DEVICES), for example, `ipp://192.168.0.109/ipp/printer` or `socket://192.168.0.109/`.<br/>• `-E` Enable printer. When specified before the `-d`, `-p`, or `-x` options, the `-E` option forces encryption when connecting to the server.<br/>• `-o printer-is-shared=false` default is true.<br/>• Restart CUPS.
| printer, declare default | `lpadmin -d 'glp3000'`
| printer, delete | 1. `# lpoptions -x <PRINTER NAME>` remove printer options.<br/>2. `# cupsreject <PRINTER NAME>` prevent any new requests from entering the printer's queue before removing the printer.<br/>3. `# cupsdisable <PRINTER NAME>` stop the printer.<br/>4. `# lpadmin -x <PRINTER NAME>` delete the printer.<br/>5. `$ lpstat -p <PRINTER NAME> -l` verify that printer is removed.
| printer, enable | 1. `# cupsaccept printer-name`<br/>2. `# cupsenable printer-name` | If `-E` was not provided when the printer was added `lpadmin`.
| printer options, current | `# lpoptions -l -d <PRINTER NAME>`
| printer options, change | `lpoptions <PRINTER NAME> -o <OPTION>=<VALUE> -o ColorMode=False -o Quality=Normal -o PageSize=A4`
| printer, status | `lpstat -p <PRINTER NAME> -l` -> `printer <PRINTER NAME> is idle.  enabled since Sat 30 Dec 2017 11:43:57 PM UTC` | • `-a` Shows the accepting state of printer queues. If no printers are specified then all printers are listed.<br/>• `-e` Shows all available destinations on the local network.<br/>• `-l` Shows a long listing of printers, classes, or jobs.<br/>• `-o [destination(s)]` Shows the jobs queued on the specified destinations. If no destinations are specified all jobs are shown.<br/>• `-p` Shows the printers and whether they are enabled for printing. If no printers are specified then all printers are listed.<br/>• `-r` Shows whether the CUPS server is running.<br/>• `-s` Shows a status summary, including the default destination, a list of classes and their member printers, and a list of printers and their associated devices. This is equivalent to using the -d, -c, and -v options.<br/>• `-t` Shows all status information. This is equivalent to using the `-r`, `-d`, `-c`, `-v`, `-a`, `-p`, and `-o` options.<br/>• `-u [user(s)]` Shows a list of print jobs queued by the specified users. If no users are specified, lists the jobs queued by the current user.<br/>• `-v [printer(s)]` Shows the printers and what device they are attached to. If no printers are specified then all printers are listed.<br/>
| printer, status | `lpc status`
| queue, list for all printers | `lpq -a`
| queue, list for specific printer | `lpq -P <PRINTER NAME>`
| queue, remove all jobs | `lprm -` | (Did not work.)
| queue, remove last job | `lprm`  | (Did not work.)
| queue, remove job | `lprm <JOB NUMBER>`

# troubleshooting
| error | remedy 
| ----- | ------
| `CUPS "No viable font found"` | Install a viable font, for example, `ttf-dejavu`.
| `File "/usr/lib/cups/filter/rastertospl" not available: No such file or directory` | Install from `<DEVICE DRIVER DIRECTORY>/rastertospl /usr/lib/cups/filter/`.
| `Unable to execute gs program: No such file or directory` | Install `ghostscript`.
