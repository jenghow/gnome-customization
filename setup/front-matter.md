[← Setup index](../Windows11-GNOME51-Setup.md) · Front matter

# Setup front matter — assumptions, placeholders, licensing

**Assumptions**

- Fresh CachyOS install, GNOME Shell 51.x on Wayland, one or more monitors, no pre-existing themes or extensions.
- Run the commands from a terminal inside the GNOME session.
- Most changes apply live; the shell theme, Blur My Shell, the custom extensions, the Apple emoji fontconfig rule (step 0a), and (when step 8 runs) the CJK fontconfig rules load after the logout/login in step 11.
- After setup, switch modes with `win11-theme dark|light|mixed` (step 4). `mixed` keeps GTK apps and icons light while the shell (taskbar, ArcMenu, menus, notifications) runs Fluent Dark with white text. The focus-border color is independent of the mode: `win11-theme border '#RRGGBB'` changes it (default `#0969C8`). Do **not** use GNOME Settings' Style toggle or GNOME Tweaks' "Legacy Applications" toggle — they only flip `color-scheme` and leave GTK apps inconsistent.

**Inputs and placeholders**

This guide is written to be executed by an LLM on a fresh machine. Every machine- or user-specific value is a placeholder; a human can substitute the values manually. Ask the user for the inputs marked "ask"; detect the rest. Substitute each token literally before running any block that uses it.

| Placeholder | Used in | Meaning and default |
|---|---|---|
| `<THEME_MODE>` | steps 4, 10, 11 | Starting theme mode: `dark` (default), `light`, or `mixed`. Ask the user. |
| `<CJK_LANGUAGES>` | step 8 | CJK UI languages, highest priority first, from `zh-cn` (Simplified Chinese), `zh-tw`/`zh-hk` (Traditional Chinese), `ja` (Japanese), `ko` (Korean); `none` skips step 8. Default: `none`. Ask the user. |
| `<FONT_ROUTE>` | step 1 | Microsoft font route: `aur` (default; the Apple UI font from step 0a only, no CJK fonts) or `iso` (extract the full Microsoft set, needed for the CJK step). Ask the user; choose `iso` when they already have a Windows 11 ISO and need the CJK fonts. |
| `<WINDOWS_ISO_PATH>` | step 1 | Absolute path to the Windows 11 ISO. Ask only when `<FONT_ROUTE>` is `iso`. |
| `<FOCUS_BORDER_UUID>` | steps 7e, 9, 12 | UUID for the local active-window border extension. Default: `focus-border@win11.local`. It must not contain the user's username, email address, or hostname; do not ask for this unless the user wants to change the default. |
| `<FOCUS_BORDER_COLOR>` | step 4 | Optional focus-border color: `#RGB` or `#RRGGBB` (quote the `#`). Default: `#0969C8`. Ask only if the user wants a non-default border color. |
| `<STACKED_CLOCK_UUID>` | steps 7e, 7h, 12 | UUID for the local stacked date/time clock extension. Default: `dtp-stacked-clock@win11.local`. Same no-personal-data rule as `<FOCUS_BORDER_UUID>`; do not ask for this unless the user wants to change the default. |
| `<DESKTOP_WIDGETS_UUID>` | steps 7e, 7i, 11, 12 | UUID for the local right-edge desktop widgets extension. Default: `desktop-widgets@win11.local`. Same no-personal-data rule as `<FOCUS_BORDER_UUID>`; do not ask for this unless the user wants to change the default. |
| `<DESKTOP_WIDGETS_DBUS_NAME>` | step 7i | Well-known session-bus name owned by the widgets loader for live reload (method `Reload()`, object path `/org/win11/DesktopWidgets`). Default: `org.win11.DesktopWidgets`. Same no-personal-data rule; do not ask for this unless the user wants to change the default. |
| `<INSTALL_MISSION_CENTER>` | steps 0, 7d | `yes` or `no` (default). Ask only when the user wants the optional taskbar "Mission Center" entry. |
| `<INSTALL_PWA_FIX>` | step 7f | `yes` or `no` (default). Ask when the user uses Chrome/Edge installed web apps and wants their own taskbar icons. |
| `<UI_FONT_FAMILY>` | steps 7a, 8b | Exact family name printed by `fc-match 'SF Pro Text'` after step 0a. Detect it; do not ask. |
| Monitor ids | steps 7b, 7g | Per-display keys managed automatically by `win11-taskbar-sync`; never hard-code them. |

**Licensing:** SF Pro (from the AUR package `macos-sequoia-fonts`) is Apple-licensed; the package is an unofficial copy of Apple's fonts, so usage is subject to Apple's license. The Windows CJK fonts (including the locally scaled copies built in step 8), any Segoe UI fonts extracted from the ISO, the cursors, and the Bloom wallpapers are Microsoft-licensed; usage — and, for the scaled fonts, modification — is subject to Microsoft's EULA. The GitHub asset repositories used here are unofficial copies of Windows files. The Start button logo downloaded in step 5c comes from Wikimedia Commons, where it is marked public domain (PD-textlogo); the Windows trademark still applies.
