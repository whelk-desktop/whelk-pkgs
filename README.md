# whelk-pkgs

Packaging for **whelk**: the Omarchy shell and plugin system on a stock
Arch Linux + Hyprland desktop, without the Omarchy operating system.

The source is upstream `omacom/omarchy` (MIT), pinned to its release tags
(currently `v4.6.3`, commit `470ba00c`). The shell stack is installed at
`/usr/share/omarchy`, the same layout upstream uses, so the QML and
`omarchy-*` commands run unmodified.

## Packages

- `whelk-shell` — the Quickshell desktop (`shell/`, including its plugin
  registry and first-party plugins), the `omarchy-*` command suite, themes,
  icons, default assets, app-config templates, and `whelk-session`.
- `whelk-backgrounds` — at least two wallpapers for every theme: a whelk and a
  pattern drawn in the theme's own colors, or classic public-domain and NASA
  images. Sources are in its `CREDITS.md`.
- Optional packages (planned) — selected `omarchy-*` packages from
  `omacom/omarchy-pkgs` that are standalone and MIT, e.g. `omarchy-nvim`,
  `omarchy-zsh`, `omarchy-fish`, `omarchy-themes-backgrounds`,
  `omarchy-themes-intros`, `omarchy-themes-loops`.

## Design rules

What `whelk-shell` deliberately does not do:

- No files in `/etc` — no drop-ins, no overrides, no `/etc/skel`, nothing in
  `/etc/*.d/`. `OMARCHY_PATH` is set by `whelk-session` (and defaults to
  `/usr/share/omarchy` throughout the upstream scripts).
- No libalpm hooks (in particular upstream's update guard that blocks plain
  `pacman -Syu`, the Hyprland reload guards, boot splash/initcpio hooks,
  setuid/blocked-app hooks).
- No polkit actions.
- No systemd units.
- No `migrations/` tree, so `omarchy-migrate` has nothing to run and nothing
  rewrites user config files.
- No boot stack, keyring or `omarchy-settings`. Upstream's `install/` helper
  tree is shipped under `/usr/share/omarchy/install` because runtime commands
  source helpers from it (`omarchy-theme-set-browser` needs
  `install/helpers/browser-policy.sh`); nothing runs it at install time and it
  only does anything when an `omarchy-*` command invokes it.
- No automatic overwriting of user config files. Commands that write configs
  (`omarchy-refresh-config`, `omarchy-theme-set-<app>`, `omarchy-install-*`)
  only run when invoked explicitly, and `omarchy-refresh-config` backs up
  before copying.

Two upstream files are replaced at package time, because upstream's versions
assume a full Omarchy install:

- `default/hypr/autostart.lua` only launches the shell. Upstream's version also
  runs first-run provisioning and session wiring.
- `omarchy-update`, which the bar's update button and the menu run, is a plain
  `sudo pacman -Syu`. Upstream's version also manages Omarchy's signing key,
  snapshots, migrations and boot files.

Omarchy's logo is replaced with the Whelk mark (`whelk.svg`) by `brand.py`: the
menu symbol in the icon font, the startup cover, the terminal art and `icon.png`.

The Osaka Jade theme is added from its own repository (MIT, by Justin Lowry),
without its wallpapers.

## Versioning

`whelk-shell` tracks upstream Omarchy releases, matching the version of
the Omarchy package that ships the same commit: `_tag`, `_commit`, `pkgver`
and the source `sha256sums` move together to the new tag. Rebuild and bump
`pkgrel` for packaging-only changes.

## Build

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
  `uwsm start -e -D Hyprland hyprland.desktop`). whelk-shell ships `/usr/share/uwsm/env.d/10-omarchy`, so the uwsm
  session gets `OMARCHY_PATH`, `TERMINAL`, `EDITOR` and the other Omarchy
  session defaults.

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
plugin list`, `whelk update`. Run `whelk` alone for help. The `omarchy-*` commands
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
- Commands that assume the full Omarchy OS or its pacman repo
  (`omarchy-update-*`, `omarchy-apply-*`, `omarchy-provision-*`,
  `omarchy-upgrade-to-quattro`, snapshot/boot/hardware setup) are present as
  upstream scripts but are not wired into anything by this package.
- The word "Omarchy" still appears in menu text and in every `omarchy-*`
  command; only the logo is replaced.

## Trademarks

whelk is an independent project. It is not affiliated with or endorsed by
Omarchy, the Omacom Foundation or 37signals. Omarchy is their trademark and is
used here only to identify the upstream software.
