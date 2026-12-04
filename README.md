# Monarchy — Imperial Brazil

A dark theme for [Omarchy](https://omarchy.org) with a palette drawn from historical paintings of the Empire of Brazil
(Victor Meirelles, Pedro Américo, Debret and others), shipping 16 wallpapers. Artwork credits are in [CREDITS.md](CREDITS.md).

![preview](preview.png)

## Installation

```bash
omarchy theme install https://github.com/Tavaressan/omarchy-monarchy-theme
omarchy theme set Monarchy
```

## Wallpapers

Shown cropped to 16:9, the way they fill the screen. Cycle through them with `omarchy theme bg next`.

| | | | |
|:---:|:---:|:---:|:---:|
| ![01](docs/wallpapers/01-independencia-ou-morte.webp)<br>**01** · *Independence or Death* | ![02](docs/wallpapers/02-questao-christie.webp)<br>**02** · *The Christie Affair* (study) | ![03](docs/wallpapers/03-guararapes.webp)<br>**03** · *Battle of Guararapes* (study) | ![04](docs/wallpapers/04-passagem-de-humaita.webp)<br>**04** · *Passage of Humaitá* (study) |
| ![05](docs/wallpapers/05-pintura-5.webp)<br>**05** · Rescue of the *Ocean Monarch* | ![06](docs/wallpapers/06-pintura-6.webp)<br>**06** · *Urban Landscape* | ![07](docs/wallpapers/07-pintura-7.webp)<br>**07** · *Imperial Palace of Petrópolis* | ![08](docs/wallpapers/08-pintura-8.webp)<br>**08** · *View of Salvador* |
| ![09](docs/wallpapers/09-pintura-9.webp)<br>**09** · *Paulo Afonso Falls* | ![10](docs/wallpapers/10-pintura-10.webp)<br>**10** · *Avenue of Palms* | ![11](docs/wallpapers/11-pintura-11.webp)<br>**11** · *Review of the Troops at Praia Grande* | ![12](docs/wallpapers/12-sagracao-de-dom-pedro-ii.webp)<br>**12** · *Consecration of Pedro II* (study) |
| ![13](docs/wallpapers/13-batalha-do-riachuelo.webp)<br>**13** · *Battle of Riachuelo* | ![14](docs/wallpapers/14-debret-alegoria-imperial.webp)<br>**14** · Imperial allegory (Debret) | ![15](docs/wallpapers/15-cerimonia-imperial.webp)<br>**15** · Imperial ceremony | ![16](docs/wallpapers/16-primeira-missa-no-brasil.webp)<br>**16** · *The First Mass in Brazil* |

## Optional extras

Omarchy does not apply a screensaver or wallpaper rotation per theme, so these two extras are installed
separately, with a script:

```bash
cd ~/.config/omarchy/themes/monarchy
bash install-extras.sh                  # install both
bash install-extras.sh --screensaver    # screensaver only
bash install-extras.sh --rotate         # wallpaper rotation only
bash install-extras.sh --uninstall      # undo (combine with --screensaver or --rotate)
```

### Screensaver
Copies `screensaver.txt` (ASCII art of the imperial coat of arms) to `~/.config/omarchy/branding/screensaver.txt`.
If your current screensaver is different, it is saved as `screensaver.txt.bak-antes-monarchy`.
Test it with `SUPER + CTRL + S`. To go back to the default: `bash install-extras.sh --uninstall --screensaver`.

### Wallpaper rotation
Creates a systemd user timer (`monarchy-bg-rotate.timer`) that runs `omarchy-theme-bg-next`
every 15 minutes, **only while Monarchy is the active theme**.
To change the interval, edit `OnUnitActiveSec` in `~/.config/systemd/user/monarchy-bg-rotate.timer`
and run `systemctl --user daemon-reload && systemctl --user restart monarchy-bg-rotate.timer`.

Wallpapers rotate in alphabetical order (01, 02, …, 16) and wrap around at the end of the list.
To switch manually: `omarchy theme bg next`.

## Contents

| File | Purpose |
|---|---|
| `colors.toml` | Theme palette |
| `backgrounds/` | 16 wallpapers (credits in `CREDITS.md`) |
| `CREDITS.md` | Author and source of each artwork |
| `icons.theme` | Icon theme (Yaru-warty-brown) |
| `screensaver.txt` | Screensaver (extra) |
| `extras/` | systemd units for wallpaper rotation (extra) |
| `install-extras.sh` | Extras installer |
| `docs/wallpapers/` | Wallpaper thumbnails for this README |
