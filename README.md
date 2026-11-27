# akiyama-mizuki-rice 🎀

My pink, Project SEKAI-inspired desktop setup on Fedora, built around the
[niri](https://github.com/YaLTeR/niri) scrollable-tiling Wayland compositor
and the [Noctalia](https://github.com/noctalia-dev/noctalia) shell.

<!-- Add a screenshot at assets/screenshot.png, then remove this line and the closing arrow:
![Desktop screenshot](assets/screenshot.png)
-->

<p align="center">
  <img src="assets/main-desktop.png" width="49%">
  <img src="assets/noctalia-card.png" width="49%">
</p>

## What's inside

| Path | What it is |
| --- | --- |
| `.config/niri/config.kdl` | niri config (outputs, per-monitor wallpapers via swaybg) |
| `.config/noctalia/config.toml` | Noctalia config (panel shadows off, custom launcher logo) |
| `.config/alacritty/alacritty.toml` | Alacritty terminal config |
| `assets/fedora-white.png` | White Fedora logo, tinted pink by Noctalia |

## Setup I use

- Fedora 44
- niri 26.04
- Noctalia v5.4.1
- swaybg for a different wallpaper on each screen
- Alacritty

## Install

Back up your current configs first, then copy mine in:

```bash
git clone https://github.com/nerdrash/akiyama-mizuki-rice
cd akiyama-mizuki-rice

mkdir -p ~/rice-backup
cp -r ~/.config/niri ~/.config/noctalia ~/.config/alacritty ~/rice-backup/ 2>/dev/null

mkdir -p ~/.config/niri ~/.config/noctalia ~/.config/alacritty ~/Pictures/Icons
cp .config/niri/config.kdl ~/.config/niri/
cp .config/noctalia/config.toml ~/.config/noctalia/
cp .config/alacritty/alacritty.toml ~/.config/alacritty/
cp assets/fedora-white.png ~/Pictures/Icons/

niri validate
```

Install the extras if you don't have them: `sudo dnf install swaybg alacritty`

## Things you need to change

- **Username in paths.** The configs use `/home/nerdrash/...`. Replace it with your own home folder.
- **Monitor names.** I use `eDP-1` (laptop) and `HDMI-A-1` (TV). Run `niri msg outputs` to see yours.
- **Wallpapers.** They are not included, since the artwork belongs to its artists. Put your own images in a folder and update the `swaybg` line in `.config/niri/config.kdl`.
- **Launcher logo.** `custom_image` in the Noctalia config points to `~/Pictures/Icons/fedora-white.png`.

## Notes

- The Fedora logo on the bar is a white PNG that Noctalia tints with the theme's `primary` color, so it matches the active workspace pill.
- Noctalia's panel shadow is turned off in the config.

## Credits

Fedora logo from [Simple Icons](https://simpleicons.org). Project SEKAI characters belong to Sega / Colorful Palette / Crypton.
