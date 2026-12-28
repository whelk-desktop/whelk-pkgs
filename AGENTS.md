# AGENTS.md

If `LOCAL_TESTING.md` exists in the repository root, read it before testing. It
describes the local test setup, such as a VM. It is optional and gitignored:
keep usernames, addresses, key paths and VM details there, never in tracked files.

Guidance for anyone (human or agent) working on whelk packaging.

## What this repo is

`whelk-pkgs` packages the Omarchy shell and plugin system from upstream
`omacom/omarchy` (MIT) for a stock Arch Linux + Hyprland desktop, without the
Omarchy operating system. The shell tree is installed at the same
`/usr/share/omarchy` path upstream uses so the QML and `omarchy-*` commands run
unmodified.

Packages:

- `whelk-shell` — shell/, bin/, default/, themes/, icons/, config/,
  install/, version; `whelk-session` wrapper; additive files under
  `/usr/share` (icon font, terminal list, uwsm env).
- `whelk-backgrounds` — at least two wallpapers per theme, each with a known
  source (`CREDITS.md`). `draw.py` draws most of them from the theme's
  `colors.toml`; `themes.txt` sets the shell scene and pattern for each theme.
- `whelk` — empty; depends on the other two and the Arch tools the shell uses.

## Hard constraints

- Keep `/usr/share/omarchy` and `/usr/bin/omarchy-*` as the install layout.
  Do not rename upstream paths or `omarchy-*` commands.
- Do not change or replace anything another desktop or the system relies on. A
  user must be able to switch shells and find everything as they left it. Adding
  a file that only Whelk uses is fine, even in `/etc`.
- `keep-settings` saves the shared GTK settings at login and restores them when
  Hyprland exits. If a new upstream theme command writes a shared setting, add it.
- Test the rule, not just Whelk: run another desktop with Whelk not installed,
  installed but unused, and after using it. Its environment, default apps, dconf
  and home directory must be the same each time.
- Prefer standard Arch tools to Omarchy's own apps. `omarchy-update` is just
  `sudo pacman -Syu`.
  Exception: screenshots use `omasnap`, which needs nothing else from Omarchy. Its
  recipe is in the CodeFriendly repository; publish it before a `whelk` that needs it.
- Block commands that take over the system in `blocked.txt`; check new upstream
  commands for this on every version bump.
- No `migrations/`, no libalpm hooks, no polkit actions, no systemd units, no
  boot stack, no keyring, no `omarchy-settings` equivalent.
- Never rewrite user config files automatically. Commands that do
  (`omarchy-refresh-config`, `omarchy-theme-set-<app>`, `omarchy-install-*`)
  run only when invoked explicitly.
- Install upstream's MIT `LICENSE` in every package; the MIT copyright notice
  must be preserved.
- Treat the Omarchy name and logos as trademarks, separate from the MIT code
  license. Upstream's `LICENSE` has no exception for the logo files, but
  <https://omarchy.org/brand/> says "Omarchy is a pending trademark. All rights
  reserved." and gives foundation@omarchy.org as the contact. It publishes no
  rules for repackagers (checked 2026-12-26).
  - Do not present whelk as official, or use Omarchy logos as its own
    branding. Use the name only to say what the software is.
  - Do not add Omarchy logo files without permission from the foundation.

## Versioning

Track upstream Omarchy releases, not the `quattro` tip:

- `_tag`, `_commit`, `pkgver` (`"${_tag#v}"`) and the source `sha256sums` move
  together when upstream tags a release.
- Resolve an annotated tag with `git rev-parse 'v4.6.3^{commit}'`.
- Source is the GitHub archive tarball for `_commit`
  (`https://github.com/omacom/omarchy/archive/<_commit>.tar.gz`).
- `OMARCHY_SRC=/path/to/checkout` builds from a local source checkout.
- Bump `pkgrel` for packaging-only changes.

## Build and verify

```sh
cd pkgbuilds/whelk-shell
makepkg --nodeps -Cf         # skips dependencies that are not installed
makepkg --printsrcinfo > .SRCINFO
```

Edit `sha256sums` by hand. `updpkgsums` moves the source tarball's checksum out of its
`if`, which breaks `OMARCHY_SRC` builds.

For the theme packages, same two commands in each package directory.

Verify the built package with `bsdtar -tf <pkg.tar.zst>`:

