# Windows 11 Look for CachyOS / GNOME Shell 51 — Setup Instructions

Turn a fresh CachyOS GNOME 51 (Wayland) desktop into a Windows 11-style environment: bottom 48px taskbar with Start centered next to the app icons, ArcMenu Start menu, Fluent light/dark themes, SF Pro Text and Apple Color Emoji, Win11 icons/cursors/Bloom wallpapers, mica blur, snap layouts, an accent border on the focused window, a stacked date-over-time taskbar clock, Windows 11 titlebar buttons with a 32px caption bar, right-edge desktop widgets (weather, system specifications, network), and, optionally, CJK UI text scaled 15% larger than Latin.

This file is the index. The guide is split into task-sized files under [`setup/`](setup/); load only the sections you need. Start with [`setup/front-matter.md`](setup/front-matter.md) for assumptions, placeholders and licensing, then run [`setup/preflight.md`](setup/preflight.md) before anything else.

## How to use this guide

- Each section file is a verbatim part of the original guide; step numbers and cross-references (`step 7f`, `step 11`, …) are unchanged.
- Resolve every `<PLACEHOLDER>` using the table in [`setup/front-matter.md`](setup/front-matter.md) before running a block; preflight P2 collects the values marked "ask".
- Execute the steps in order; steps marked optional can be skipped. Dependencies are listed in the map below.
- The install steps (0–1) run once; the configuration steps assume they completed successfully.

## Section map

| Step | File | What it covers | Notes |
|---|---|---|---|
| — | [`front-matter.md`](setup/front-matter.md) | Assumptions, inputs/placeholders, licensing | read first |
| — | [`preflight.md`](setup/preflight.md) | P1–P4 session, input, package/tool and font checks | mandatory before step 0 |
| 0 | [`00-system-packages.md`](setup/00-system-packages.md) | Repository packages; step 0a installs SF Pro Text and the Apple Color Emoji preference from the AUR, 0a.1 fixes the Flatpak font cache (sudo) | install once |
| 1 | [`01-aur-packages.md`](setup/01-aur-packages.md) | Remaining AUR packages; optional Windows 11 ISO font extraction | after step 0 |
| 2 | [`02-gtk-theme.md`](setup/02-gtk-theme.md) | Fluent GTK theme (light + dark) | |
| 2a | [`02-gtk-theme.md`](setup/02-gtk-theme.md) | Fluent GTK focus border (patched CSS) | part of step 2 |
| 3 | [`03-icon-theme.md`](setup/03-icon-theme.md) | Win11 icon theme | |
| 4 | [`04-theme-switcher.md`](setup/04-theme-switcher.md) | `win11-theme` mode switcher | |
| 5 | [`05-wallpaper-cursors-start.md`](setup/05-wallpaper-cursors-start.md) | Bloom wallpapers, Windows cursors, Start logo | |
| 6 | [`06-extensions.md`](setup/06-extensions.md) | EGO extensions; Notification Banner metadata bump | |
| 7a | [`07a-desktop-basics.md`](setup/07a-desktop-basics.md) | Desktop, fonts, wallpaper settings | |
| 7b | [`07b-arcmenu-dash-to-panel.md`](setup/07b-arcmenu-dash-to-panel.md) | ArcMenu and Dash to Panel taskbar layout | after step 6 |
| 7c | [`07c-notifications.md`](setup/07c-notifications.md) | Notification position and animation | after step 6 |
| 7d | [`07d-mission-center.md`](setup/07d-mission-center.md) | Optional taskbar Mission Center entry | optional |
| 7e | [`07e-enabled-extensions.md`](setup/07e-enabled-extensions.md) | Pin the enabled-extension list | after step 6 |
| 7f | [`07f-pwa-icons.md`](setup/07f-pwa-icons.md) | Optional Chrome/Edge PWA icon fix | optional |
| 7g | [`07g-taskbar-sync.md`](setup/07g-taskbar-sync.md) | Per-display taskbar layout sync service | after step 7b |
| 7h | [`07h-stacked-clock.md`](setup/07h-stacked-clock.md) | Windows 11 stacked clock — date above time — custom local extension | after step 7b; loads at step 11 logout |
| 7i | [`07i-desktop-widgets.md`](setup/07i-desktop-widgets.md) | Right-edge desktop widgets — weather + city geocoding, system specifications, network/IP — custom local extension + `desktop-widgets-reload` CLI | after step 7b; loads at step 11 logout |
| 8a | [`08a-build-scaled-fonts.md`](setup/08a-build-scaled-fonts.md) | Optional scaled CJK font build | optional; needs ISO fonts |
| 8b | [`08b-fontconfig.md`](setup/08b-fontconfig.md) | Optional CJK fallback and sizing config; repeats the Apple emoji rule and copies config for Flatpak apps | optional; after 8a |
| 9 | [`09-focus-border.md`](setup/09-focus-border.md) | Active-window accent border extension | |
| 10 | [`10-titlebar-buttons.md`](setup/10-titlebar-buttons.md) | Windows 11-style GTK titlebar buttons | |
| 10a | [`10a-titlebar-height.md`](setup/10a-titlebar-height.md) | 32px Windows 11 caption bar | after step 10 |
| 11 | [`11-verify.md`](setup/11-verify.md) | Logout/login and verification checklist | after all steps |
| 12 | [`12-uninstall.md`](setup/12-uninstall.md) | Uninstall / revert | optional |
| — | [`troubleshooting.md`](setup/troubleshooting.md) | Common failures and fixes | as needed |
