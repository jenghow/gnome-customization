# Windows 11 Look for CachyOS / GNOME Shell 51

This repository contains a step-by-step setup guide for turning a fresh
**CachyOS GNOME Shell 51 (Wayland)** desktop into a Windows 11–style
environment, plus the local helper scripts/local extensions the guide creates.

The result includes:

- A bottom 48px taskbar (Dash to Panel + ArcMenu) with the Start button centered
  next to the app icons, a Windows 11 acrylic tint, and a stacked date-over-time
  clock.
- Fluent light/dark GTK and shell themes (`Fluent-round-*`), including a
  configurable 3px focus border around the active window.
- SF Pro Text UI font, Apple Color Emoji for emoji, Win11 app/folder icons and
  cursors, Bloom wallpapers, mica blur, snap layouts, and Windows 11–style GTK
  titlebar buttons with an optional 32px caption bar. (Firefox on Linux cannot
  render Apple Color Emoji and keeps Noto Color Emoji — see step 0a.)
- Optional CJK font scaling (YaHei / JhengHei / Malgun / Yu Gothic) and Flatpak
  font fixes.
- Local extensions and helpers, including `win11-theme` (mode switcher),
  `win11-focus-border` (focus-border color), `win11-titlebar` (titlebar
  height), `pwa-icon-fix`, and the per-display `win11-taskbar-sync` service.
- Right-edge desktop widgets — weather today plus a 5-day forecast
  (city-name geocoding), static system specifications, and network
  addresses — with live code and stylesheet reload via
  `desktop-widgets-reload`.

The guide is written to be executed by an LLM (or manually) on a fresh
machine. Every machine/user-specific value is a `<PLACEHOLDER>` documented in
[`setup/front-matter.md`](setup/front-matter.md); resolve all placeholders before
running any command block.

## Repository layout

| Path | Purpose |
|---|---|
| [`Windows11-GNOME51-Setup.md`](Windows11-GNOME51-Setup.md) | Setup index and section map |
| [`setup/front-matter.md`](setup/front-matter.md) | Assumptions, placeholders, licensing |
| [`setup/preflight.md`](setup/preflight.md) | Session, input, package/tool, and font checks (run first) |
| `setup/00-*.md` … `setup/12-*.md` | Ordered setup steps |
| [`setup/troubleshooting.md`](setup/troubleshooting.md) | Common failures and fixes |
| [`win11-taskbar-sync/`](win11-taskbar-sync/) | Per-display taskbar sync service and proposal |

## Prerequisites

- CachyOS (or Arch with the CachyOS/Arch repositories) on **GNOME Shell 51.x /
  Wayland**, with network access and `sudo` available for the user.
- A terminal inside the GNOME session (several steps use the session D-Bus).
- For the optional CJK font step: a Windows 11 ISO (`<FONT_ROUTE>=iso`).

## Execution sequence

Run the steps in this order. Steps marked **optional** can be skipped; the
setup index has the full section map and dependency notes.

1. **Read** [`setup/front-matter.md`](setup/front-matter.md) — assumptions,
   placeholder values, licensing.
2. **Run preflight** [`setup/preflight.md`](setup/preflight.md) — P1 session
   check, P2 collect user inputs, P3 verify packages/tools (show the user the
   `sudo` commands; do not run them as the LLM), P4 resolve the font family.
3. **Install packages**
   - [`setup/00-system-packages.md`](setup/00-system-packages.md) — step 0 repo
     packages, 0a SF Pro Text + Apple Color Emoji (`macos-sequoia-fonts`),
     0a.1 Flatpak font-cache drop-in.
   - [`setup/01-aur-packages.md`](setup/01-aur-packages.md) — step 1 remaining
     AUR packages; optional Windows 11 ISO font extraction.
