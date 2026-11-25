<div align="center">

# Omarchy wallpapers

All 0 wallpapers from the 0 [Omarchy](https://github.com/omacom/omarchy) themes, in one folder per theme, and their 0 intro animations.

</div>

## Download

```sh
git clone https://github.com/Mr-Sunglasses/omarchy-wallpapers
```

Just one theme:

```sh
git clone --filter=blob:none --sparse https://github.com/Mr-Sunglasses/omarchy-wallpapers
cd omarchy-wallpapers && git sparse-checkout set tokyo-night
```

## Use them on a Mac

- **Easiest:** [oms](https://github.com/Mr-Sunglasses/oms) picks a theme's wallpaper (and terminal colors) for you and sets it on every desktop.
- **System Settings:** go to **Wallpaper → Add Folder…**, choose a theme folder, then click a picture. Pick **Auto-Rotate** to cycle through it.
- **Terminal:** `./wallpaper.sh tokyo-night` sets the next Tokyo Night wallpaper. Run `./wallpaper.sh` to list themes.

## Intros

Some wallpapers come with a short animation that plays into them, in the theme's `intros` folder with the same name (`nord/intros/0-black-moon.mp4` ends on `nord/0-black-moon.jpg`). In Omarchy they play when you switch to that wallpaper; [oms](https://github.com/Mr-Sunglasses/oms) lists them as `▶ intro` wallpapers that play once and then rest on the picture.

## Wallpapers


## Contributing

This repo copies Omarchy's wallpapers automatically every day, so please don't add or change pictures here. To suggest a wallpaper, contribute it to [Omarchy](https://github.com/omacom/omarchy) and it will show up here after the next sync.

The sync is [`sync.py`](sync.py), run daily by a [GitHub Action](.github/workflows/sync.yml). It also converts Omarchy's WebP files to JPEG or PNG so they open anywhere, copies the intro animations as they are, and keeps a small preview of each wallpaper in `.previews/`. Last synced from Omarchy commit `81f25a5`.

## Credits

The wallpapers come from [Omarchy](https://github.com/omacom/omarchy) and the artists who made them. All credit goes to them. [MIT License](LICENSE).
