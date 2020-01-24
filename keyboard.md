# load keymap
## loadkeys
`# loadkeys <keymap>`
* `keymap = usr/share/kbd/keymaps/<isa>/<layout>/*[.map.gz]`
* Available keymaps `localectl list-keymaps`

Example
* `isa = <amiga, atari, i386, mac, ppc, sun>`
* `i386/layout = <azerty, bepo, carpalx, colemak, dvorak, fgGIod, olpc, qwerty, qwertz>`
* `i386/qwerty = <... sv-latin1 ...>`

## Xorg
Temporarily set the keyboard layout for the current X session.
* `setxkbmap [-model xkb_model] [-layout xkb_layout] [-variant xkb_variant] [-option xkb_options]`

Permanently set the keyboard layout
* [systemd localectl](systemd#localectl)

### layout
* `ISO 3166-1 alpha-2 code`
* Available layouts `localectl list-x11-keymap-layouts`
* The source file `/usr/share/X11/xkb/rules/evdev.xml/xkbConfigRegistry/layoutList/layout[0-]/configItem/name`, e.g.,
  * `us`, `af`, `ara`, `al`, `am`, `at`, `au`, `az`, `by`, `be`, `bd`, `in`, `ba`, `br`, `bg`, `dz`, `ma`, `cm`, `mm`, `ca`, `cd`, `cn`, `hr`, `cz`, `dk`, `nl`, `bt`, `ee`, `ir`, `iq`, `fo`, `fi`, `fr`, `gh`, `gn`, `ge`, `de`, `gr`, `hu`, `is`, `il`, `it`, `jp`, `kg`, `kh`, `kz`, `la`, `latam`, `lt`, `lv`, `mao`, `me`, `mk`, `mt`, `mn`, `no`, `pl`, `pt`, `ro`, `ru`, `rs`, `si`, `sk`, `es`, `se`, `ch`, `sy`, `tj`, `lk`, `th`, `tr`, `tw`, `ua`, `gb`, `uz`, `vn`, `kr`, `nec_vndr/jp`, `ie`, `pk`, `mv`, `za`, `epo`, `np`, `ng`, `et`, `sn`, `brai`, `tm`, `ml`, `tz`, `tg`, `ke`, `bw`, `ph`, `md`, `id`, `my`.

### models
* Available models `localectl list-x11-keymap-models`