# Thor Neon Space

A deep-space, neon-pink theme for [Cocoon](https://cocoon-shell.com), made for the AYN Thor's two screens.

![The theme on both screens: a folder's hero on the top screen, folder tiles on the bottom screen](docs/showcase.png)

## What's in it

- **Colours:** an OLED-dark scheme in deep purple, with neon pink and violet accents and a cyan-to-pink selection glow.
- **Two wallpapers:** one for the top screen (1920×1080) and one for the bottom screen (1240×1080).
- **Folder art** (icon, hero and logo) for Cocoon's seven smart folders: Favorites, Recent, Most Played, Newly Added, Unplayed, Android Games and Emulators.
- **Folder art for 27 platforms:** Game Boy, Game Boy Color, Game Boy Advance, NES, Famicom Disk System, Super Nintendo, Satellaview, Nintendo 64, Nintendo DS, Nintendo DSi, Nintendo 3DS, GameCube, Wii, WiiWare, Wii U, Nintendo Switch, Nintendo Switch 2, Pokémon mini, PlayStation, PlayStation 2, PlayStation 3, PSP, Arcade (FBNeo and MAME), PC Games, Ports and Fan Games (RPG Maker).

Every image is original artwork made for this theme. It contains no game or console logos.

## Install

1. Download **thor-neon-space-v1.0.1.zip** from [Releases](../../releases).
2. Copy it to your device. Leave it zipped: Cocoon imports the .zip itself.
3. In Cocoon, open **Settings → Personalization → Theme → Import ZIP** and choose the file.

## Files

The zip is laid out like the themes in Silk Pod, Cocoon's theme store:

```
themes/thor-neon-space/
  theme.json                      colours and settings
  preview.png
  wallpapers/main.png             top screen
  wallpapers/external.png         bottom screen
  smart_folders/<folder>/         icon.png, hero.png, logo.png
  smart_folders/by_platform/<id>/ icon.png, hero.png, logo.png
```

To make the zip yourself from this repo, run `zip -r thor-neon-space.zip themes` in its top folder.

## Credits

The lettering uses Orbitron and Exo 2, both under the SIL Open Font License. The fonts themselves aren't included.

Console and platform names are trademarks of their owners. This theme isn't made by or affiliated with Nintendo, Sony, AYN or Cocoon.

## License

[MIT](LICENSE)
