<!--
  Screenshot assets live in /assets. The hero switches with GitHub's light or dark appearance.
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.webp">
    <img src="assets/hero-dark.webp" alt="Alexis Modern – Revamped: Discord in frosted glass, dark and light" width="100%">
  </picture>
</p>

<h1 align="center">Alexis Modern – Revamped</h1>

<p align="center">
  A quiet glass revamp of Alexis Modern for Discord.<br>
  <sub>Vencord &nbsp;·&nbsp; Windows and macOS &nbsp;·&nbsp; Light and dark</sub>
</p>

<p align="center">
  <a href="#install">Install</a> &nbsp;·&nbsp; <a href="#settings">Settings</a> &nbsp;·&nbsp; <a href="#credits">Credits</a>
</p>

Alexis Modern – Revamped is a Discord theme for Vencord, built on Alexis Modern. It gives Discord a horizontal server list, frosted glass panels, a floating voice dock and light and dark modes, on Windows and macOS.

## Features

- Light and dark themes that follow Discord's appearance.
- A horizontal server bar and a shared glass top bar.
- A floating dock for voice controls and Spotify.
- A frosted message box, profile tints and menu icons.

## Screenshots

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/light-dark-still.webp">
    <img src="assets/light-dark.webp" alt="The same channel switching between light and dark mode" width="100%">
  </picture>
</p>

<p align="center">
  <img src="assets/top-bar.webp" alt="Server bar, account button and channel header" width="100%">
</p>

<p align="center">
  <img src="assets/dock.webp" alt="Voice controls and Spotify in the dock" width="42%">
  &nbsp;
  <img src="assets/menus.webp" alt="Right-click menu with outline icons" width="49%">
</p>

<p align="center">
  <img src="assets/profiles.webp" alt="Profile popout and full profile" width="100%">
</p>

<p align="center">
  <img src="assets/settings.webp" alt="Discord settings in frosted glass" width="100%">
</p>

## Install

### Local theme file

**Windows**

