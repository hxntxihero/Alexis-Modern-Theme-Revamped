# hxh

A clean, minimal glass theme for Discord's Desktop Visual Refresh, made for [Vencord](https://vencord.dev).
Horizontal server bar, one-piece glass top bar, a floating glass dock, calm menus and popouts. No noise.

hxh is a rebuild of the archived **Alexis Modern / ModernX** theme (see [Credits](#credits)).

## Install

1. Download [`hxh.theme.css`](hxh.theme.css).
2. Put it in your Vencord themes folder. Open it from Vencord Settings → Themes → Open Themes Folder (on Windows it's `%APPDATA%\Vencord\themes`).
3. Turn on **hxh** in Vencord Settings → Themes, then reload Discord with Ctrl+R.

Optional:
- **Rounded window corners:** turn on Vencord Settings → Enable window transparency.
- **Spotify player in the dock:** turn on Vencord's SpotifyControls plugin. hxh styles it to match the dock.

## Settings

Every option sits at the top of `hxh.theme.css`, with what it does, its values and its default written beside it.
Change a value, save, then Ctrl+R.

| Setting | Values | Default | What it changes |
|---|---|---|---|
| `--hxh-accent` | any colour | `#ececf1` | switches, tabs, progress bars, marks |
| `--hxh-accent-ink` | any colour | `#141416` | colour drawn on top of the accent |
| `--hxh-profile-tint` | `on` / `off` | `on` | faint wash of someone's profile colours in their popout |
| `--hxh-window-radius` | length | `10px` | rounded window corners (needs window transparency) |
| `--hxh-bar-glass` | `0`–`1` | `.78` | how solid the top server bar is |
| `--hxh-header-gap` | length | `6px` | gap between the server icons and the end of the top bar |
| `--hxh-seamless-header` | `0` / `1` | `0` | channel list header uses the bar's glass |
| `--server-icon-size` | length | `40px` | must match Discord's icon size |
| `--server-outer-margin` | length | `14px` | space around the server icons |
| `--server-spacing` | length | `10px` | space between server icons |
| `--username-button-width` | length | `128px` | width of the account button; fit it to your name |
| `--hxh-banner` | `card` / `native` / `ambient` | `card` | server banner style: a rounded card under the server name, Discord's own banner, or a blurred colour wash |
| `--hxh-banner-fade` | length | `48px` | fade at the bottom of the banner |
| `--hxh-category-align` | `left` / `center` | `left` | channel category labels |
| `--hxh-voice-hover` | `icon` / `mark` / `both` / `stock` | `both` | hover hint on voice channels |
| `--hxh-dock-stack` | `joined` / `separate` | `joined` | in-call activity card, voice panel and Spotify player as one island or separate cards |
| `--hxh-safe-zone` | length | `12px` | breathing room around the message box and dock |
| `--hxh-account-status` | `on` / `off` | `off` | status line under your name in the top-bar account pill |
| `--hxh-composer-glass` | `on` / `off` | `on` | message box: frosted glass with messages scrolling on under it, softly blurred; `off` = Discord's solid box |
| `--hxh-typing-dots` | `discord` / `alexis` | `discord` | typing indicator style |
| `--hxh-sticker-corners` | `round` / `square` | `round` | sticker picker tiles: one shape at rest and on hover |
| `--hxh-memberlist-anim` | time | `.2s` | member list toggle animation |
| `--hxh-menu` | `full` / `essentials` / `minimal` | `essentials` | how many right-click menu items show |
| `--hxh-menu-icons` | `on` / `off` | `on` | outline icons in right-click menus |

A few more spacing options (account button padding and margin, info bar height) are in the file. Variables listed there as internal are set by the theme itself; leave them alone.

## Known issues

- Dragging servers to reorder them is a little less smooth than stock Discord. The theme's many class-matching selectors make each full-window restyle cost more. Hover and focus are unaffected.
- Some features match Discord's exact class names. After a Discord update one of them may stop styling until its class name is updated in the theme.

## Credits

hxh is built on:
- [AlexisJonsson](https://github.com/AlexisJonsson): the [original Alexis Modern theme](https://github.com/AlexisJonsson/AlexisJonsson.github.io/tree/master/BetterDiscordAddons/Themes) ([source](https://alexisjonsson.github.io/BetterDiscordAddons/Themes/modern-discord.theme.source.css))
- [OlavWolfiken](https://github.com/OlavWolfiken): the ModernX fork
- [OnkoFonko](https://github.com/onkofonko): [theme fixes](https://github.com/OlavWolfiken/onkofonko.github.io/blob/main/theme/) ([source](https://onkofonko.github.io/theme/fixedsource.css))
