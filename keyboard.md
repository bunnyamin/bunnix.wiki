# load keymap
* [systemd localectl](systemd#localectl)

## loadkeys
`# loadkeys <keymap>`
* `keymap = usr/share/kbd/keymaps/<isa>/<layout>/*[.map.gz]`

Example
* `isa = <amiga, atari, i386, mac, ppc, sun>`
* `i386/layout = <azerty, bepo, carpalx, colemak, dvorak, fgGIod, olpc, qwerty, qwertz>`
* `i386/qwerty = <... sv-latin1 ...>`

## Xorg
Temporarily sets the keyboard layout for the current X session.
* `setxkbmap [-model xkb_model] [-layout xkb_layout] [-variant xkb_variant] [-option xkb_options]`