1. Install [Vencord](https://vencord.dev).
2. Download `hxh.theme.css` from this repository.
3. In Discord, open **User Settings → Vencord → Themes → Open Themes Folder**. The folder is `%APPDATA%\Vencord\themes`.
4. Put `hxh.theme.css` in that folder, then enable **hxh** in the Themes tab.

**macOS**

1. Install [Vencord](https://vencord.dev).
2. Download `hxh.theme.css` from this repository.
3. In Discord, open **User Settings → Vencord → Themes → Open Themes Folder**. The folder is `~/Library/Application Support/Vencord/themes`.
4. Put `hxh.theme.css` in that folder, then enable **hxh** in the Themes tab.

### Online Themes

The quickest way: Vencord loads the theme from a link, so you don't download or copy anything.

1. Install [Vencord](https://vencord.dev).
2. In Discord, open **User Settings → Vencord → Themes** and find the **Online Themes** box.
3. Paste this link, the raw one (not the page address of this repository):

   `https://raw.githubusercontent.com/hxntxihero/Alexis-Modern-Theme-Revamped/master/hxh.theme.css`

4. Click outside the box to save, then enable **hxh** in the list.

Online themes cannot be edited. To change a setting, use the local theme file above instead.

Optional: enable **window transparency** in Vencord and restart Discord for rounded window corners. Enable Vencord's **SpotifyControls** plugin to show Spotify in the dock.

## Settings

Every option is at the top of `hxh.theme.css`. Change a value, save, and reload Discord (Ctrl+R on Windows, ⌘R on macOS).

Prefer to see it first? [Revamped Studio](https://hxntxihero.github.io/Alexis-Modern-Theme-Revamped/studio/) shows every setting on a live preview and gives you the block to paste.

| Setting | Values | Default | What it changes |
|---|---|---|---|
| `--hxh-accent` | any colour | `#ececf1` | switches, tabs, buttons, marks (dark) |
| `--hxh-accent-light` | any colour | `#1c1c21` | the same, when Discord is set to Light |
| `--hxh-blur-mode` | `full` / `essential` / `off` | `full` | `full` = all glass; `essential` = blur only on floating overlays (menus, popouts, tooltips), top bar, message box and dock are solid; `off` = no blur, everything solid. Use `essential` or `off` on slower machines or if blur doesn't render for you |
| `--hxh-composer-glass` | `on` / `off` | `on` | frosted message box; `off` on slower machines |
| `--hxh-menu` | `full` / `essentials` / `minimal` | `essentials` | how many right-click menu items show |
| `--hxh-window-radius` | length | `10px` | rounded window corners |

<details>
<summary><b>All settings</b></summary>
<br>

| Setting | Values | Default | What it changes |
|---|---|---|---|
| `--hxh-accent` | any colour | `#ececf1` | switches, tabs, buttons, marks (dark) |
| `--hxh-accent-ink` | any colour | `#141416` | colour drawn on top of the accent (dark) |
| `--hxh-accent-light` | any colour | `#1c1c21` | the accent when Discord is set to Light |
| `--hxh-accent-ink-light` | any colour | `#f5f5f7` | colour on top of the light accent |
| `--hxh-profile-tint` | `on` / `off` | `on` | faint wash of someone's profile colours in their popout |
| `--hxh-window-radius` | length | `10px` | rounded window corners (needs window transparency) |
| `--hxh-bar-glass` | `0`–`1` | `.78` | how solid the top server bar is |
| `--hxh-blur-mode` | `full` / `essential` / `off` | `full` | glass blur: `full`, `essential` (overlays only) or `off` (all solid) |
| `--hxh-header-gap` | length | `12px` | gap between the server icons and the end of the top bar |
| `--hxh-seamless-header` | `0` / `1` | `0` | channel list header uses the bar's glass |
| `--hxh-icon-scale` | number | `1.25` | server icon size: 1 = Discord's 40px, 1.25 = 50px |
| `--server-outer-margin` | length | `12px` | space around the server icons |
| `--hxh-bar-divider` | `on` / `off` | `on` | the thin line between Home and the servers in the top bar |
| `--server-spacing` | length | `10px` | space between server icons |
| `--username-button-width` | length | `128px` | width of the account button; fit it to your name |
| `--hxh-banner` | `card` / `native` / `ambient` | `card` | server banner style: a rounded card under the server name, Discord's own banner, or a blurred colour wash |
| `--hxh-banner-fade` | length | `48px` | fade at the bottom of the banner |
| `--hxh-category-align` | `left` / `center` | `left` | channel category labels |
| `--hxh-voice-hover` | `icon` / `mark` / `both` / `stock` | `both` | hover hint on voice channels |
| `--hxh-dock-stack` | `joined` / `separate` | `joined` | in-call cards as one island or separate cards |
| `--hxh-safe-zone` | length | `12px` | breathing room around the message box and dock |
| `--hxh-account-status` | `on` / `off` | `off` | status line under your name in the top-bar account pill |
| `--hxh-composer-glass` | `on` / `off` | `on` | frosted message box with messages scrolling under it |
| `--hxh-gift-button` | `on` / `off` | `off` | gift (Nitro) button in the message box |
| `--hxh-apps-button` | `on` / `off` | `off` | apps / activities button at the right end of the message box |
| `--hxh-typing-dots` | `discord` / `alexis` | `discord` | typing indicator style |
| `--hxh-sticker-corners` | `round` / `square` | `round` | sticker picker tiles |
| `--hxh-memberlist-anim` | time | `.2s` | member list toggle animation |
| `--hxh-menu` | `full` / `essentials` / `minimal` | `essentials` | how many right-click menu items show |
| `--hxh-menu-icons` | `on` / `off` | `on` | outline icons in right-click menus |

A few more spacing options are in the file. Variables marked internal are set by the theme itself; leave them alone.

</details>

## Known issues

- On macOS, swipe up or down to scroll the server bar. The strip is rotated, and CSS can't change the scroll direction.
- Glass blur costs performance on slower machines: set `--hxh-blur-mode` to `essential` or `off`.
- General performance is questionable right now: the theme can feel heavier than stock Discord, and what costs the most has not been found yet. Help is welcome: if you can spot the performance eater (a DevTools Performance recording with the theme on and off helps), please [open an issue](https://github.com/hxntxihero/Alexis-Modern-Theme-Revamped/issues).
- Reordering servers by dragging can feel less smooth than in stock Discord.
- Discord updates can change class names that the theme uses; a detail may need a fix after an update.

## Credits

**Alexis Modern** was created by [AlexisJonsson](https://github.com/AlexisJonsson). The look, the idea and the name are theirs. Revamped is a rebuild of it for Discord's Desktop Visual Refresh by [hxntxihero](https://github.com/hxntxihero), made with Alexis's permission. It is a revamp of Alexis Modern, not a separate theme, and takes no credit for the original.

- [AlexisJonsson](https://github.com/AlexisJonsson): the [original Alexis Modern theme](https://github.com/AlexisJonsson/AlexisJonsson.github.io/tree/master/BetterDiscordAddons/Themes) ([source](https://alexisjonsson.github.io/BetterDiscordAddons/Themes/modern-discord.theme.source.css))
- [OlavWolfiken](https://github.com/OlavWolfiken): the ModernX fork
- [OnkoFonko](https://github.com/onkofonko): [theme fixes](https://github.com/OlavWolfiken/onkofonko.github.io/blob/main/theme/) ([source](https://onkofonko.github.io/theme/fixedsource.css))

The `original/` folder holds the unchanged Alexis Modern files, for reference.

<p align="center"><sub>Made by <a href="https://github.com/hxntxihero">hxntxihero</a></sub></p>

<!-- Licence: the original has none. Plan: no licence file; the credits above say Alexis Modern belongs to Alexis. Ask Alexis to read them before going public. -->
