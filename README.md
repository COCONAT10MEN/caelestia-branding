<div align="center">

<img src="https://raw.githubusercontent.com/caelestia-kde/caelestia/main/assets/caelestia.svg" width="80" alt="Caelestia logo" />

# caelestia-branding

[![Caelestia KDE](https://img.shields.io/badge/Caelestia_KDE-3.0.1_tested-9bd0cc?style=for-the-badge&labelColor=101418)](https://github.com/caelestia-kde/caelestia)
[![KDE Plasma](https://img.shields.io/badge/Plasma_6-1D99F3?logo=kde&logoColor=white&style=for-the-badge&labelColor=101418)](https://kde.org/plasma-desktop)
[![Version](https://img.shields.io/badge/Version-1.4.1-9bd0cc?style=for-the-badge&labelColor=101418)](metadata.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-9bd0cc?style=for-the-badge&labelColor=101418)](LICENSE)

</div>

> [!NOTE]
> **✅ Tested and working on Caelestia KDE 3.0.1.** On 3.0.0? Use [v1.4.0](https://github.com/COCONAT10MEN/caelestia-branding/releases/tag/v1.4.0). On 2.8 or older? Use [v1.3.0](https://github.com/COCONAT10MEN/caelestia-branding/releases/tag/v1.3.0).
>
> When a
> Caelestia update moves things around a little, the plugin adapts on its own. If it can't
> do that safely, it switches itself off, Caelestia keeps working as stock, and it looks for a
> fixed version right away.

A plugin for [Caelestia KDE](https://github.com/caelestia-kde/caelestia) that shows
Caelestia's own name and logo on the settings app and in KDE's titlebar, taskbar and
Alt+Tab, instead of the stock placeholder name and the **noctalia-qs moon icon**.

![Settings before and after: the moon icon and "Nexus" become Caelestia's logo and name](assets/media/branding-before-after.png)

The Settings window before and after. Look at the titlebar icon, the taskbar icon and the page name.

## Installation

**Requirements:** Caelestia KDE 3.0.1 or newer, `python3`

Grab the zip from the [latest release](https://github.com/COCONAT10MEN/caelestia-branding/releases/latest), unzip it and double-click
**Install** inside. That's it. Older versions are on the [Releases](https://github.com/COCONAT10MEN/caelestia-branding/releases) page too.

Or paste this into Caelestia's *Settings → Plugins*:

```
https://github.com/COCONAT10MEN/caelestia-branding
```

On first start the plugin hooks into the shell and restarts it once. Windows that were
already open may keep the old icon until you reopen them.

### Updating

It checks for new releases about once a day, and right away after Caelestia updates. When
one's out you get a notification saying what's new and which Caelestia it was made for next
to yours: hit **Update**, or **Skip this one**. There's also an update badge on its row in
*Settings → Plugins*, so you can update from there whenever you like. It never updates by
itself, and right after an update there's an **Undo** in case something breaks.

It only offers versions that work with your Caelestia. If the newest one needs a newer
Caelestia, you get the newest one that fits, or a heads-up to update Caelestia first.

On a version older than 1.1.0? Reinstall it once to get this. Your settings stay.

Don't want the checks?

```bash
mkdir -p ~/.local/state/caelestia/plugin-updates/caelestia-branding && touch ~/.local/state/caelestia/plugin-updates/caelestia-branding/off
```

Want the previous version back later?

```bash
bash ~/.config/caelestia/plugins/caelestia-branding/updater/update.sh rollback ~/.config/caelestia/plugins/caelestia-branding ~/.config/quickshell/caelestia
```

### Uninstalling

```bash
python3 ~/.config/caelestia/plugins/caelestia-branding/patch.py revert ~/.config/quickshell/caelestia
python3 ~/.config/caelestia/plugins/caelestia-branding/brand-desktop.py revert
rm -rf ~/.local/share/caelestia/branding
```

Then remove the plugin in *Settings -> Plugins* and restart the shell.

## What it changes

| Where | Before | After |
| --- | --- | --- |
| Titlebar, taskbar and Alt+Tab icon of the shell's windows | noctalia-qs moon | Caelestia logo, in your theme colours |
| App name of those windows in KDE | noctalia-qs | Caelestia |
| Settings window title before a page is chosen | Nexus | Caelestia |
| The Settings window's name on the dock | Nexus | Caelestia |
| The Window Corners card in What's New | ... directly in Nexus. | ... directly in Caelestia. |
| This plugin's icon in the Plugins list | - | the themed Caelestia logo |

Nothing is recreated or hard-coded:

- **Logo** - rendered by Caelestia's own `Logo` component (the logo on the bar) in
  whatever colour theme you use, and re-rendered every time your colours change
- **Name** - read from Caelestia's About page ("Caelestia KDE"), shown as "Caelestia"
- **Translations** - only the word "Nexus" is swapped inside the already-translated text

## Configuring

Nothing to configure: enable the plugin and it follows your theme and Caelestia's name
on its own. Disabling it in *Settings -> Plugins* brings the stock wording back.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| A window still shows the moon icon | Close and reopen it; KDE keeps the icon a window was opened with |
| Taskbar icon looks outdated after a theme change | Wait a second for the re-render, then reopen the window |
| "Could not rename Nexus after an update" notification | Caelestia changed the hooked code; everything was put back to stock. Check for a plugin update |
| Want to see what it is doing | Run `caelestia shell -l` and look for `[caelestia-branding]` lines |

## How it works

- **KDE side** - Caelestia's windows identify as the app `dev.noctalia.noctalia-qs`
  (the Quickshell build Caelestia runs on), so KDE shows that app's name and icon.
  The plugin writes a user-level override,
  `~/.local/share/applications/dev.noctalia.noctalia-qs.desktop`, with Caelestia's name
  and the rendered logo (`~/.local/share/caelestia/branding/caelestia-logo-*.png`).
  Nothing system-wide is touched, and an entry someone else made is never overwritten.
- **Shell side** - Caelestia's plugin API has no hook for this, so on every shell start
  `patch.py` adds `services/CaelestiaBrand.qml` and wraps the few user-visible "Nexus"
  strings. Every change sits between `// caelestia-branding:begin` and `:end` markers
  that store the original text, so a revert restores the files byte for byte.
- **Updates** - after a Caelestia update it patches again and restarts the shell once,
  through its `caelestia-shell` systemd service. If an update changed that code, every
  file goes back to stock (never half-patched).
- **Safety** - the dock still refuses *End task* on the settings window, so it can't
  kill the shell.

## Repository layout

```
main.qml              plugin entry: renders the logo, applies the patch, sets the KDE identity
brand-desktop.py      writes/reverts the KDE app entry override
patch.py              idempotent, revertible shell patcher
shell/                CaelestiaBrand.qml, the singleton patch.py installs into the shell
restart-shell.sh      restarts the shell through its systemd service
updater/              update checks (always asks first) and the Update badge in Settings → Plugins
heal.py               adapts the patch to small Caelestia changes, and undoes it if anything breaks
metadata.json         plugin manifest
```

## Credits

- [caelestia-kde](https://github.com/caelestia-kde/caelestia) by [ladybug-me](https://github.com/ladybug-me) and [0xSolanaceae](https://github.com/0xSolanaceae) - the shell, its logo and the plugin system this builds on
- [COCONAT10MEN](https://github.com/COCONAT10MEN) - this plugin

## License

MIT - see [LICENSE](LICENSE). Free for anyone to use, modify and redistribute, including
in other plugins or commercial projects. If you use this as a base, please credit
[COCONAT10MEN](https://github.com/COCONAT10MEN) (keeping the LICENSE file's copyright
line does that).