- `etc/pam.d/omarchy-lock-password` is the only entry under `etc/`.
- no `share/libalpm`, `polkit-1`, `usr/lib/systemd`, `migrations/`,
  `omarchy/install/` paths.
- `usr/bin/whelk-session`, `usr/share/omarchy/shell/shell.qml`, the
  patched `default/hypr/autostart.lua`, the icon font and the uwsm env file
  are present.

Quick functional check of the command layer from an extracted package:

```sh
OMARCHY_PATH=$dir/usr/share/omarchy PATH=$dir/usr/bin:$PATH omarchy-plugin-catalog | jq length
```

## Package-time changes to upstream files

- `default/hypr/autostart.lua` is replaced in `package()` so only
  `hl.on("hyprland.start", ...)` -> `whelk-session` runs. Upstream's
  version starts first-run provisioning and session wiring for a full OS.
- `adapt.py` hides menu entries, turns the screensaver and preinstalled-app keys
  off, and points the rest at standard tools. The `omarchy-*` files beside it
  replace upstream commands.
- `brand.py` puts `whelk.svg` in place of Omarchy's logo (U+E900 in `omarchy.ttf`
  and `default/splash/ui/Logo.qml`). It stops the build if `Logo.qml` changes.
  `logo.txt` and `icon.txt` are the same mark in braille; redraw them if it changes.
- `adapt.py` ends by changing "Omarchy" to "Whelk" in text people read, never in
  code. Scripts that find something by its text must be changed with it; check
  the diff of `bin/` after a version bump.
- `themes/osaka-jade` is added from `omacom/omarchy-osaka-jade-theme`, pinned by
  `_osaka` here and in `whelk-backgrounds`.
- `whelk-session` starts `lock-before-suspend` in a transient unit, in place of upstream's
  `omarchy-sleep-lock.service`. `locked-elsewhere` keeps the shell from locking a session
  that another locker holds, which crashes it. Calls to it inside `omarchy-shell` must not
  wait: the suspend path allows them one second.
- `omarchy-doctor` is Whelk's own (`whelk doctor`). Add a check only for something that
  breaks without showing an error.
- `default/libalpm` and `default/polkit` are deleted from the payload.
- `whelk` passes its arguments to `omarchy`; only help output is reworded. Do not
  rename `omarchy-*` commands: the shell, plugins and themes call them.
- `whelk-session` sets `OMARCHY_PATH=${OMARCHY_PATH:-/usr/share/omarchy}`
  then `exec omarchy-launch-shell "$@"`.
- Additive `/usr/share` installs: `default/fonts/omarchy/omarchy.ttf` ->
  `/usr/share/fonts/omarchy/omarchy.ttf`.
- Upstream's `uwsm/env.d` file and `xdg-terminal-exec` list are not installed: every
  desktop reads those. `env` sets the same things for Whelk's session only, and
  `package()` fails if a file lands outside Whelk's own paths.

## Runtime dependencies

Hard depends: hyprland, quickshell, qt6-imageformats (webp wallpapers), socat
(`omarchy-shell` IPC fast path), inotify-tools (plugin hot reload), gum, jq,
git, perl, pacman-contrib, ttf-jetbrains-mono-nerd, imagemagick, pipewire, wireplumber,
gnome-keyring, xdg-desktop-portal-hyprland, uwsm (`uwsm-app` starts almost
everything the menu and bar launch), xdg-terminal-exec.

Optional plugins need: networkmanager, upower, power-profiles-daemon,
bluez/bluez-utils, playerctl, brightnessctl, polkit,
a terminal (ghostty/foot config templates in
`config/`), and `whelk-backgrounds` for wallpapers.

## Session startup

Start Hyprland via a session entry, never bare `Hyprland` (it shows a
`started without start-hyprland` warning):

- `hyprland.desktop` (`Exec=/usr/bin/start-hyprland`), or
- `hyprland-uwsm.desktop` (`Exec=uwsm start -e -D Hyprland hyprland.desktop`).
  `whelk-session` sets up the environment through `uwsm finalize`

The shell itself is started by `whelk-session` from Hyprland config
(`exec-once`) or the shipped `default/hypr/autostart.lua` via the Omarchy Lua
config chain.

## Git

Atomic, succinct commits. Branch `master`. Origin is
`github.com/whelk-desktop/whelk-pkgs`.
