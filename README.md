# ASUS ROG - Republic of Gamers | Discord Theme

A Dark Carbon & Crimson Neon Discord theme inspired by the ASUS Republic of Gamers (ROG) aesthetic.

Available in two editions:

- **Vencord / BetterDiscord** — Awkglass-based edition.
- **Phoenix / Sunbird** — Native Discord edition.

## Vencord / BetterDiscord Edition

![ASUS ROG Theme Preview](https://i.imgur.com/R68Se3G.png)

### Features

- Dark Carbon & Crimson Neon color palette.
- Custom ASUS ROG motherboard wallpaper.
- Custom ROG Home icon.
- REPUBLIC OF GAMERS title bar branding.
- Neon red channel names and icons.
- Custom message composer and account panel.
- Spotify Controls plugin styling.
- Custom hover effects, gradients and neon glow.
- Wallpaper blur disabled by default.

### Installation

**[Download ASUS-ROG.theme.css](https://raw.githubusercontent.com/lucan991/asusrogdiscord/main/vencord-betterdiscord/ASUS-ROG.theme.css)**

Move the downloaded file into your client's themes folder:

| Client                  | Themes folder                     |
| ----------------------- | --------------------------------- |
| Vencord (Linux)         | `~/.config/Vencord/themes/`       |
| BetterDiscord (Linux)   | `~/.config/BetterDiscord/themes/` |
| Vencord (Windows)       | `%appdata%\Vencord\themes\`       |
| BetterDiscord (Windows) | `%appdata%\BetterDiscord\themes\` |

Open Discord → User Settings → Themes and enable the ASUS ROG theme.

### Online Theme URL

```text
https://lucan991.github.io/asusrogdiscord/vencord-betterdiscord/ASUS-ROG.theme.css
```

## Phoenix / Sunbird Edition

![ASUS ROG - Phoenix / Sunbird Preview](https://i.imgur.com/BpBm0af.png)

A native adaptation of the ASUS ROG theme, designed for the Phoenix renderer and Sunbird's native theming system.

### Features

- Native shader-based ASUS ROG wallpaper.
- Dark Carbon translucent panels.
- Crimson Neon accents (#FF0028).
- Custom server rail and channel sidebar.
- Rounded panels and red borders.
- Custom message composer.
- Styled account panel and member list.
- Translucent settings menus.
- No wallpaper blur.

### Requirements

- Discord Phoenix with Sunbird.
- Native desktop theme support.
- Shader Background plugin enabled.

Tested on Linux (CachyOS) with Sunbird v0.8.3.

### Installation

Download the following files:

- [ASUS-ROG-Sunbird.theme.css](https://raw.githubusercontent.com/lucan991/asusrogdiscord/main/phoenix-sunbird/ASUS-ROG-Sunbird.theme.css)
- [rog-wallpaper.jpg](https://raw.githubusercontent.com/lucan991/asusrogdiscord/main/phoenix-sunbird/assets/rog-wallpaper.jpg)

Place them inside the Sunbird themes directory, preserving the following structure:

```text
themes/
├── ASUS-ROG-Sunbird.theme.css
└── assets/
    └── rog-wallpaper.jpg
```

Default Linux themes directory:

```text
~/.local/share/discord-phoenix/sunbird/themes/
```

Open Discord → User Settings → Sunbird → Themes and enable the theme.

### Known Limitations

The Phoenix / Sunbird edition uses native element rules instead of standard browser CSS.

The custom ROG Home logo, title bar branding, CSS gradients, neon glow and Vencord-specific plugin styling are not currently implemented in this edition.

## Customization

### Vencord / BetterDiscord

Edit the variables inside the theme's `:root` block:

- `--custom-image-url`: Wallpaper URL.
- `--app-blur`: Wallpaper blur.
- `--rgb-highlight`: Main accent color.

### Phoenix / Sunbird

Edit the native theme file:

- `@image`: Local wallpaper path.
- `--rog-red`: Main palette accent.
- Background colors: Panel colors and transparency.

Some native element rules use explicit color values and must be customized separately.

## Repository Structure

```text
asusrogdiscord/
├── awkglass/
├── vencord-betterdiscord/
│   └── ASUS-ROG.theme.css
├── phoenix-sunbird/
│   ├── ASUS-ROG-Sunbird.theme.css
│   └── assets/
│       └── rog-wallpaper.jpg
├── ASUS-ROG.theme.css
├── README.md
└── LICENSE
```

The root ASUS-ROG.theme.css file is retained for backward compatibility.

## Links

- [GitHub Repository](https://github.com/lucan991/asusrogdiscord)
- [Releases](https://github.com/lucan991/asusrogdiscord/releases)
- [Website](https://lucan991.github.io/asusrogdiscord/)

## Credits

- Theme customization and native adaptation: **lucan991**
- Original Awkglass theme: [ungiglio / DiscordDiscordia](https://github.com/ungiglio/DiscordDiscordia)
- Visual inspiration: ASUS Republic of Gamers.

## License

See the [LICENSE](LICENSE) file for details.

This is an unofficial fan-made Discord theme and is not affiliated with ASUS or Discord.
