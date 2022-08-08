# Load keymap
## Load keys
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

### Layout
* `ISO 3166-1 alpha-2 code`
* Available layouts `localectl list-x11-keymap-layouts`
* The source file `/usr/share/X11/xkb/rules/evdev.xml/xkbConfigRegistry/layoutList/layout[0-]/configItem/name`.

### Models
* Available models `localectl list-x11-keymap-models`

