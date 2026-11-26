# batman

A colourless terminal palette. Black background, `#a0a0a0` text, and sixteen distinct grays instead of the four or five that monochrome themes usually reuse, so directories, errors, comments and emphasis stay apart without any hue.

![batman](preview.png)

| Slot | Colour | Usually means |
| --- | --- | --- |
| 0 | `#000000` | background, black |
| 1 | `#505050` | errors (dim) |
| 2 | `#686868` | success |
| 3 | `#808080` | warnings |
| 4 | `#585858` | directories (dim) |
| 5 | `#707070` | magenta slot |
| 6 | `#888888` | cyan slot |
| 7 | `#a0a0a0` | foreground |
| 8 | `#383838` | comments, autosuggestions |
| 9 | `#787878` | errors |
| 10 | `#909090` | success (bright) |
| 11 | `#b0b0b0` | warnings (bright) |
| 12 | `#989898` | directories |
| 13 | `#a8a8a8` | magenta slot (bright) |
| 14 | `#c0c0c0` | cyan slot (bright) |
| 15 | `#e0e0e0` | headings, bold |

Bold text is `#e0e0e0`, underline `#c0c0c0`, italic `#b0b0b0` (urxvt).

## Use

- **urxvt, xterm and other Xresources terminals:** merge `batman.Xresources` into `~/.Xresources`, then `xrdb -load ~/.Xresources`. urxvtd caches resources for its lifetime, so run `./live` to recolour the terminals that are already open.
- **dwm:** copy `dwm.h` over the colour block in `config.h`. The selected tag and dmenu selection use `#e0e0e0`, the focused border `#a0a0a0`.

Used in [dwm](https://github.com/bedeaf/dwm), [ppwm](https://github.com/bedeaf/ppwm) and [void-config](https://github.com/bedeaf/void-config).

## License

MIT
