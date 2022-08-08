# Device
| Command | Example | Comment
| ------- | ------- | -------
| List all graphic cards | `$ ls -l /sys/class/drm` |
| List graphic PCI devices | `$ lspci -knnmm \| grep -E "(VGA\|3D)"` -> `05:00.0 "VGA compatible controller [0300]" "ASPEED Technology, Inc. [1a03]" "ASPEED Graphics Family [2000]" -r30 "ASUSTeK Computer Inc. [1043]" "ASPEED Graphics Family [85f9]"` | `-k` Show kernel drivers handling each device.<br/>`-nn` Show both textual and numeric ID's (names & numbers).<br/>`-mm` Produce machine-readable output (single -m for an obsolete format).<br/>`-i` `--ignore-case` ignore case distinctions.<br/>`-E` `--extended-regexp` `PATTERN` is an extended regular expression (`ERE`). Note the difference between the format from `lspci` for `PCI` (`00:00.0`) and the format in `xorg.conf` (`00:00:0`).

# NVIDIA
* [NVIDIA chip code names and corresponding official GeForce number](https://nouveau.freedesktop.org/wiki/CodeNames/)

| Family | Code name | Official name | Driver | VDPAU | Tested
| ------ | --------- | ----------- | ------ | ----- | ------
| NVE0 family (Kepler) | NVE7 (GK107) | GeForce 650M | `extra/nvidia 387.22-4` | `extra/libvdpau 1.1.1-2` | `4.13.11-1-ARCH`
| NVE0 family (Kepler) | NVE7 (GK107) | GeForce 650M | `extra/nvidia 375.20-3` | `extra/libvdpau 1.1.1-2` | `4.8.12-3-ARCH`
| NVE0 family (Kepler) | NVE7 (GK107) | GeForce 650M | `eextra/nvidia 375.10-1` | `extra/libvdpau 1.1.1-2`  | `4.8.11-1-ARCH`

