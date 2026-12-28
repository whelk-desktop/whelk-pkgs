<img src="docs/whelk.svg" alt="" width="96">

# Whelk

The [Omarchy](https://omarchy.org) shell and plugins on a stock Arch Linux and
Hyprland desktop, without the Omarchy operating system. Whelk is an independent
project; see [Trademarks](#trademarks).

This is an early release, tested in a virtual machine. Reports from real hardware
are welcome, especially about sound, Bluetooth, brightness and screen recording.

![The Whelk desktop with its menu open](docs/desktop.webp)

![Four themes, each with its own whelk wallpaper](docs/themes.webp)

## Install

Whelk is in the [CodeFriendly package repository](https://repo.codefriendly.com/),
which explains how to add it and check its signing key. Then:

```sh
sudo pacman -Syu whelk foot nautilus
```

`foot` and `nautilus` are the terminal and file manager; use others if you
prefer. For a smaller install, choose `whelk-shell` and `whelk-backgrounds`.
Whelk cannot be installed beside Omarchy's own packages.

Then see [Use](#use) to start it.

## Packages

- `whelk` — everything: an empty package that pulls in the two below and the
  standard Arch tools that the shell's menus, panels and keys use.
- `whelk-shell` — the Quickshell desktop with its plugins, the `whelk` and
  `omarchy-*` commands, themes, icons and `whelk-session`.
- `whelk-backgrounds` — at least two wallpapers for every theme: a whelk and a
  pattern drawn in the theme's own colors, or classic public-domain and NASA
  images. Sources are in its `CREDITS.md`.

## The rule

Whelk adds its own files and never changes what another desktop or the system
relies on. You can switch to another shell, or remove Whelk, and find things as
you left them.

- Its one file in `/etc` is `pam.d/omarchy-lock-password`, used only by its own
  lock screen.
- No libalpm hooks, polkit actions, systemd units, migrations, boot setup or
  package repositories.
- Commands that take over the system on a full Omarchy install (boot, snapshots,
  pacman repositories, factory reset, first-time setup) are replaced with a
  message. `blocked.txt` lists them.
- Others use standard Arch tools instead: updating is `sudo pacman -Syu`,
  firmware is `fwupdmgr`, DNS is a `systemd-resolved` add-on file, and
  files open in your default file manager. Screenshots use Omarchy's `omasnap`.
- Themes change GTK settings that GNOME and others share, so Whelk saves them
  when it starts and puts them back when you log out. Recolored app icons are
  visible only inside Whelk.
- Themes leave VS Code, Obsidian and browser settings alone. To color them too,
  run `omarchy-toggle theme-vscode`, `theme-obsidian` or `theme-browser`, then set
  the theme again.
- The screen locks before the computer sleeps. Whelk's session starts what does this and
  stops it at logout, so other desktops keep their own setup. If `hyprlock`, `swaylock`
  or `gtklock` has already locked the screen, Whelk leaves it alone.
- Choosing a default browser changes only that. The menu lists the browsers you have
  installed; Omarchy's extensions and browser policies are not added.
- `whelk debug` keeps its log on your computer. Upstream's can upload it to Omarchy.
- Commands that write user configs run only when you ask, and `whelk refresh
  config` backs up the old file first.

`brand.py` puts the Whelk mark (`whelk.svg`) in place of Omarchy's logo, and
`adapt.py` makes the other changes to upstream files at build time. Both stop the
build if upstream changes what they edit.

The Osaka Jade theme is added from its own repository (MIT, by Justin Lowry),
without its wallpapers.

## How it is built

The source is upstream `omacom/omarchy` (MIT), pinned to a release tag. It is
installed at `/usr/share/omarchy`, the same layout upstream uses, so plugins and
`omarchy-*` commands work.

## Versioning

`whelk-shell` tracks upstream Omarchy releases, matching the version of
the Omarchy package that ships the same commit: `_tag`, `_commit`, `pkgver`
and the source `sha256sums` move together to the new tag. Rebuild and bump
`pkgrel` for packaging-only changes.

## Build

Build `whelk-shell` and `whelk-backgrounds` before `whelk`:

```sh
cd pkgbuilds/whelk-shell
makepkg -si
```

To build against a local checkout instead of the pinned tarball:

```sh
OMARCHY_SRC=/path/to/omarchy makepkg -si
```

## Use

Start Hyprland through a Hyprland wayland-session entry, not the bare
`Hyprland` binary — launching Hyprland directly makes it show a "started
without start-hyprland" warning. Both entries the Arch `hyprland` package
installs work:

- "Hyprland" (`hyprland.desktop`, Exec `/usr/bin/start-hyprland`).
- "Hyprland (uwsm-managed)" (`hyprland-uwsm.desktop`, Exec
  `uwsm start -e -D Hyprland hyprland.desktop`), the better choice: `uwsm` cleans up
  after the session when you log out.

Then add to your Hyprland config (hyprlang):

```
exec-once = whelk-session
```

or, with the Omarchy Lua config chain, the shipped
`default/hypr/autostart.lua` calls `whelk-session` on `hyprland.start`.

The first start sets the Tokyo Night theme. Pick another with `whelk theme set`.

For Omarchy's key bindings and window rules, install its default Hyprland config
instead. Existing files are backed up first, and it starts the shell for you:

```sh
for f in hyprland monitors input bindings looknfeel autostart; do
  whelk refresh config hypr/$f.lua
done
whelk refresh config foot/foot.ini   # or your terminal, to theme it
```

## Commands

`whelk` runs the matching `omarchy` command: `whelk theme set nord`, `whelk
plugin list`, `whelk update`. Run `whelk` alone for help. If something does not work,
`whelk doctor` checks the session, shell, lock screen and optional tools. The `omarchy-*` commands
keep their names because Omarchy's shell, plugins and themes call them.

## Plugin system

Plugins live under `~/.config/omarchy/plugins/<id>/` with a `manifest.json`;
first-party plugins ship in `/usr/share/omarchy/shell/plugins/`. Useful
commands:

```sh
whelk plugin list
whelk plugin validate ./my-plugin
whelk plugin add https://github.com/you/my-plugin.git
whelk plugin enable my.plugin.id
omarchy-shell shell rescanPlugins
```

Plugin state and bar layout live in `~/.config/omarchy/shell.json`.

## Known gaps

- Without `whelk-backgrounds`, each theme gets a plain background drawn from its
  colors. Intro and loop videos also need the `owe` player from the AUR.
- Commands, paths and settings keep their `omarchy` names, because plugins and
  themes use them. Text on screen says Whelk, except where it means Omarchy.

## Trademarks

whelk is an independent project. It is not affiliated with or endorsed by
Omarchy, the Omacom Foundation or 37signals. Omarchy is their trademark and is
used here only to identify the upstream software.