4. **Themes and desktop building blocks**
   - [`setup/02-gtk-theme.md`](setup/02-gtk-theme.md) — step 2 Fluent GTK theme,
     step 2a `win11-focus-border` helper + patched focus border.
   - [`setup/03-icon-theme.md`](setup/03-icon-theme.md) — step 3 Win11 icons.
   - [`setup/04-theme-switcher.md`](setup/04-theme-switcher.md) — step 4
     `win11-theme` mode switcher and focus-border color commands.
   - [`setup/05-wallpaper-cursors-start.md`](setup/05-wallpaper-cursors-start.md)
     — step 5 wallpapers, cursors, Start logo.
   - [`setup/06-extensions.md`](setup/06-extensions.md) — step 6 EGO
     extensions and Notification Banner metadata bump.
5. **GNOME Shell layout and extensions**
   - [`setup/07a-desktop-basics.md`](setup/07a-desktop-basics.md) — step 7a.
   - [`setup/07b-arcmenu-dash-to-panel.md`](setup/07b-arcmenu-dash-to-panel.md)
     — step 7b (after step 6).
   - [`setup/07c-notifications.md`](setup/07c-notifications.md) — step 7c
     (after step 6).
   - [`setup/07d-mission-center.md`](setup/07d-mission-center.md) — step 7d
     (optional).
   - [`setup/07e-enabled-extensions.md`](setup/07e-enabled-extensions.md) —
     step 7e (after step 6).
   - [`setup/07f-pwa-icons.md`](setup/07f-pwa-icons.md) — step 7f (optional).
   - [`setup/07g-taskbar-sync.md`](setup/07g-taskbar-sync.md) — step 7g (after
     step 7b).
   - [`setup/07h-stacked-clock.md`](setup/07h-stacked-clock.md) — step 7h
     (after step 7b; loads at the step 11 logout).
   - [`setup/07i-desktop-widgets.md`](setup/07i-desktop-widgets.md) — step 7i
     (after step 7b; loads at the step 11 logout; right-edge desktop widgets).
6. **Optional CJK typography**
   - [`setup/08a-build-scaled-fonts.md`](setup/08a-build-scaled-fonts.md) —
     step 8a (needs ISO fonts).
   - [`setup/08b-fontconfig.md`](setup/08b-fontconfig.md) — step 8b (after 8a;
     keeps the Apple emoji preference and copies config into Flatpak apps).
7. **Focus border and titlebars**
   - [`setup/09-focus-border.md`](setup/09-focus-border.md) — step 9 local
     `focus-border` extension (color config, live updates).
   - [`setup/10-titlebar-buttons.md`](setup/10-titlebar-buttons.md) — step 10
     titlebar buttons.
   - [`setup/10a-titlebar-height.md`](setup/10a-titlebar-height.md) — step 10a
     32px caption bar (after step 10).
8. **Verify** [`setup/11-verify.md`](setup/11-verify.md) — log out and back in,
   then run the D-Bus/extension checks and visual checklist.
9. **As needed**
   - [`setup/troubleshooting.md`](setup/troubleshooting.md) — fixes for common
     failures.
   - [`setup/12-uninstall.md`](setup/12-uninstall.md) — optional uninstall /
     revert commands.

## Post-setup commands

- Switch the theme mode:
  ```bash
  win11-theme dark    # or light / mixed
  ```
- Change the focus-border color (independent of the theme mode; quote `#`):
  ```bash
  win11-theme border '#7B2FF7'   # set and apply
  win11-theme border             # print the resolved color
  ```
  Non-GTK windows update live; restart GTK apps to apply the new CSS color.
- Switch GTK titlebar height:
  ```bash
  win11-titlebar win11    # 32px caption bar
  win11-titlebar default  # restore theme heights
  ```
- Reload the desktop widgets after editing extension code or `widgets.css`
  (config edits apply live):
  ```bash
  desktop-widgets-reload
  ```

See [`Windows11-GNOME51-Setup.md`](Windows11-GNOME51-Setup.md) for the full
section map and details.
