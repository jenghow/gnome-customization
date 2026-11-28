# Windows 11 Look for CachyOS / GNOME Shell 51 — Setup Instructions

Turn a fresh CachyOS GNOME 51 (Wayland) desktop into a Windows 11-style environment: bottom 48px taskbar with Start centered next to the app icons, ArcMenu Start menu, Fluent light/dark themes, Segoe UI, Win11 icons/cursors/Bloom wallpapers, mica blur, snap layouts, an accent border on the focused window, Windows 11 titlebar buttons with a 32px caption bar, and, optionally, CJK UI text scaled 10% larger than Latin.

**Assumptions**

- Fresh CachyOS install, GNOME Shell 51.x on Wayland, one or more monitors, no pre-existing themes or extensions.
- Run the commands from a terminal inside the GNOME session.
- Most changes apply live; the shell theme, Blur My Shell, the custom extension, and (when step 8 runs) the CJK fontconfig rules load after the logout/login in step 11.
- After setup, switch modes with `win11-theme dark|light|mixed` (step 4). `mixed` keeps GTK apps and icons light while the shell (taskbar, ArcMenu, menus, notifications) runs Fluent Dark with white text. Do **not** use GNOME Settings' Style toggle or GNOME Tweaks' "Legacy Applications" toggle — they only flip `color-scheme` and leave GTK apps inconsistent.

**Inputs and placeholders**

This guide is written to be executed by an LLM on a fresh machine. Every machine- or user-specific value is a placeholder; a human can substitute the values manually. Ask the user for the inputs marked "ask"; detect the rest. Substitute each token literally before running any block that uses it.

| Placeholder | Used in | Meaning and default |
|---|---|---|
| `<THEME_MODE>` | steps 4, 10, 11 | Starting theme mode: `dark` (default), `light`, or `mixed`. Ask the user. |
| `<CJK_LANGUAGES>` | step 8 | CJK UI languages, highest priority first, from `zh-cn` (Simplified Chinese), `zh-tw`/`zh-hk` (Traditional Chinese), `ja` (Japanese), `ko` (Korean); `none` skips step 8. Default: `none`. Ask the user. |
| `<FONT_ROUTE>` | step 1 | Font installation route: `aur` (default) or `iso`. Ask the user; choose `iso` when they already have a Windows 11 ISO and need the CJK fonts. |
| `<WINDOWS_ISO_PATH>` | step 1 | Absolute path to the Windows 11 ISO. Ask only when `<FONT_ROUTE>` is `iso`. |
| `<FOCUS_BORDER_UUID>` | steps 7e, 9, 12 | UUID for the local active-window border extension. Default: `focus-border@win11.local`. It must not contain the user's username, email address, or hostname; do not ask for this unless the user wants to change the default. |
| `<INSTALL_MISSION_CENTER>` | steps 0, 7d | `yes` or `no` (default). Ask only when the user wants the optional taskbar "Mission Center" entry. |
| `<INSTALL_PWA_FIX>` | step 7f | `yes` or `no` (default). Ask when the user uses Chrome/Edge installed web apps and wants their own taskbar icons. |
| `<UI_FONT_FAMILY>` | steps 7a, 8b | Exact family name printed by `fc-match 'Segoe UI Variable'` after step 1. Detect it; do not ask. |
| Monitor ids | steps 7b, 7g | Per-display keys managed automatically by `win11-taskbar-sync`; never hard-code them. |

## Preflight — required before step 0

**LLM: do this first.** Do not skip ahead, do not run `sudo` yourself, and do not invent placeholder values.

### P1. Verify the target session

```bash
test "$XDG_SESSION_TYPE" = wayland || echo "ERROR: not a Wayland session"
[ "$(id -u)" -ne 0 ] || echo "ERROR: run as the desktop user, not root"
printf 'desktop=%s\n' "$XDG_CURRENT_DESKTOP"
gnome-shell --version
grep -E '^(NAME|ID)=' /etc/os-release
```

Continue only for CachyOS (or Arch with the CachyOS/Arch repositories) running GNOME Shell 51.x on Wayland. Run the remaining commands inside that GNOME session: several steps use the session D-Bus.

### P2. Collect the user inputs

Ask the user for `<THEME_MODE>`, `<CJK_LANGUAGES>`, `<FONT_ROUTE>`, `<INSTALL_MISSION_CENTER>`, and `<INSTALL_PWA_FIX>`, using the defaults in the table. Ask for `<WINDOWS_ISO_PATH>` only when the ISO font route is chosen. Do not ask for, derive, or write the user's username, email address, or hostname into the document or into `<FOCUS_BORDER_UUID>`.

### P3. Check packages and tools (read-only)

Run this check as the desktop user; it installs nothing:

```bash
python3 -I - <<'PY'
import importlib.util, shutil, subprocess

def has_pkg(name):
    return subprocess.run(['pacman', '-Qq', name],
                          stdout=subprocess.DEVNULL,
                          stderr=subprocess.DEVNULL).returncode == 0

repo = ['paru', 'base-devel', 'git', 'curl', '7zip', 'sassc',
        'gnome-themes-extra', 'ttf-cascadia-code', 'gnome-shell-extensions',
        'gnome-menus', 'breeze-icons', 'python', 'python-gobject',
        'python-fonttools', 'gtk4', 'dconf', 'glib2', 'desktop-file-utils',
        'fontconfig']
aur = ['ttf-segoe-ui-variable', 'win2xcur', 'gtk-engine-murrine',
       'gnome-shell-extension-blur-my-shell']
optional = ['mission-center']
cmds = ['paru', 'git', 'curl', '7z', 'sassc', 'win2xcur', 'gnome-extensions',
        'gsettings', 'dconf', 'gdbus', 'fc-match', 'fc-cache',
        'update-desktop-database', 'systemctl', 'python3']

print('missing repo packages :', ' '.join(p for p in repo if not has_pkg(p)) or 'none')
print('missing AUR packages  :', ' '.join(p for p in aur if not has_pkg(p)) or 'none')
print('optional not installed:', ' '.join(p for p in optional if not has_pkg(p)) or 'none')
print('missing commands      :', ' '.join(c for c in cmds if not shutil.which(c)) or 'none')
print('missing Python modules:',
      ' '.join(m for m in ('gi', 'fontTools') if importlib.util.find_spec(m) is None) or 'none')
PY
```

Interpretation and required user action:

- **Any missing repo package:** show the user the step 0 command and ask them to run it in their own terminal. Wait for their confirmation, then re-run P3. Never run `sudo` for them; the password prompt belongs to the user.
- **`paru` missing:** it is in the step 0 repo command; the user must install the repo packages first before any AUR step.
- **Any missing AUR package:** after the step 0 repo packages are installed, show the user the step 1 `paru -S --needed ...` command and ask them to run it. Ignore `ttf-segoe-ui-variable` when `<FONT_ROUTE>` is `iso`.
- **Missing `gi`:** install `python-gobject` from step 0. **Missing `fontTools`:** required only when `<CJK_LANGUAGES>` is not `none`; install `python-fonttools` from step 0.
- **CJK fonts with the AUR route:** `ttf-segoe-ui-variable` does not provide YaHei/JhengHei/Yu Gothic/Malgun. If `<CJK_LANGUAGES>` is not `none`, use the ISO font route (step 1) or stop and ask the user how to proceed; do not silently skip the CJK step.
- **Optional packages:** `mission-center` is installed from step 0 only when `<INSTALL_MISSION_CENTER>` is `yes`. Step 7f needs no extra package.
- Do not start the configuration steps (2+) until P3 reports `none` for every package, command, and module required by the user's choices; steps 0 and 1 are the install steps that make it clean.

### P4. Resolve the font family

After step 1 installs the fonts, run `fc-match 'Segoe UI Variable'` and use the first quoted name in its output (the family, before the style) as `<UI_FONT_FAMILY>` for the rest of the guide. If it does not resolve to a Segoe family, stop and ask the user to finish the font installation before continuing.

**Licensing:** Segoe UI, the Windows CJK fonts (including the locally scaled copies built in step 8), the cursors, and the Bloom wallpapers are Microsoft-licensed; usage — and, for the scaled fonts, modification — is subject to Microsoft's EULA. The GitHub asset repositories used here are unofficial copies of Windows files. The Start button logo downloaded in step 5c comes from Wikimedia Commons, where it is marked public domain (PD-textlogo); the Windows trademark still applies.

---

## 0. System packages (sudo)

Every repository package the setup needs, in one place. **LLM: the P3 check above has already found the missing ones — show the user this command and ask them to run it in their own terminal; never run `sudo` yourself. Wait for their confirmation and re-run P3.** `paru` is in the list because step 1 uses it for the AUR packages; the AUR commands themselves do not need `sudo`.

```bash
sudo pacman -S --needed \
  paru base-devel git curl 7zip sassc gnome-themes-extra \
  ttf-cascadia-code gnome-shell-extensions gnome-menus breeze-icons \
  python python-gobject python-fonttools

# optional — taskbar right-click "Mission Center" entry (step 7d)
# LLM: run this only when <INSTALL_MISSION_CENTER> is yes
sudo pacman -S --needed mission-center
```

- `gnome-shell-extensions` provides `user-theme`; `gnome-menus` is ArcMenu's dependency; `breeze-icons` is the icon-theme fallback; `7zip` provides `7z` for the ISO font route in step 1; `python-fonttools` builds the scaled CJK fonts in step 8.
- `python` runs the helper scripts in steps 6, 7b, 7f, 7g, 8a, 10, and 11. `python-gobject` is also required: it provides the `gi` module used by the per-display sync in step 7g and the checks in steps 10 and 11 (`Gio`/`GLib`/`GLibUnix`; `Gtk 4.0` with `gtk4`). `python-gobject` is not pulled in by GNOME Shell or the other step 0 packages.
- Already pulled in by GNOME Shell/GTK4, so not listed separately: `dconf`; `glib2` (`gdbus`, `gsettings`); `gtk4` (the step 10 CSS check); `desktop-file-utils` (`update-desktop-database` in step 7f); and `fontconfig` (`fc-match`, `fc-cache`).
- `mission-center` is optional; it only provides the taskbar context-menu entry in step 7d.
- The AUR packages used by later steps (`ttf-segoe-ui-variable`, `win2xcur`, `gtk-engine-murrine`, `gnome-shell-extension-blur-my-shell`) are installed in step 1.

## 1. AUR packages and fonts

Install the repository packages from step 0 first, then the AUR packages. **LLM: ask the user to run the AUR command themselves; `paru` may prompt for their password. Drop `ttf-segoe-ui-variable` when `<FONT_ROUTE>` is `iso`.**

```bash
# <FONT_ROUTE>=aur (default)
paru -S --needed ttf-segoe-ui-variable win2xcur gtk-engine-murrine \
  gnome-shell-extension-blur-my-shell
fc-cache -f
fc-match 'Segoe UI Variable'    # first quoted name is <UI_FONT_FAMILY>
```

- `ttf-segoe-ui-variable` provides the Segoe UI Variable family; `win2xcur` converts the Windows cursors in step 5b; `gtk-engine-murrine` is only needed for GTK2 apps; `gnome-shell-extension-blur-my-shell` provides the mica blur.
- Use the exact family name `fc-match` prints as `<UI_FONT_FAMILY>` in every font setting (steps 7a and 8b).

**Alternative — extract the full font set from a Windows 11 ISO** (use when `<FONT_ROUTE>` is `iso`; installs the complete Microsoft family, including the CJK UI fonts used in step 8; skip the AUR font package if you use this):

```bash
ISO='<WINDOWS_ISO_PATH>'
WORK=~/msfonts-work
mkdir -p "$WORK"
7z x "$ISO" sources/install.wim -o"$WORK" -y
7z x "$WORK/sources/install.wim" Windows/Fonts -o"$WORK/extracted" -y
install -d ~/.local/share/fonts/microsoft
cp -n "$WORK/extracted/Windows/Fonts/"*.ttf "$WORK/extracted/Windows/Fonts/"*.ttc \
  ~/.local/share/fonts/microsoft/
fc-cache -f ~/.local/share/fonts/microsoft/
fc-match 'Segoe UI Variable'
```

Extracting `install.wim` takes several minutes; the fonts land user-local with no sudo. Before running the block, verify the ISO is readable with `test -r '<WINDOWS_ISO_PATH>'`. If the ISO contains `sources/install.esd` instead of `sources/install.wim`, substitute that filename in both `7z` commands.

## 2. GTK theme — Fluent, blue, round, light + dark

```bash
rm -rf /tmp/fluent-gtk-build
git clone --depth=1 https://github.com/vinceliuice/Fluent-gtk-theme.git /tmp/fluent-gtk-build
cd /tmp/fluent-gtk-build
./install.sh -d ~/.themes --tweaks round
ls -d ~/.themes/Fluent-round-{Light,Dark} ~/.themes/Fluent-round-{Light,Dark}-compact
```

GTK3 apps (Chromium, older GTK apps) only search `~/.local/share/themes` — symlink the variants there or they fall back to light Adwaita:

```bash
mkdir -p ~/.local/share/themes
for t in Fluent-round Fluent-round-compact \
         Fluent-round-Dark Fluent-round-Dark-compact \
         Fluent-round-Light Fluent-round-Light-compact; do
  ln -sfn "$HOME/.themes/$t" "$HOME/.local/share/themes/$t"
done
```

GTK4/libadwaita is wired by `win11-theme` (step 4): it links `~/.config/gtk-4.0/assets` and generates `gtk.css`, which imports the active variant followed by the titlebar overrides from step 10. GTK4 always loads that file at user-CSS priority and never auto-loads `gtk-dark.css`, so the wrapper must import the variant matching the current mode.

### 2a. Focus border inside the GTK themes

Fluent does not ship the Windows 11 3px `#0969C8` focus border. The `focus-border` extension (step 9) deliberately skips GTK windows, so the border must be added to Fluent's GTK CSS for **every Fluent-round variant** — Light, Dark, and their compact builds. Patching only Dark is why GTK apps lose the border in `mixed`/`light` mode, where `gtk-theme=Fluent-round-Light`.

The block is idempotent and can be re-run after any Fluent reinstall; `install.sh` overwrites the theme files and removes the patch.

```bash
for theme_dir in "$HOME"/.themes/Fluent-round*; do
  [ -d "$theme_dir" ] || continue
  for css in "$theme_dir"/gtk-{3.0,4.0}/gtk{,-dark}.css; do
    [ -f "$css" ] || continue
    if grep -qF 'Active-window accent border: 3px #0969C8' "$css"; then
      continue
    fi
    case "$css" in
      */gtk-3.0/*)
        cat >> "$css" <<'EOF'

/* =====================================================================
 * Active-window accent border: 3px #0969C8 (added manually)
 * ===================================================================== */
decoration {
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1), 0 16px 18px rgba(0, 0, 0, 0.15), 0 11px 23px rgba(0, 0, 0, 0.13), 0 0 0 3px #0969C8, 0 15px 30px transparent;
  margin: 8px;
}

.maximized decoration, .fullscreen decoration, .tiled decoration,
.tiled-top decoration, .tiled-right decoration,
.tiled-bottom decoration, .tiled-left decoration {
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1), 0 16px 18px rgba(0, 0, 0, 0.15), 0 11px 23px rgba(0, 0, 0, 0.13), 0 0 0 1px rgba(255, 255, 255, 0.12), 0 15px 30px transparent;
  margin: 8px;
}
EOF
        ;;
      */gtk-4.0/*)
        cat >> "$css" <<'EOF'

/* =====================================================================
 * Active-window accent border: 3px #0969C8 (added manually)
 * Focused normal CSD windows only; backdrop/tiled/maximized rules above
 * have higher specificity and are left unchanged.
 * ===================================================================== */
window.csd {
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1), 0 16px 18px rgba(0, 0, 0, 0.15), 0 11px 23px rgba(0, 0, 0, 0.13), 0 0 0 3px #0969C8, 0 0 0 50px transparent;
}
EOF
        ;;
    esac
  done
done
```

Verify every GTK3/GTK4 Light and Dark sheet has exactly one copy:

```bash
grep -cF 'Active-window accent border: 3px #0969C8' \
  ~/.themes/Fluent-round-{Light,Dark}/gtk-{3.0,4.0}/gtk{,-dark}.css
```

Each line should print `1`. This is a manual theme edit: re-run the block after step 2 rewrites the themes. Restart running GTK apps so they reload the CSS; the shell and non-GTK windows are handled by the step 9 extension.

## 3. Icon theme

```bash
rm -rf /tmp/win11-icon-build
git clone --depth=1 https://github.com/yeyushengfan258/Win11-icon-theme.git /tmp/win11-icon-build
cd /tmp/win11-icon-build && ./install.sh
```

Installs user-local to `~/.local/share/icons` as `Win11` (light) and `Win11-dark` (dark). Both must stay: `Win11-dark` symlinks into `Win11`. The repository name is case-sensitive (`Win11-icon-theme`).

## 4. Theme switcher — `win11-theme`

Creates `~/.local/bin/win11-theme`, which flips every theme-related setting consistently — including the taskbar's Windows 11 acrylic tint and an optional mixed dark-shell/light-apps mode:

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/win11-theme <<'EOF'
#!/usr/bin/env bash
# Win11 look switcher: flips color-scheme, GTK/shell/icon themes, the GTK3/4
# settings.ini overrides, and the GTK4 user-CSS wrapper in one step.
# Usage: win11-theme dark|light|mixed
set -euo pipefail

# GTK4 always loads ~/.config/gtk-4.0/gtk.css at user-CSS priority and does
# not auto-load gtk-dark.css, so import the matching variant, then the Win11
# titlebutton and optional titlebar-size overrides (steps 10 and 10a).
write_gtk4_user_css() {
  local variant="$1"
  mkdir -p "$HOME/.config/gtk-4.0"
  ln -sfn "$HOME/.themes/Fluent-round-$variant/gtk-4.0/assets" "$HOME/.config/gtk-4.0/assets"
  {
    printf '/* Generated by win11-theme — edit files under ~/.config/win11 instead */\n'
    printf '@import url("file://%s/.themes/Fluent-round-%s/gtk-4.0/gtk.css");\n' "$HOME" "$variant"
    if [ -f "$HOME/.config/win11/titlebuttons-gtk4.css" ]; then
      printf '@import url("file://%s/.config/win11/titlebuttons-gtk4.css");\n' "$HOME"
    fi
    if [ -f "$HOME/.config/win11/titlebar-size-gtk4.css" ]; then
      printf '@import url("file://%s/.config/win11/titlebar-size-gtk4.css");\n' "$HOME"
    fi
  } > "$HOME/.config/gtk-4.0/gtk.css"
  # gtk-dark.css stays dark in both modes (only loaded when GTK_THEME is set)
  ln -sfn "$HOME/.themes/Fluent-round-Dark/gtk-4.0/gtk.css" "$HOME/.config/gtk-4.0/gtk-dark.css"
}

# Internal: rewrite the GTK4 wrapper without changing any theme setting.
if [ "${1:-}" = refresh ]; then
  case "$(gsettings get org.gnome.desktop.interface gtk-theme)" in
    *Dark*) write_gtk4_user_css Dark ;;
    *) write_gtk4_user_css Light ;;
  esac
  exit 0
fi

MODE="${1:-}"
case "$MODE" in
  dark)
    CS='prefer-dark'; GTK='Fluent-round-Dark'; SHELL_THEME='Fluent-round-Dark'
    ICONS='Win11-dark'; PREFER='1'; VARIANT='Dark'; TASKBAR_TINT='#202020'
    POPUP_BG='true' ;;
  light)
    CS='prefer-light'; GTK='Fluent-round-Light'; SHELL_THEME='Fluent-round-Light'
    ICONS='Win11'; PREFER='0'; VARIANT='Light'; TASKBAR_TINT='#F3F3F3'
    POPUP_BG='true' ;;
  mixed)
    # Dark shell chrome, light applications: Fluent-round-Dark styles the
    # panel, ArcMenu and every shell popup; GTK apps, titlebars and the Win11
    # app icons stay on the light variants.
    CS='prefer-light'; GTK='Fluent-round-Light'; SHELL_THEME='Fluent-round-Dark'
    ICONS='Win11'; PREFER='0'; VARIANT='Light'; TASKBAR_TINT='#202020'
    POPUP_BG='false' ;;
  *)
    echo "Usage: win11-theme dark|light|mixed" >&2; exit 1 ;;
esac

# GTK3/GTK4 treat settings.ini as authoritative and it overrides
# color-scheme, so this file decides dark mode for GTK apps (incl. Chromium).
for v in 3.0 4.0; do
  mkdir -p "$HOME/.config/gtk-$v"
  printf '[Settings]\ngtk-application-prefer-dark-theme=%s\n' "$PREFER" \
    > "$HOME/.config/gtk-$v/settings.ini"
done

# GTK4 user CSS wrapper (theme, titlebutton overrides, optional titlebar size)
write_gtk4_user_css "$VARIANT"

gsettings set org.gnome.desktop.interface color-scheme "$CS"
gsettings set org.gnome.desktop.interface gtk-theme "$GTK"
gsettings set org.gnome.desktop.interface icon-theme "$ICONS"
if gsettings writable org.gnome.shell.extensions.user-theme name >/dev/null 2>&1; then
  gsettings set org.gnome.shell.extensions.user-theme name "$SHELL_THEME"
fi

# Taskbar acrylic tint. Dash to Panel owns the panel background: Blur My Shell
# must not override it (its light-panel class makes Fluent Light force white
# panel text), and the light-mode blur pipeline avoids darkening the backdrop.
# #F3F3F3 / #202020 are the Windows 11 light/dark taskbar tints.
# In mixed mode BMS's popup background is disabled too: color-scheme stays
# prefer-light, so its popup auto-style is the light one and would paint
# ArcMenu white over Fluent Dark.
if gsettings writable org.gnome.shell.extensions.blur-my-shell.panel override-background >/dev/null 2>&1; then
  gsettings set org.gnome.shell.extensions.blur-my-shell.panel override-background false
  gsettings set org.gnome.shell.extensions.blur-my-shell.panel pipeline-auto-mode true
  gsettings set org.gnome.shell.extensions.blur-my-shell.popup override-background "$POPUP_BG"
fi
dconf write /org/gnome/shell/extensions/dash-to-panel/trans-use-custom-bg true
dconf write /org/gnome/shell/extensions/dash-to-panel/trans-bg-color "'$TASKBAR_TINT'"
dconf write /org/gnome/shell/extensions/dash-to-panel/trans-use-custom-opacity true
dconf write /org/gnome/shell/extensions/dash-to-panel/trans-panel-opacity 0.95

echo "Switched to $MODE. Restart GTK apps; if the shell chrome did not update, log out and back in."
EOF
chmod +x ~/.local/bin/win11-theme
win11-theme <THEME_MODE>    # dark | light | mixed
```

Restart already-running GTK apps (Chromium, Files, Settings) after switching; they cache GTK colours at startup.

Mode summary:

- `win11-theme dark` — Fluent Dark for GTK, shell and icons; dark taskbar.
- `win11-theme light` — Fluent Light everywhere; light taskbar.
- `win11-theme mixed` — Fluent Dark **shell** theme with Fluent Light GTK apps. The taskbar, ArcMenu, date/system menus and notifications are dark with white text/icons; application windows, titlebars and the light Win11 app icons stay light. This is the "dark chrome, light apps" split: the shell theme and the GTK theme are independent.

In `mixed` mode Blur My Shell's popup background override is turned off. Blur My Shell picks its popup style from `color-scheme`, which stays `prefer-light`, so leaving it on would paint ArcMenu and the other shell menus white over the dark shell theme. `light`/`dark` keep the override on.

The shell theme normally reloads live (user-theme calls `Main.loadTheme()`); if the panel or menus keep their old colours, log out and back in.

## 5. Wallpaper, cursors, Start logo

### 5a. Bloom wallpaper

```bash
mkdir -p ~/Pictures/Wallpapers/Win11
curl -fL -o ~/Pictures/Wallpapers/Win11/bloom-light.jpg \
  'https://raw.githubusercontent.com/bartekl1/windows-ui-assets/main/Wallpapers/Windows%2011/Desktop/Windows/img0.jpg'
curl -fL -o ~/Pictures/Wallpapers/Win11/bloom-dark.jpg \
  'https://raw.githubusercontent.com/bartekl1/windows-ui-assets/main/Wallpapers/Windows%2011/Desktop/Windows/img19.jpg'
```

`img0.jpg` is the light Bloom, `img19.jpg` the dark one.

### 5b. Windows 11 cursors

```bash
rm -rf /tmp/win11-assets /tmp/win11-cursors
git clone --depth=1 --filter=blob:none --sparse \
  https://github.com/bartekl1/windows-ui-assets /tmp/win11-assets
cd /tmp/win11-assets
git sparse-checkout set 'Cursors/Windows 11'

mkdir -p /tmp/win11-cursors/out
win2xcur '/tmp/win11-assets/Cursors/Windows 11/'*.cur \
         '/tmp/win11-assets/Cursors/Windows 11/'*.ani -o /tmp/win11-cursors/out/

mkdir -p ~/.local/share/icons/Win11/cursors
cp /tmp/win11-cursors/out/* ~/.local/share/icons/Win11/cursors/
```

Create the Xcursor name links (run inside the cursor directory):

```bash
cd ~/.local/share/icons/Win11/cursors

for n in left_ptr default arrow top_left_arrow; do ln -sf aero_arrow "$n"; done
for n in wait watch; do ln -sf aero_busy "$n"; done
ln -sf aero_working progress
ln -sf lappstrt left_ptr_watch
for n in help question_arrow; do ln -sf aero_helpsel "$n"; done
for n in hand1 hand2 pointer pointing_hand; do ln -sf aero_link "$n"; done
for n in move fleur all-scroll size_all; do ln -sf aero_move "$n"; done
for n in crosshair cross tcross; do ln -sf cross_r "$n"; done
for n in text xterm vertical-text; do ln -sf beam_r "$n"; done
for n in not-allowed crossed_circle forbidden no-drop; do ln -sf aero_unavail "$n"; done
for n in up_arrow center_ptr; do ln -sf aero_up "$n"; done
for n in pencil draft; do ln -sf aero_pen "$n"; done
ln -sf aero_person person
ln -sf aero_pin pin
for n in size_ns ns-resize sb_v_double_arrow v_double_arrow row-resize top_side bottom_side; do ln -sf aero_ns "$n"; done
for n in size_we ew-resize sb_h_double_arrow h_double_arrow col-resize left_side right_side; do ln -sf aero_ew "$n"; done
for n in size_nwse nwse-resize fd_double_arrow top_left_corner bottom_right_corner; do ln -sf aero_nwse "$n"; done
for n in size_nesw nesw-resize bd_double_arrow top_right_corner bottom_left_corner; do ln -sf aero_nesw "$n"; done
for n in copy dnd-copy alias dnd-link link; do ln -sf aero_link "$n"; done
```

Do **not** create or overwrite `~/.local/share/icons/Win11/index.theme` — the icon theme owns it. Xcursor resolves `~/.local/share/icons/Win11/cursors/<name>` by name; no separate index file is needed.

### 5c. Start button logo

Download the official Windows 11 Start button logo (400×400 SVG, blue gradient tiles with transparent gaps):

```bash
mkdir -p ~/.local/share/icons
curl -fL -o ~/.local/share/icons/win11-start-button.svg \
  'https://commons.wikimedia.org/wiki/Special:FilePath/Windows_11_start_button_icon.svg'
```

The file is the blue four-pane logo from Wikimedia Commons (marked public domain there as a PD-textlogo; the Windows trademark still applies). ArcMenu uses this path in step 7b.

## 6. Extensions

Install and enable the EGO extensions through the shell's own D-Bus API — this installs from EGO **and** forces the running shell to rescan:

```bash
for uuid in \
  arcmenu@arcmenu.com \
  dash-to-panel@jderose9.github.com \
  notification-banner-reloaded@marcinjakubowski.github.com \
  no-overview@fthx \
  appindicatorsupport@rgcjonas.gmail.com \
  tilingshell@ferrarodomenico.com; do
  gdbus call --session --dest org.gnome.Shell --object-path /org/gnome/Shell \
    --method org.gnome.Shell.Extensions.InstallRemoteExtension "$uuid"
  gdbus call --session --dest org.gnome.Shell --object-path /org/gnome/Shell \
    --method org.gnome.Shell.Extensions.EnableExtension "$uuid"
done
```

Blur My Shell was installed as a system package in step 1 and is enabled through the list in step 7.

**Notification Banner Reloaded** declares support only for Shell 45–49; on Shell 51 it is `OUT_OF_DATE` and silently inert. Append the newer versions and force the shell to re-read the metadata:

```bash
EXT="$HOME/.local/share/gnome-shell/extensions/notification-banner-reloaded@marcinjakubowski.github.com"
python3 -I - "$EXT" <<'PY'
import json, pathlib, sys
p = pathlib.Path(sys.argv[1], 'metadata.json')
m = json.loads(p.read_text())
for v in ('50', '51'):
    if v not in m['shell-version']:
        m['shell-version'].append(v)
p.write_text(json.dumps(m, indent=4) + '\n')
PY

# Toggling version validation reloads every extension and re-reads metadata.json
gsettings set org.gnome.shell disable-extension-version-validation true
sleep 5
gsettings set org.gnome.shell disable-extension-version-validation false
```

EGO updates can overwrite the metadata bump — re-apply it after updating the extension.

## 7. Desktop and extension settings

### 7a. Desktop basics

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Win11'
gsettings set org.gnome.desktop.interface cursor-size 24        # 32 = Windows 100%
gsettings set org.gnome.desktop.interface accent-color 'blue'
gsettings set org.gnome.desktop.interface font-name '<UI_FONT_FAMILY> 10.5'
gsettings set org.gnome.desktop.interface document-font-name '<UI_FONT_FAMILY> 10.5'
gsettings set org.gnome.desktop.interface monospace-font-name 'Cascadia Mono 10.5'
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
gsettings set org.gnome.desktop.interface enable-hot-corners false

gsettings set org.gnome.desktop.background picture-uri \
  "file://$HOME/Pictures/Wallpapers/Win11/bloom-light.jpg"
gsettings set org.gnome.desktop.background picture-uri-dark \
  "file://$HOME/Pictures/Wallpapers/Win11/bloom-dark.jpg"
gsettings set org.gnome.desktop.background picture-options 'zoom'
gsettings set org.gnome.desktop.screensaver picture-uri \
  "file://$HOME/Pictures/Wallpapers/Win11/bloom-dark.jpg"
gsettings set org.gnome.desktop.screensaver picture-options 'zoom'
```

`<UI_FONT_FAMILY>` is the exact family name printed by `fc-match 'Segoe UI Variable'` in step 1; substitute it literally, including spaces. Font size 10.5 approximates Windows 11's 9pt at 100% scaling.

### 7b. ArcMenu and Dash to Panel

```bash
# ArcMenu: Windows 11 layout + Start logo
dconf write /org/gnome/shell/extensions/arcmenu/menu-layout "'11'"
dconf write /org/gnome/shell/extensions/arcmenu/menu-button-icon \
  "'$HOME/.local/share/icons/win11-start-button.svg'"

# ArcMenu defaults to one button on the primary panel only; with Dash to
# Panel this puts a Start button on every display's taskbar.
dconf write /org/gnome/shell/extensions/arcmenu/multi-monitor "true"
```

`menu-layout` is global, so every ArcMenu instance uses the Windows 11 menu; `multi-monitor` controls whether the non-primary panels get an instance at all. Without it the external displays show a taskbar with no Start button.

Dash to Panel 74 stores its settings per **logical** monitor, keyed `<vendor>-<serial>` of the first physical monitor backing it. Discover every display id Mutter reports, then write the same taskbar layout for each id — this works with one display or several. The query lists physical monitors too, so the built-in panel is included even while the lid is closed; that entry is what makes the laptop display keep the same layout when the external displays are disconnected:

```bash
mapfile -t MONITOR_IDS < <(
  gdbus call --session --dest org.gnome.Mutter.DisplayConfig \
    --object-path /org/gnome/Mutter/DisplayConfig \
    --method org.gnome.Mutter.DisplayConfig.GetCurrentState \
    | grep -oE "\('[A-Za-z0-9-]+', '[A-Z]{3}', '[^']*', '[^']*'\)" \
    | sed -E "s/\('[A-Za-z0-9-]+', '([A-Z]{3})', '[^']*', '([^']*)'\)/\1-\2/" \
    | sort -u
)
printf 'Detected monitor ids:\n'
printf '  %s\n' "${MONITOR_IDS[@]}"
if [ ${#MONITOR_IDS[@]} -eq 0 ]; then
  echo "No monitor ids detected — check the DisplayConfig call before continuing." >&2
fi

# Merge one entry per detected display into the existing maps (do not
# replace them), so displays seeded earlier keep their layout — e.g. running
# this undocked does not drop the external panels. Zones: Start + app icons
# as one centered group, tray on the right. For a left-aligned taskbar
# (Start far left, Windows 11's "Left" alignment option), use "stackedTL"
# for leftBox and taskbar. The settings MUST be monitor-keyed
# objects whose values are ARRAYS (schema type "s", hence the outer single
# quotes); a bare array crashes the extension and empties the panel.
python3 -I - "${MONITOR_IDS[@]}" <<'PY'
import json, subprocess, sys

BASE = '/org/gnome/shell/extensions/dash-to-panel'
ELEMENTS = [
    {"element": "showAppsButton", "visible": False, "position": "stackedTL"},
    {"element": "activitiesButton", "visible": False, "position": "stackedTL"},
    {"element": "leftBox", "visible": True, "position": "centerMonitor"},
    {"element": "taskbar", "visible": True, "position": "centerMonitor"},
    {"element": "centerBox", "visible": True, "position": "stackedBR"},
    {"element": "rightBox", "visible": True, "position": "stackedBR"},
    {"element": "dateMenu", "visible": True, "position": "stackedBR"},
    {"element": "systemMenu", "visible": True, "position": "stackedBR"},
    {"element": "desktopButton", "visible": True, "position": "stackedBR"},
]

def read(key):
    out = subprocess.check_output(['dconf', 'read', key], text=True).strip()
    return json.loads(out[1:-1]) if out else {}

def write(key, value):
    data = json.dumps(value, separators=(',', ':'))
    subprocess.check_call(['dconf', 'write', key, "'" + data + "'"])

positions = read(BASE + '/panel-element-positions')
sizes = read(BASE + '/panel-sizes')
for mid in sys.argv[1:]:
    positions[mid] = ELEMENTS
    sizes[mid] = 48

write(BASE + '/panel-element-positions', positions)
write(BASE + '/panel-sizes', sizes)
print('Configured:', ', '.join(sorted(sys.argv[1:])))
PY

# Taskbar and favorites on every display; element-position edits in the
# preferences UI are mirrored across displays.
dconf write /org/gnome/shell/extensions/dash-to-panel/multi-monitors "true"
dconf write /org/gnome/shell/extensions/dash-to-panel/show-favorites-all-monitors "true"
dconf write /org/gnome/shell/extensions/dash-to-panel/panel-element-positions-monitors-sync "true"

# Windows 11-style running underline
dconf write /org/gnome/shell/extensions/dash-to-panel/dot-style-focused "'METRO'"
dconf write /org/gnome/shell/extensions/dash-to-panel/dot-style-unfocused "'METRO'"
```

#### Taskbar acrylic tint

`win11-theme` (step 4) gives the taskbar the Windows 11 acrylic tint on every switch: `#F3F3F3` at 95% opacity in light mode, `#202020` at 95% in dark and mixed. It also sets these Blur My Shell keys:

- `panel override-background false` — required. With it on, BMS adds its `light-panel` class; under the light shell theme Fluent applies `color: rgba(255, 255, 255, 0.7) !important` to every panel button, i.e. white clock/tray text on a light taskbar. Dash to Panel's inline background beats the class anyway, so the class only breaks the text.
- `panel pipeline-auto-mode true` — otherwise every mode uses BMS's default pipeline, which multiplies the blurred backdrop's brightness by 0.6. The light pipeline uses brightness 1.0 plus a white overlay.
- `popup override-background` — `true` in light/dark, `false` in mixed. BMS chooses its popup style from `color-scheme`, which stays `prefer-light` in mixed mode; leaving it on would force the light popup background over Fluent Dark and ArcMenu would stay white.

In mixed mode the shell theme is Fluent Dark, so the panel text and status icons are white from the theme while GTK apps, titlebars and the Win11 app icons remain light. The rest of the shell chrome (date/system menus, notifications) follows the dark shell theme.

At 0.95 opacity the taskbar is nearly opaque, like Windows 11 acrylic over a dark wallpaper; over the light Bloom wallpaper it stays close to `#F3F3F3`. Lower `trans-panel-opacity` to 0.90 for more wallpaper colour, or raise it to 1.0 for a solid taskbar. These keys are written by `win11-theme`, so switch modes with that instead of editing them directly.

Display choices:

- **1 or more displays, same layout:** the commands above; the taskbar and a Start button are shown on every display.
- **Single display only:** set Dash to Panel's `multi-monitors` to `false` (ArcMenu's `multi-monitor` can stay `true` — with one panel it still shows a single button).
- **Start on the primary display only:** set ArcMenu's `multi-monitor` to `false` and leave Dash to Panel's `multi-monitors` at `true`.
- **Per-display window lists:** set `isolate-monitors` to `true` so each taskbar shows only that display's windows.
- **Different layout per display:** set `panel-element-positions-monitors-sync` to `false`, then adjust each display in Dash to Panel preferences.
- **Added or rearranged displays later:** the automatic sync service in step 7g seeds a new display id within about a second; the manual block above is only the initial seed or a fallback.

Panel position changes apply live.

### 7c. Notifications — bottom-right, slide in from the right

```bash
dconf write /org/gnome/shell/extensions/notification-banner-reloaded/anchor-horizontal "1"   # 0 left / 1 right / 2 center
dconf write /org/gnome/shell/extensions/notification-banner-reloaded/anchor-vertical "1"     # 0 top / 1 bottom / 2 center
dconf write /org/gnome/shell/extensions/notification-banner-reloaded/animation-direction "1" # 0 left / 1 right / 2 top / 3 bottom
dconf write /org/gnome/shell/extensions/notification-banner-reloaded/padding-vertical "56"   # clears the 48px taskbar + 8px gap
dconf write /org/gnome/shell/extensions/notification-banner-reloaded/padding-horizontal "12"
```

If banners still appear at the top, the extension is not running — check its state (1 = ENABLED, 4 = OUT_OF_DATE) in step 11 and re-apply the step 6 metadata bump.

### 7d. Taskbar right-click menu — Mission Center

```bash
# mission-center comes from step 0 (optional entry)
# LLM: run this block only when <INSTALL_MISSION_CENTER> is yes
dconf write /org/gnome/shell/extensions/dash-to-panel/panel-context-menu-commands "['missioncenter']"
dconf write /org/gnome/shell/extensions/dash-to-panel/panel-context-menu-titles   "['Mission Center']"
```

The two arrays must stay the same length or the whole list is ignored. Commands must be on `$PATH` (undiscovered entries are silently hidden) and are split on spaces, so use a bare binary name. If `missioncenter` is missing, install `mission-center` from step 0.

### 7e. Pin the enabled-extension list

Write the complete list before the logout; this **replaces** the current list, so merge anything else you want to keep:

```bash
# <FOCUS_BORDER_UUID> defaults to focus-border@win11.local.
# Never use the user's username, email address, or hostname in this UUID.
dconf write /org/gnome/shell/enabled-extensions "['user-theme@gnome-shell-extensions.gcampax.github.com', 'blur-my-shell@aunetx', 'arcmenu@arcmenu.com', 'dash-to-panel@jderose9.github.com', 'notification-banner-reloaded@marcinjakubowski.github.com', 'no-overview@fthx', 'appindicatorsupport@rgcjonas.gmail.com', 'tilingshell@ferrarodomenico.com', '<FOCUS_BORDER_UUID>']"
```

Unknown UUIDs are ignored, so listing `<FOCUS_BORDER_UUID>` before step 9 installs it is harmless.

### 7f. Browser PWA icons — Chrome/Edge under Wayland

**LLM: run this section only when `<INSTALL_PWA_FIX>` is `yes`; it rewrites browser-generated desktop entries.**

Chromium-based browsers write the **X11** WM class into the desktop entries they generate for installed web apps (`StartupWMClass=crx_<app-id>`), but under Wayland the window's `app_id` is the desktop file stem — `chrome-<app-id>-<Profile>` or `msedge-<app-id>-<Profile>`, optionally behind a Flatpak prefix (`com.google.Chrome.flextop.`, `com.microsoft.Edge.flextop.`). GNOME Shell matches the app_id against `StartupWMClass` first and does not fall back to the desktop file ID, so the PWA window groups under the browser and Dash to Panel shows the browser icon instead of the PWA's.

Install a fixer that rewrites `StartupWMClass` to the Wayland app_id and repairs a dead absolute `Icon=` path from the browser's hicolor PNG:

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/pwa-icon-fix <<'PY'
#!/usr/bin/env python3
"""Fix GNOME Wayland app matching for Chrome/Edge PWA desktop entries.

Chrome and Edge write the X11 WM_CLASS into StartupWMClass (crx_<app-id>,
sometimes crx__<app-id>), but on Wayland the window's app_id is the desktop
file stem: chrome-<app-id>-<Profile> or msedge-<app-id>-<Profile>, optionally
behind a Flatpak prefix (com.google.Chrome.flextop. /
com.microsoft.Edge.flextop.). GNOME Shell matches the Wayland app_id against
StartupWMClass first and never falls back to the desktop file ID, so the PWA
window groups under the browser and Dash to Panel shows the browser icon.

This script rewrites StartupWMClass to the Wayland app_id. It also repairs an
Icon= absolute path that no longer exists when the browser's hicolor PNG is
present. Only entries whose current value starts with crx_ are touched unless
--force is given.

Usage: pwa-icon-fix [--dry-run] [--quiet] [--force] [--dir DIR]

Close/reopen an affected PWA window afterwards: GNOME caches the window->app
association at window creation.
"""
from __future__ import annotations

import argparse
import os
import re
import shutil
import subprocess
import sys
import tempfile
from pathlib import Path

FLATPAK_PREFIXES = ('com.google.Chrome.flextop.', 'com.microsoft.Edge.flextop.')
APP_PREFIXES = ('chrome-', 'msedge-')
HICOLOR_SIZES = ('512x512', '256x256', '128x128', '64x64', '48x48', '32x32')
GROUP_RE = re.compile(r'^\s*\[(.+?)\]\s*$')
EXEC_RE = re.compile(r'^\s*Exec\s*=')
BAD_WMCLASS_RE = re.compile(r'^crx_', re.IGNORECASE)


def expected_app_id(stem: str) -> str | None:
    """Return the Wayland app_id for a PWA desktop file stem, or None."""
    if stem.startswith(APP_PREFIXES):
        return stem
    for prefix in FLATPAK_PREFIXES:
        if stem.startswith(prefix):
            rest = stem[len(prefix):]
            if rest.startswith(APP_PREFIXES):
                return rest
    return None


def hicolor_icon(app_id: str) -> Path | None:
    data_home = Path(os.environ.get('XDG_DATA_HOME') or Path.home() / '.local' / 'share')
    for size in HICOLOR_SIZES:
        candidate = data_home / 'icons' / 'hicolor' / size / 'apps' / f'{app_id}.png'
        if candidate.is_file():
            return candidate
    return None


def group_bounds(lines: list[str], name: str = 'Desktop Entry') -> tuple[int, int] | None:
    start = None
    for i, line in enumerate(lines):
        m = GROUP_RE.match(line)
        if not m:
            continue
        if start is not None:
            return start, i
        if m.group(1).strip() == name:
            start = i
    if start is None:
        return None
    return start, len(lines)


def get_value(lines: list[str], start: int, end: int, key: str) -> str | None:
    pattern = re.compile(r'^\s*' + re.escape(key) + r'\s*=\s*(.*?)\s*$')
    for line in lines[start + 1:end]:
        m = pattern.match(line)
        if m:
            return m.group(1)
    return None


def set_value(lines: list[str], start: int, end: int, key: str, value: str) -> str | None:
    """Set key=value in the group; return the old value or None if inserted."""
    pattern = re.compile(
        r'^(?P<lead>\s*' + re.escape(key) + r'\s*=\s*)(?P<value>.*?)'
        r'(?P<nl>\r?\n)?$')
    for i in range(start + 1, end):
        m = pattern.match(lines[i])
        if m:
            old = m.group('value')
            nl = m.group('nl') or '\n'
            lines[i] = f'{key}={value}{nl}'
            return old
    insert_at = start + 1
    for i in range(start + 1, end):
        if EXEC_RE.match(lines[i]):
            insert_at = i + 1
    lines.insert(insert_at, f'{key}={value}\n')
    return None


def write_atomic(path: Path, lines: list[str]) -> None:
    st = path.stat()
    fd, tmp = tempfile.mkstemp(prefix=path.name + '.', dir=path.parent)
    try:
        with os.fdopen(fd, 'w', encoding='utf-8', errors='surrogateescape',
                       newline='') as f:
            f.writelines(lines)
        os.chmod(tmp, st.st_mode)
        os.replace(tmp, path)
    except BaseException:
        try:
            os.unlink(tmp)
        except OSError:
            pass
        raise


def fix_entry(path: Path, force: bool, dry_run: bool) -> tuple[list[str], list[str]]:
    app_id = expected_app_id(path.name[:-len('.desktop')])
    if app_id is None:
        return [], []

    with open(path, encoding='utf-8', errors='surrogateescape', newline='') as f:
        lines = f.read().splitlines(keepends=True)

    bounds = group_bounds(lines)
    if bounds is None:
        return [], [f'{path.name}: no [Desktop Entry] group, skipped']
    start, end = bounds
    changes: list[str] = []
    warnings: list[str] = []

    current = get_value(lines, start, end, 'StartupWMClass')
    if current != app_id:
        if current is None:
            changes.append(f'StartupWMClass (missing) -> {app_id}')
            set_value(lines, start, end, 'StartupWMClass', app_id)
        elif force or BAD_WMCLASS_RE.match(current):
            changes.append(f'StartupWMClass {current} -> {app_id}')
            set_value(lines, start, end, 'StartupWMClass', app_id)
        else:
            warnings.append(
                f'{path.name}: StartupWMClass={current} != {app_id}; '
                f'left alone (use --force to override)')

    icon = get_value(lines, start, end, 'Icon')
    if icon and '/' in icon:
        icon_path = Path(os.path.expanduser(icon))
        if not icon_path.is_file():
            fallback = hicolor_icon(app_id)
            if fallback is not None:
                changes.append(f'Icon {icon} -> {fallback}')
                set_value(lines, start, end, 'Icon', str(fallback))
            else:
                warnings.append(
                    f'{path.name}: Icon {icon} is missing and no hicolor '
                    f'{app_id}.png was found')

    if changes and not dry_run:
        write_atomic(path, lines)
    return changes, warnings


def main() -> int:
    parser = argparse.ArgumentParser(
        description='Fix StartupWMClass/Icon in Chrome and Edge PWA desktop '
                    'entries so GNOME Wayland matches the PWA app.')
    parser.add_argument('--dry-run', action='store_true',
                        help='report changes without writing files')
    parser.add_argument('--quiet', action='store_true',
                        help='only print entries that were fixed')
    parser.add_argument('--force', action='store_true',
                        help='also replace a StartupWMClass that is not crx_*')
    parser.add_argument('--dir', type=Path, default=None,
                        help='applications directory (default: XDG data dir)')
    args = parser.parse_args()

    data_home = Path(os.environ.get('XDG_DATA_HOME') or Path.home() / '.local' / 'share')
    app_dir = args.dir or data_home / 'applications'
    if not app_dir.is_dir():
        print(f'not a directory: {app_dir}', file=sys.stderr)
        return 1

    fixed = 0
    ok = 0
    failed = 0
    changed_any = False
    for path in sorted(app_dir.glob('*.desktop')):
        if expected_app_id(path.name[:-len('.desktop')]) is None:
            continue
        try:
            changes, warnings = fix_entry(path, args.force, args.dry_run)
        except OSError as e:
            print(f'{path.name}: {e}', file=sys.stderr)
            failed += 1
            continue
        for warning in warnings:
            print(warning, file=sys.stderr)
        if changes:
            fixed += 1
            changed_any = True
            prefix = 'would fix' if args.dry_run else 'fixed'
            print(f'{prefix} {path.name}: ' + '; '.join(changes))
        else:
            ok += 1

    if changed_any and not args.dry_run:
        udb = shutil.which('update-desktop-database')
        if udb:
            subprocess.run([udb, str(app_dir)],
                           stdout=subprocess.DEVNULL,
                           stderr=subprocess.DEVNULL, check=False)

    if not args.quiet and not args.dry_run:
        print(f'{fixed} fixed, {ok} already correct')
        if fixed:
            print('Close and reopen the affected PWA windows to refresh the '
                  'window->app association.')
    return 1 if failed else 0


if __name__ == '__main__':
    sys.exit(main())
PY
chmod +x ~/.local/bin/pwa-icon-fix

pwa-icon-fix --dry-run   # preview
pwa-icon-fix             # apply
```

Then install a systemd user path unit so the fix re-applies whenever a browser rewrites a PWA entry — Chrome and Edge regenerate these files on PWA updates and reinstalls, reverting the fix:

```bash
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/pwa-icon-fix.service <<'EOF'
[Unit]
Description=Fix browser PWA desktop entries for Wayland app matching

[Service]
Type=oneshot
ExecStart=%h/.local/bin/pwa-icon-fix --quiet
EOF
cat > ~/.config/systemd/user/pwa-icon-fix.path <<'EOF'
[Unit]
Description=Watch browser PWA desktop entries for rewrites

[Path]
PathModified=%h/.local/share/applications
Unit=pwa-icon-fix.service

[Install]
WantedBy=default.target
EOF
systemctl --user daemon-reload
systemctl --user enable --now pwa-icon-fix.path
systemctl --user status pwa-icon-fix.path --no-pager
```

- The script only touches recognized PWA entries (`chrome-*`, `msedge-*`, and the Flatpak prefixes above). A `StartupWMClass` value that does not start with `crx_` is reported and left alone unless `--force` is passed.
- Flags: `--dry-run` previews, `--quiet` prints only fixes (used by the unit), `--force` overrides a custom class, `--dir DIR` targets another applications directory.
- GNOME caches the window→app association until the window is recreated: close and reopen the PWA (restart the browser if the window existed before the fix) after `pwa-icon-fix` reports a change. No logout is needed.
- Check `systemctl --user status pwa-icon-fix.service` if an icon reverts; the path unit runs the fixer within seconds of a desktop-entry change.

### 7g. Automatic per-display taskbar sync

A monitor id missing from `panel-element-positions` falls back to Dash to Panel's built-in layout (Start/Activities far left), and Dash to Panel never writes that fallback back to dconf. `win11-taskbar-sync` closes that gap: it mirrors Dash to Panel's id derivation, watches Mutter's `MonitorsChanged` signal, and merges the Windows 11 template into `panel-element-positions` and `panel-sizes` for every connected display. It never deletes ids, so layouts for docked, undocked, lid-closed, and mirrored displays survive.

Install the watcher and its systemd user service:

```bash
mkdir -p ~/.local/bin ~/.config/systemd/user
cat > ~/.local/bin/win11-taskbar-sync <<'PY'
#!/usr/bin/env python3
"""Keep the Windows 11 Dash to Panel layout seeded for every connected display.

Dash to Panel 74 keys its per-monitor settings by `<vendor>-<serial>` of the
first physical monitor behind each active logical monitor. An id it has never
seen falls back in memory to its built-in layout (Start/Activities far left)
and is never written back, so a newly connected display shows the wrong
taskbar until something seeds its id.

This tool mirrors Dash to Panel's id derivation, merges the Windows 11
template into the JSON settings maps for every detected display, and never
deletes ids. It can run once (status/apply) or as a systemd user service that
watches Mutter's org.gnome.Mutter.DisplayConfig MonitorsChanged signal.

Usage:
  win11-taskbar-sync status               # displays, ids, seeded/missing, flags
  win11-taskbar-sync apply --dry-run      # show the planned changes, write nothing
  win11-taskbar-sync apply                # seed missing ids only
  win11-taskbar-sync apply --force        # reset currently detected ids
  win11-taskbar-sync watch [-v]           # apply once, then react to hotplug
"""

from __future__ import annotations

import argparse
import json
import os
import signal
import sys
import time
from dataclasses import dataclass
from pathlib import Path

import gi

gi.require_version("Gio", "2.0")
gi.require_version("GLib", "2.0")
gi.require_version("GLibUnix", "2.0")
from gi.repository import Gio, GLib, GLibUnix

APP = "win11-taskbar-sync"

DTP_UUID = "dash-to-panel@jderose9.github.com"
ARC_UUID = "arcmenu@arcmenu.com"
DTP_SCHEMA_ID = "org.gnome.shell.extensions.dash-to-panel"
ARC_SCHEMA_ID = "org.gnome.shell.extensions.arcmenu"

EXTENSION_DIR = Path.home() / ".local/share/gnome-shell/extensions"
DTP_SCHEMA_DIR = EXTENSION_DIR / DTP_UUID / "schemas"
ARC_SCHEMA_DIR = EXTENSION_DIR / ARC_UUID / "schemas"

POSITIONS_KEY = "panel-element-positions"
SIZES_KEY = "panel-sizes"
PANEL_SIZE = 48

DISPLAYCONFIG_NAME = "org.gnome.Mutter.DisplayConfig"
DISPLAYCONFIG_PATH = "/org/gnome/Mutter/DisplayConfig"
DISPLAYCONFIG_IFACE = "org.gnome.Mutter.DisplayConfig"

DBUS_TIMEOUT_MS = 5000
DEBOUNCE_MS = 800
CONFIRM_SECONDS = 2
RETRY_MAX_SECONDS = 30

_state_home = os.environ.get("XDG_STATE_HOME")
STATE_DIR = (
    Path(_state_home) if _state_home else Path.home() / ".local/state"
) / APP

# The Windows 11 layout used by setup step 7b: Start and app icons in one
# centered group, tray on the right. Order matters to Dash to Panel.
ELEMENTS = [
    {"element": "showAppsButton", "visible": False, "position": "stackedTL"},
    {"element": "activitiesButton", "visible": False, "position": "stackedTL"},
    {"element": "leftBox", "visible": True, "position": "centerMonitor"},
    {"element": "taskbar", "visible": True, "position": "centerMonitor"},
    {"element": "centerBox", "visible": True, "position": "stackedBR"},
    {"element": "rightBox", "visible": True, "position": "stackedBR"},
    {"element": "dateMenu", "visible": True, "position": "stackedBR"},
    {"element": "systemMenu", "visible": True, "position": "stackedBR"},
    {"element": "desktopButton", "visible": True, "position": "stackedBR"},
]


class ToolError(Exception):
    """A user-facing, non-crash error."""


@dataclass(frozen=True)
class Monitor:
    connector: str
    vendor: str
    product: str
    serial: str

    @property
    def stable_id(self) -> str | None:
        if self.vendor and self.serial:
            return f"{self.vendor}-{self.serial}"
        return None


@dataclass(frozen=True)
class LogicalMonitor:
    index: int
    primary: bool
    physical: tuple[Monitor, ...]


@dataclass
class DisplayState:
    monitors: list[Monitor]
    logical: list[LogicalMonitor]


@dataclass(frozen=True)
class IdEntry:
    id: str
    source: str
    description: str


@dataclass(frozen=True)
class Change:
    key: str
    monitor_id: str
    action: str  # "add" or "rewrite"


def log(message: str) -> None:
    print(f"{APP}: {message}", file=sys.stderr, flush=True)


def template() -> list[dict]:
    return [dict(element) for element in ELEMENTS]


def load_settings(schema_dir: Path, schema_id: str) -> Gio.Settings:
    compiled = schema_dir / "gschemas.compiled"
    if not compiled.is_file():
        raise ToolError(f"compiled schema not found: {compiled}")
    source = Gio.SettingsSchemaSource.new_from_directory(
        str(schema_dir), Gio.SettingsSchemaSource.get_default(), False
    )
    schema = source.lookup(schema_id, True) if source is not None else None
    if schema is None:
        raise ToolError(f"schema {schema_id} not found in {schema_dir}")
    return Gio.Settings.new_full(schema, None, None)


def read_json_map(settings: Gio.Settings, key: str) -> dict:
    raw = settings.get_string(key)
    if not raw:
        return {}
    try:
        value = json.loads(raw)
    except json.JSONDecodeError as error:
        raise ToolError(f"{key} is not valid JSON: {error}") from error
    if not isinstance(value, dict):
        raise ToolError(
            f"{key} must be a JSON object, got {type(value).__name__}"
        )
    return value


def write_json_map(settings: Gio.Settings, key: str, value: dict) -> None:
    settings.set_string(key, json.dumps(value, separators=(",", ":")))


def make_proxy(bus: Gio.DBusConnection | None = None) -> Gio.DBusProxy:
    flags = Gio.DBusProxyFlags.DO_NOT_LOAD_PROPERTIES
    if bus is None:
        return Gio.DBusProxy.new_for_bus_sync(
            Gio.BusType.SESSION,
            flags,
            None,
            DISPLAYCONFIG_NAME,
            DISPLAYCONFIG_PATH,
            DISPLAYCONFIG_IFACE,
            None,
        )
    return Gio.DBusProxy.new_sync(
        bus,
        flags,
        None,
        DISPLAYCONFIG_NAME,
        DISPLAYCONFIG_PATH,
        DISPLAYCONFIG_IFACE,
        None,
    )


def read_display_state(proxy: Gio.DBusProxy) -> DisplayState:
    try:
        reply = proxy.call_sync(
            "GetCurrentState",
            None,
            Gio.DBusCallFlags.NONE,
            DBUS_TIMEOUT_MS,
            None,
        )
    except GLib.Error as error:
        raise ToolError(f"GetCurrentState failed: {error.message}") from error

    _serial, monitors_raw, logical_raw, _properties = reply.unpack()

    monitors = [Monitor(*spec) for spec, _modes, _props in monitors_raw]

    logical = []
    for index, entry in enumerate(logical_raw):
        _x, _y, _scale, _transform, primary, physical_raw, _props = entry
        physical = tuple(Monitor(*spec) for spec in physical_raw)
        logical.append(
            LogicalMonitor(index=index, primary=bool(primary), physical=physical)
        )

    return DisplayState(monitors=monitors, logical=logical)


def derive_ids(state: DisplayState) -> list[IdEntry]:
    """Mirror Dash to Panel's monitor-id derivation, plus connected-but-off ids.

    Dash to Panel 74 uses the first physical monitor behind each active logical
    monitor, prefers `<vendor>-<serial>`, and falls back to the connector name
    and then the logical index on duplicates. This function reproduces that
    order exactly, then adds every connected monitor's stable id so displays
    that are off (lid closed) or mirrored are pre-seeded too.
    """
    active_connectors = {
        monitor.connector
        for logical in state.logical
        for monitor in logical.physical
    }

    entries: list[IdEntry] = []
    used: set[str] = set()

    for logical in state.logical:
        if logical.physical:
            first = logical.physical[0]
            connector = first.connector
            monitor_id = str(logical.index)
            if first.vendor and first.serial:
                monitor_id = f"{first.vendor}-{first.serial}"
            if monitor_id in used:
                if connector and connector not in used:
                    monitor_id = connector
                else:
                    monitor_id = str(logical.index)
            description = (
                f"logical {logical.index} ({connector}"
                f"{', primary' if logical.primary else ''})"
            )
        else:
            monitor_id = str(logical.index)
            description = f"logical {logical.index} (no physical monitor)"
            log(
                f"warning: logical monitor {logical.index} has no physical "
                "monitor"
            )

        used.add(monitor_id)
        entries.append(IdEntry(monitor_id, "logical", description))

    for monitor in state.monitors:
        stable = monitor.stable_id
        if stable is None:
            log(
                f"warning: {monitor.connector} has no stable vendor/serial; "
                "not pre-seeding it"
            )
            continue
        if stable in used:
            continue
        used.add(stable)
        state_text = (
            "active"
            if monitor.connector in active_connectors
            else "connected, inactive"
        )
        entries.append(
            IdEntry(stable, "physical", f"{monitor.connector} ({state_text})")
        )

    return entries


def plan_changes(
    settings: Gio.Settings, state: DisplayState, force: bool = False
) -> tuple[
    list[IdEntry],
    list[Change],
    dict,
    dict,
    dict,
    dict,
]:
    positions = read_json_map(settings, POSITIONS_KEY)
    sizes = read_json_map(settings, SIZES_KEY)
    new_positions = dict(positions)
    new_sizes = dict(sizes)

    entries = derive_ids(state)
    changes: list[Change] = []

    for entry in entries:
        monitor_id = entry.id

        if monitor_id not in new_positions:
            new_positions[monitor_id] = template()
            changes.append(Change(POSITIONS_KEY, monitor_id, "add"))
        elif force and new_positions[monitor_id] != ELEMENTS:
            new_positions[monitor_id] = template()
            changes.append(Change(POSITIONS_KEY, monitor_id, "rewrite"))

        if monitor_id not in new_sizes:
            new_sizes[monitor_id] = PANEL_SIZE
            changes.append(Change(SIZES_KEY, monitor_id, "add"))
        elif force and new_sizes[monitor_id] != PANEL_SIZE:
            new_sizes[monitor_id] = PANEL_SIZE
            changes.append(Change(SIZES_KEY, monitor_id, "rewrite"))

    return entries, changes, positions, sizes, new_positions, new_sizes


def write_backup(positions: dict, sizes: dict) -> None:
    stamp = time.strftime("%Y%m%d-%H%M%S")
    backup_dir = STATE_DIR / f"backup-{stamp}"
    backup_dir.mkdir(parents=True, exist_ok=True)
    (backup_dir / f"{POSITIONS_KEY}.json").write_text(
        json.dumps(positions, indent=2) + "\n", encoding="utf-8"
    )
    (backup_dir / f"{SIZES_KEY}.json").write_text(
        json.dumps(sizes, indent=2) + "\n", encoding="utf-8"
    )
    log(f"backup written to {backup_dir}")


def perform_apply(
    settings: Gio.Settings,
    changes: list[Change],
    positions: dict,
    sizes: dict,
    new_positions: dict,
    new_sizes: dict,
    force: bool,
) -> None:
    if not changes:
        return
    if force:
        write_backup(positions, sizes)
    if new_positions != positions:
        write_json_map(settings, POSITIONS_KEY, new_positions)
    if new_sizes != sizes:
        write_json_map(settings, SIZES_KEY, new_sizes)
    settings.sync()


def cmd_status(_args: argparse.Namespace) -> int:
    dtp = load_settings(DTP_SCHEMA_DIR, DTP_SCHEMA_ID)
    state = read_display_state(make_proxy())
    entries = derive_ids(state)
    positions = read_json_map(dtp, POSITIONS_KEY)
    sizes = read_json_map(dtp, SIZES_KEY)

    print("Mutter displays:")
    active = {
        monitor.connector
        for logical in state.logical
        for monitor in logical.physical
    }
    if not state.monitors:
        print("  (none)")
    for monitor in state.monitors:
        state_text = (
            "active" if monitor.connector in active else "connected, inactive"
        )
        stable = monitor.stable_id or "no stable id"
        print(
            f"  {monitor.connector:<8} {monitor.vendor:<4} "
            f"{monitor.product:<20} serial={monitor.serial or '-':<16} "
            f"[{state_text}] id={stable}"
        )

    print("\nLogical monitors:")
    if not state.logical:
        print("  (none)")
    for logical in state.logical:
        connectors = ", ".join(m.connector for m in logical.physical) or "?"
        suffix = "  primary" if logical.primary else ""
        print(f"  [{logical.index}] {connectors}{suffix}")

    print("\nDash to Panel ids:")
    detected: set[str] = set()
    missing: list[str] = []
    for entry in entries:
        detected.add(entry.id)
        if entry.id not in positions:
            position_state = "MISSING"
        elif positions[entry.id] == ELEMENTS:
            position_state = "seeded"
        else:
            position_state = "seeded (custom)"

        if entry.id not in sizes:
            size_state = "MISSING"
        elif sizes[entry.id] == PANEL_SIZE:
            size_state = "seeded"
        else:
            size_state = f"seeded ({sizes[entry.id]}px)"

        if entry.id not in positions or entry.id not in sizes:
            missing.append(entry.id)

        print(
            f"  {entry.id:<28} positions={position_state:<18} "
            f"sizes={size_state:<14} {entry.source}: {entry.description}"
        )

    stale = sorted((set(positions) | set(sizes)) - detected)
    if stale:
        print("\nRetained ids for displays not currently detected (not pruned):")
        for monitor_id in stale:
            print(f"  {monitor_id}")

    print("\nProfile flags:")
    for key in (
        "multi-monitors",
        "show-favorites-all-monitors",
        "panel-element-positions-monitors-sync",
    ):
        value = dtp.get_boolean(key)
        verdict = "OK" if value else "WARNING (expected true)"
        print(f"  {key}={str(value).lower():<5} {verdict}")

    try:
        arc = load_settings(ARC_SCHEMA_DIR, ARC_SCHEMA_ID)
        value = arc.get_boolean("multi-monitor")
        verdict = "OK" if value else "WARNING (expected true)"
        print(f"  multi-monitor={str(value).lower():<5} {verdict}")
    except ToolError as error:
        print(f"  multi-monitor: unavailable ({error})")

    print()
    if missing:
        print(f"{len(missing)} display id(s) missing. Run: {APP} apply")
        return 1
    print("All detected display ids are seeded.")
    return 0


def cmd_apply(args: argparse.Namespace) -> int:
    dtp = load_settings(DTP_SCHEMA_DIR, DTP_SCHEMA_ID)
    state = read_display_state(make_proxy())
    _entries, changes, positions, sizes, new_positions, new_sizes = plan_changes(
        dtp, state, force=args.force
    )

    if not changes:
        print(
            "No changes: every detected display id already matches the "
            "Windows 11 template."
        )
        return 0

    if args.dry_run:
        for change in changes:
            print(f"Would {change.action} {change.key}[{change.monitor_id}]")
        print(f"\nDry run: {len(changes)} change(s) planned; nothing written.")
        return 0

    perform_apply(
        dtp, changes, positions, sizes, new_positions, new_sizes, args.force
    )
    for change in changes:
        past = "Added" if change.action == "add" else "Rewrote"
        print(f"{past} {change.key}[{change.monitor_id}]")
    print(
        f"\nApplied {len(changes)} change(s). "
        "Existing ids and values were preserved."
    )
    return 0


class Watcher:
    def __init__(self, settings: Gio.Settings, verbose: bool) -> None:
        self.settings = settings
        self.verbose = verbose
        self.loop = GLib.MainLoop()
        self.bus: Gio.DBusConnection | None = None
        self.proxy: Gio.DBusProxy | None = None
        self.debounce_id = 0
        self.confirm_id = 0
        self.retry_id = 0
        self.retry_delay = 1
        self.exit_code = 0

    def run(self) -> int:
        self.bus = Gio.bus_get_sync(Gio.BusType.SESSION, None)
        self.bus.connect("closed", self._on_bus_closed)
        self.proxy = make_proxy(self.bus)
        self.proxy.connect("g-signal", self._on_g_signal)

        GLibUnix.signal_add(
            GLib.PRIORITY_DEFAULT, signal.SIGTERM, self._on_terminate
        )
        GLibUnix.signal_add(
            GLib.PRIORITY_DEFAULT, signal.SIGINT, self._on_terminate
        )

        log("watching org.gnome.Mutter.DisplayConfig MonitorsChanged")
        self.reconcile("startup")
        self.loop.run()
        return self.exit_code

    def _on_g_signal(
        self,
        _proxy: Gio.DBusProxy,
        _sender_name: str,
        signal_name: str,
        _parameters: GLib.Variant,
    ) -> None:
        if signal_name != "MonitorsChanged":
            return
        if self.verbose:
            log("MonitorsChanged received")
        if self.debounce_id:
            GLib.source_remove(self.debounce_id)
        self.debounce_id = GLib.timeout_add(
            DEBOUNCE_MS, self._on_debounce
        )

    def _on_debounce(self) -> bool:
        self.debounce_id = 0
        if self.reconcile("monitors-changed"):
            if self.confirm_id:
                GLib.source_remove(self.confirm_id)
            self.confirm_id = GLib.timeout_add_seconds(
                CONFIRM_SECONDS, self._on_confirm
            )
        return GLib.SOURCE_REMOVE

    def _on_confirm(self) -> bool:
        self.confirm_id = 0
        self.reconcile("confirm")
        return GLib.SOURCE_REMOVE

    def _schedule_retry(self) -> None:
        if self.retry_id:
            return
        delay = self.retry_delay
        self.retry_delay = min(self.retry_delay * 2, RETRY_MAX_SECONDS)
        log(f"retrying in {delay}s")
        self.retry_id = GLib.timeout_add_seconds(delay, self._on_retry)

    def _on_retry(self) -> bool:
        self.retry_id = 0
        self.reconcile("retry")
        return GLib.SOURCE_REMOVE

    def reconcile(self, reason: str) -> bool:
        try:
            state = read_display_state(self.proxy)
            _entries, changes, positions, sizes, new_positions, new_sizes = (
                plan_changes(self.settings, state, force=False)
            )
            if changes:
                perform_apply(
                    self.settings,
                    changes,
                    positions,
                    sizes,
                    new_positions,
                    new_sizes,
                    force=False,
                )
                for change in changes:
                    log(
                        f"{reason}: {change.action} "
                        f"{change.key}[{change.monitor_id}]"
                    )
            elif self.verbose:
                log(f"{reason}: no changes")
            self.retry_delay = 1
            return True
        except Exception as error:  # keep the service alive on transient errors
            log(f"{reason}: reconcile failed: {error}")
            self._schedule_retry()
            return False

    def _on_bus_closed(
        self,
        _connection: Gio.DBusConnection,
        _remote_peer_vanished: bool,
        error: GLib.Error | None,
    ) -> None:
        reason = error.message if error is not None else "connection closed"
        log(f"session bus closed ({reason}); exiting so systemd can restart")
        self.exit_code = 1
        self.loop.quit()

    def _on_terminate(self) -> bool:
        log("termination requested")
        self.exit_code = 0
        self.loop.quit()
        return GLib.SOURCE_REMOVE


def cmd_watch(args: argparse.Namespace) -> int:
    settings = load_settings(DTP_SCHEMA_DIR, DTP_SCHEMA_ID)
    return Watcher(settings, args.verbose).run()


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog=APP,
        description=(
            "Keep the Windows 11 Dash to Panel layout seeded for every "
            "connected display."
        ),
        epilog=(
            "apply only adds missing monitor ids by default, preserving "
            "manual per-display tweaks. --force rewrites the template for "
            "currently detected ids and backs up the old maps under "
            "~/.local/state/win11-taskbar-sync/. Stale ids are never deleted."
        ),
    )
    subparsers = parser.add_subparsers(dest="command", required=True)

    status_parser = subparsers.add_parser(
        "status", help="show displays, ids, seeded/missing state, and flags"
    )
    status_parser.set_defaults(func=cmd_status)

    apply_parser = subparsers.add_parser(
        "apply", help="seed missing display ids"
    )
    apply_parser.add_argument(
        "--dry-run",
        action="store_true",
        help="show the planned changes and write nothing",
    )
    apply_parser.add_argument(
        "--force",
        action="store_true",
        help=(
            "rewrite the Windows 11 template for currently detected ids "
            "(stale ids are retained)"
        ),
    )
    apply_parser.set_defaults(func=cmd_apply)

    watch_parser = subparsers.add_parser(
        "watch", help="apply once, then react to MonitorsChanged"
    )
    watch_parser.add_argument(
        "-v",
        "--verbose",
        action="store_true",
        help="log signals and no-op reconciles",
    )
    watch_parser.set_defaults(func=cmd_watch)

    return parser


def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    try:
        return args.func(args)
    except ToolError as error:
        log(f"error: {error}")
        return 2
    except GLib.Error as error:
        log(f"D-Bus error: {error.message}")
        return 2
    except KeyboardInterrupt:
        return 130


if __name__ == "__main__":
    sys.exit(main())
PY
chmod +x ~/.local/bin/win11-taskbar-sync

cat > ~/.config/systemd/user/win11-taskbar-sync.service <<'EOF'
[Unit]
Description=Windows 11 per-display taskbar layout sync
PartOf=graphical-session.target
After=graphical-session.target
# Mutter may not own the DisplayConfig name yet when the session starts.
StartLimitIntervalSec=0

[Service]
Type=simple
Environment=PYTHONUNBUFFERED=1
ExecStart=%h/.local/bin/win11-taskbar-sync watch
Restart=on-failure
RestartSec=3

[Install]
WantedBy=graphical-session.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now win11-taskbar-sync.service
systemctl --user status win11-taskbar-sync.service --no-pager
journalctl --user -u win11-taskbar-sync -n 20 --no-pager
```

Usage:

```bash
win11-taskbar-sync status          # displays, derived ids, seeded/missing, flags
win11-taskbar-sync apply --dry-run # show the planned dconf changes
win11-taskbar-sync apply           # seed missing ids only
win11-taskbar-sync apply --force   # reset currently detected ids (backs up first)
win11-taskbar-sync watch -v        # foreground debug; the service runs this
```

`apply` is merge-only and preserves per-display tweaks. `--force` rewrites only currently detected ids and saves the old JSON maps under `~/.local/state/win11-taskbar-sync/`; ids for displays that are not connected are never deleted. The service debounces Mutter's signal (0.8 s), runs a confirmation reconcile 2 s later, and exits nonzero if the session bus disappears so systemd restarts it. `enable --now` starts it immediately; no logout is needed. On logout `graphical-session.target` stops it; on the next login it starts and reconciles automatically.

After a hotplug, `journalctl --user -u win11-taskbar-sync -f` shows the reconcile and `win11-taskbar-sync status` shows the derived ids. If this guide was copied together with its `win11-taskbar-sync/` folder, that folder contains the same files.

## 8. CJK fonts — regional fallback and +10% size (optional)

**LLM: run this section only when `<CJK_LANGUAGES>` is not `none`.** Use the languages and priority order collected in preflight P2. If the user does not need CJK UI text, skip to step 9.

Segoe UI Variable has no CJK glyphs. Without a config, fontconfig's automatic fallback can pick a wrong-region CJK font. This step pins the preferred Windows UI font for each selected language and makes CJK glyphs 10% larger than Latin. The enlargement is done by scaling the font files: fontconfig/Pango apply one size per text run, and per-family `size`/`matrix` edits are silently ignored by GTK apps, so a setting cannot do it.

The fallback requires the matching Microsoft fonts — Microsoft YaHei UI (zh-Hans), JhengHei UI (zh-Hant), Yu Gothic UI (ja), Malgun Gothic (ko) — installed by the ISO font route in step 1. Missing fonts are skipped. The AUR Segoe package does not include them; with `<FONT_ROUTE>=aur`, use the ISO route or skip this section.

### 8a. Build the scaled CJK fonts

Builds user-local `Microsoft YaHei UI Scaled`, `Microsoft JhengHei UI Scaled`, and `Malgun Gothic Scaled` families (Regular/Bold/Light, or Semilight for Malgun) into `~/.local/share/fonts/microsoft/scaled`; the originals stay untouched. `SCALE = 1.10` at the top of the script is the tuning knob. The `JOBS` list covers zh-Hans (YaHei), zh-Hant (JhengHei), and ko (Malgun); Yu Gothic (ja) is not scaled. Keep only the jobs for the user's selected languages, or leave the list intact — unreferenced families are harmless. To scale Yu Gothic, add its `Yu Gothic UI` faces to `JOBS` (pick the `Yu Gothic UI` face, not the plain `Yu Gothic` one).

```bash
mkdir -p ~/.local/share/win11-fontscale
cat > ~/.local/share/win11-fontscale/build_scaled_cjk.py <<'PY'
#!/usr/bin/env python3
"""Build +10% scaled derivatives of the Windows CJK UI fonts.

Technique: scale_upem() multiplies every outline/metric (and unitsPerEm) by
factor f; resetting head.unitsPerEm back to the original value leaves the
font with f-times larger design data at the same nominal point size.
Family/style names are renamed so the originals stay untouched.
Missing source fonts are skipped.
"""
import os

from fontTools.ttLib import TTFont
from fontTools.ttLib.scaleUpem import scale_upem
from fontTools.misc.fixedTools import otRound

SRC = os.path.expanduser('~/.local/share/fonts/microsoft')
OUT = os.path.join(SRC, 'scaled')
SCALE = 1.10
SUFFIX = ' Scaled'
PS_SUFFIX = 'Scaled'

# (source file, face index, sanity substring of family name, output file)
JOBS = [
    ('msyh.ttc',   1, 'YaHei UI',   'MicrosoftYaHeiUIScaled-Regular.ttf'),
    ('msyhbd.ttc', 1, 'YaHei UI',   'MicrosoftYaHeiUIScaled-Bold.ttf'),
    ('msyhl.ttc',  1, 'YaHei UI',   'MicrosoftYaHeiUIScaled-Light.ttf'),
    ('msjh.ttc',   1, 'JhengHei UI', 'MicrosoftJhengHeiUIScaled-Regular.ttf'),
    ('msjhbd.ttc', 1, 'JhengHei UI', 'MicrosoftJhengHeiUIScaled-Bold.ttf'),
    ('msjhl.ttc',  1, 'JhengHei UI', 'MicrosoftJhengHeiUIScaled-Light.ttf'),
    ('malgun.ttf',   0, 'Malgun Gothic', 'MalgunGothicScaled-Regular.ttf'),
    ('malgunbd.ttf', 0, 'Malgun Gothic', 'MalgunGothicScaled-Bold.ttf'),
    ('malgunsl.ttf', 0, 'Malgun Gothic', 'MalgunGothicScaled-Semilight.ttf'),
]

DROP_TABLES = ('DSIG', 'hdmx', 'LTSH', 'VDMX')


def rename(font):
    nt = font['name']
    updates = []
    for rec in nt.names:
        if rec.nameID not in (1, 3, 4, 6, 16, 18, 21):
            continue
        try:
            s = rec.toUnicode()
        except Exception:
            continue
        if not s:
            continue
        suffix = PS_SUFFIX if rec.nameID == 6 else SUFFIX
        updates.append((s + suffix, rec.nameID, rec.platformID,
                        rec.platEncID, rec.langID))
    for args in updates:
        nt.setName(*args)
    return len(updates)


def main():
    os.makedirs(OUT, exist_ok=True)
    for src, idx, want, outname in JOBS:
        path = os.path.join(SRC, src)
        if not os.path.exists(path):
            print(f'skip {src}: not installed')
            continue
        try:
            font = TTFont(path, fontNumber=idx)
        except Exception as e:
            print(f'skip {src}[{idx}]: {e}')
            continue
        fam = font['name'].getDebugName(1) or ''
        if want not in fam:
            print(f'skip {src}[{idx}]: unexpected family {fam!r}')
            font.close()
            continue
        upem = font['head'].unitsPerEm
        target = otRound(upem * SCALE)
        factor = target / upem
        scale_upem(font, target)
        font['head'].unitsPerEm = upem          # enlarge at same point size

        dropped = [t for t in DROP_TABLES if t in font]
        for t in dropped:
            del font[t]
        n_names = rename(font)

        out = os.path.join(OUT, outname)
        font.save(out)
        font.close()
        print(f'{src}[{idx}] {fam!r} upem={upem} scale={factor:.6f} '
              f'dropped={dropped} renamed={n_names} -> {outname} '
              f'({os.path.getsize(out)//1024} KiB)')


if __name__ == '__main__':
    main()
PY
python3 -I ~/.local/share/win11-fontscale/build_scaled_cjk.py
fc-cache -f ~/.local/share/fonts/microsoft/scaled/
```

### 8b. Fallback and sizing config

Write `~/.config/fontconfig/fonts.conf`. The `<test name="family">` must match `<UI_FONT_FAMILY>` exactly. Build the baseline family list in `<CJK_LANGUAGES>` order (highest priority first) using this mapping, and keep only the selected languages:

| Language tag | Scaled family (preferred) | Original fallback |
|---|---|---|
| `zh-cn` | `Microsoft YaHei UI Scaled` | `Microsoft YaHei UI` |
| `zh-tw`, `zh-hk` | `Microsoft JhengHei UI Scaled` | `Microsoft JhengHei UI` |
| `ja` | — (not scaled by 8a) | `Yu Gothic UI` |
| `ko` | `Malgun Gothic Scaled` | `Malgun Gothic` |

The XML below is a valid example with all four languages in tag order; **replace the baseline list with the user's priority order and delete the per-language blocks for languages they did not select**. For `zh-hk`, duplicate the `zh-tw` block and change the tag.

```xml
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
<fontconfig>
  <!-- Baseline for un-tagged CJK text. Order = most preferred first.
       Example order only: rebuild this list in <CJK_LANGUAGES> order.
       The * Scaled families are tried first; originals remain as fallback. -->
  <match target="pattern">
    <test name="family"><string><UI_FONT_FAMILY></string></test>
    <edit name="family" mode="append" binding="strong">
      <string>Yu Gothic UI</string>                   <!-- ja -->
      <string>Malgun Gothic Scaled</string>           <!-- ko, +10% -->
      <string>Malgun Gothic</string>
      <string>Microsoft YaHei UI Scaled</string>      <!-- zh-cn, +10% -->
      <string>Microsoft YaHei UI</string>
      <string>Microsoft JhengHei UI Scaled</string>   <!-- zh-tw / zh-hk, +10% -->
      <string>Microsoft JhengHei UI</string>
    </edit>
  </match>

  <!-- Per-language overrides for apps that tag text language.
       Keep only the blocks for <CJK_LANGUAGES>. -->
  <match target="pattern">
    <test name="lang"><string>zh-cn</string></test>
    <edit name="family" mode="prepend" binding="strong"><string>Microsoft YaHei UI Scaled</string></edit>
  </match>
  <match target="pattern">
    <test name="lang"><string>zh-tw</string></test>
    <edit name="family" mode="prepend" binding="strong"><string>Microsoft JhengHei UI Scaled</string></edit>
  </match>
  <match target="pattern">
    <test name="lang"><string>ja</string></test>
    <edit name="family" mode="prepend" binding="strong"><string>Yu Gothic UI</string></edit>
  </match>
  <match target="pattern">
    <test name="lang"><string>ko</string></test>
    <edit name="family" mode="prepend" binding="strong"><string>Malgun Gothic Scaled</string></edit>
  </match>
</fontconfig>
```

Verify:

```bash
fc-match '<UI_FONT_FAMILY>'                            # Segoe for Latin
fc-match -s '<UI_FONT_FAMILY>:charset=4e2d' | head -3  # selected zh family first, if selected
fc-match -s '<UI_FONT_FAMILY>:charset=d55c' | head -3  # Malgun Gothic Scaled first, if selected
```

Only run the charset checks for languages in `<CJK_LANGUAGES>`; `4e2d` is 中 (Chinese) and `d55c` is 한 (Korean).

Restart GTK/Chromium apps afterwards — they cache fonts and fontconfig state at startup; GNOME Shell picks up the new config at the next login. No `fc-cache -f` is needed for a config-only edit (8a already cached the new files). The design is exactly +10%; pixel snapping may round the rendered ink by a pixel depending on the display, so the visible gain is largest at larger sizes. Mixed Latin/CJK lines keep Segoe's line height. If the UI font changes, update `<UI_FONT_FAMILY>` in both the `font-name` settings and the `<test name="family">` string.

## 9. Active-window accent border — custom `focus-border` extension

GNOME has no native focused-window border. This local extension draws a 3px `#0969C8` rounded border around the focused window for non-GTK apps only (GTK apps get the same border from the Fluent CSS patched in step 2a; the Firefox family is skipped to avoid a double border). The border actor is stacked directly above the window group — below the taskbar, menus, overview, and notifications — and its drawing is clipped to the monitors' work areas, so it cannot paint over the Dash to Panel taskbar even when a window extends beneath it. Both Fluent Light and Dark carry the step 2a patch, so GTK windows keep the border in `dark`, `light`, and `mixed`. Chromium-based browsers include their client-side shadow in the Wayland buffer, so the extension applies the same 3px left / 2px top / 2px right / 4px bottom inset to Chrome/Chromium, Brave, Helium, Edge, Vivaldi, Opera, Yandex, Thorium, Iridium, and Slimjet, hugging the visible surface rather than the shadow's outer edge.

The extension UUID is `<FOCUS_BORDER_UUID>` (default `focus-border@win11.local`); substitute it in both paths and in `metadata.json`. This default contains no personal data — do not replace it with the user's username, email address, or hostname.

```bash
mkdir -p ~/.local/share/gnome-shell/extensions/<FOCUS_BORDER_UUID>
```

`~/.local/share/gnome-shell/extensions/<FOCUS_BORDER_UUID>/metadata.json`:

```json
{
  "uuid": "<FOCUS_BORDER_UUID>",
  "name": "Active Window Border (#0969C8)",
  "description": "Draws a 3px #0969C8 border around the focused window for non-GTK apps (Chrome, VLC, Electron, Qt). GTK apps get the same border from the patched Fluent theme CSS (step 2a).",
  "shell-version": ["51"],
  "version": 3,
  "url": ""
}
```

`~/.local/share/gnome-shell/extensions/<FOCUS_BORDER_UUID>/extension.js`:

```js
import Meta from 'gi://Meta';
import St from 'gi://St';

import {Extension} from 'resource:///org/gnome/shell/extensions/extension.js';
import * as Main from 'resource:///org/gnome/shell/ui/main.js';

const BORDER_COLOR = '#0969C8';
const BORDER_WIDTH = 3;
const BORDER_RADIUS = 8;

// Chromium-based browsers include their CSD shadow in the Wayland buffer, so
// Meta's frame rect sits 3px left / 2px top / 2px right / 4px bottom outside
// the visible surface. Inset the border so it hugs the window, not the shadow.
// Covers Chrome/Chromium, Brave, Helium, Edge, Vivaldi, Opera, Yandex, Thorium,
// Iridium, and Slimjet; add other Chromium-based class names to the regex.
const CHROMIUM_INSETS = {left: 3, top: 2, right: 2, bottom: 4};
const NO_INSETS = {left: 0, top: 0, right: 0, bottom: 0};
const CHROMIUM_CLASS_RE =
    /(chrome|chromium|brave|helium|msedge|microsoft[-.]edge|vivaldi|opera|yandex|thorium|iridium|slimjet)/i;

function hexToRgb(hex) {
    const n = parseInt(hex.slice(1), 16);
    return [(n >> 16) & 0xff, (n >> 8) & 0xff, n & 0xff];
}
const [CR, CG, CB] = hexToRgb(BORDER_COLOR);

// GTK-decorated but not GtkApplication windows — skip to avoid a double border.
const SKIP_WM_CLASSES = new Set([
    'navigator', 'firefox', 'firefox-esr', 'librewolf', 'waterfox',
]);

export default class FocusBorderExtension extends Extension {
    enable() {
        // Mutter 51 removed Clutter.Canvas, so paint on an St.DrawingArea.
        // The repaint context is in device pixels; scale it so the 3px border
        // keeps its CSS-pixel width on HiDPI displays.
        this._w = 0;
        this._h = 0;
        this._x = 0;
        this._y = 0;
        this._border = new St.DrawingArea({ reactive: false });
        this._border.connect('repaint', area => {
            const cr = area.get_context();
            const [surfaceW, surfaceH] = area.get_surface_size();
            if (!this._w || !this._h || !surfaceW || !surfaceH) {
                cr.$dispose();
                return;
            }
            cr.scale(surfaceW / this._w, surfaceH / this._h);

            // Panels and docks reserve their space via struts, so the work
            // areas end at the taskbar edge. Clip to their union: a window
            // that extends under the (translucent) taskbar must not draw the
            // border on top of it. Coordinates are stage-global, translated
            // into this actor's local space.
            for (let i = 0; i < Main.layoutManager.monitors.length; i++) {
                const wa = Main.layoutManager.getWorkAreaForMonitor(i);
                cr.rectangle(wa.x - this._x, wa.y - this._y,
                    wa.width, wa.height);
            }
            cr.clip();

            this._draw(cr, this._w, this._h);
            cr.$dispose();
        });
        this._border.hide();
        Main.uiGroup.add_child(this._border);

        this._focusHandler = global.display.connect('notify::focus-window', this._sync.bind(this));
        this._showingHandler = Main.overview.connect('showing', () => this._border.hide());
        this._hidingHandler = Main.overview.connect('hiding', () => this._sync());

        this._trackedWindow = null;
        this._handlers = [];
        this._sync();
    }

    disable() {
        global.display.disconnect(this._focusHandler);
        Main.overview.disconnect(this._showingHandler);
        Main.overview.disconnect(this._hidingHandler);
        this._focusHandler = null;
        this._showingHandler = null;
        this._hidingHandler = null;

        this._untrack();

        if (this._border) {
            this._border.destroy();
            this._border = null;
        }
        this._w = 0;
        this._h = 0;
        this._x = 0;
        this._y = 0;
    }

    _untrack() {
        if (this._trackedWindow) {
            for (const id of this._handlers) {
                try {
                    this._trackedWindow.disconnect(id);
                } catch (e) {
                    // window already destroyed
                }
            }
        }
        this._handlers = [];
        this._trackedWindow = null;
    }

    _track(win) {
        this._untrack();
        this._trackedWindow = win;
        if (!win)
            return;

        this._handlers = [
            win.connect('position-changed', () => this._sync()),
            win.connect('size-changed', () => this._sync()),
        ];
    }

    _shouldBorder(win) {
        if (!win || !this._border)
            return false;

        if (Main.overview.visible)
            return false;

        if (win.minimized || win.is_fullscreen())
            return false;

        if (win.maximized_horizontally || win.maximized_vertically)
            return false;

        if (win.get_tile_match() !== null)
            return false;

        const type = win.get_window_type();
        if (type !== Meta.WindowType.NORMAL &&
            type !== Meta.WindowType.DIALOG &&
            type !== Meta.WindowType.MODAL_DIALOG)
            return false;

        // GTK windows already get a crisp border from the Fluent theme CSS.
        if (win.get_gtk_application_id() ||
            win.get_gtk_unique_bus_name() ||
            win.get_gtk_application_object_path() ||
            win.get_gtk_window_object_path())
            return false;

        const names = [win.get_wm_class_instance(), win.get_wm_class()];
        if (names.some(n => typeof n === 'string' && SKIP_WM_CLASSES.has(n.toLowerCase())))
            return false;

        return true;
    }

    _draw(ctx, w, h) {
        const t = BORDER_WIDTH;
        const r = Math.max(0, Math.min(BORDER_RADIUS, (w - t) / 2, (h - t) / 2));
        const inset = t / 2;
        const x0 = inset;
        const y0 = inset;
        const x1 = w - inset;
        const y1 = h - inset;

        ctx.setSourceRGBA(CR / 255, CG / 255, CB / 255, 1.0);
        ctx.setLineWidth(t);
        ctx.newPath();
        ctx.moveTo(x0 + r, y0);
        ctx.lineTo(x1 - r, y0);
        ctx.arc(x1 - r, y0 + r, r, -Math.PI / 2, 0);          // top-right
        ctx.lineTo(x1, y1 - r);
        ctx.arc(x1 - r, y1 - r, r, 0, Math.PI / 2);            // bottom-right
        ctx.lineTo(x0 + r, y1);
        ctx.arc(x0 + r, y1 - r, r, Math.PI / 2, Math.PI);      // bottom-left
        ctx.lineTo(x0, y0 + r);
        ctx.arc(x0 + r, y0 + r, r, Math.PI, 3 * Math.PI / 2);  // top-left
        ctx.closePath();
        ctx.stroke();
    }

    _borderInsets(win) {
        const names = [win.get_wm_class_instance(), win.get_wm_class()];
        if (names.some(n => typeof n === 'string' &&
                CHROMIUM_CLASS_RE.test(n)))
            return CHROMIUM_INSETS;
        return NO_INSETS;
    }

    _sync() {
        if (!this._border)
            return;

        const win = global.display.focus_window;
        this._track(win);

        if (!this._shouldBorder(win)) {
            this._border.hide();
            return;
        }

        // Expand the drawing area by the border width on every side. _draw()
        // strokes inside the actor's edge, so the 3px band lands just outside
        // the visible window surface. Chrome's Wayland buffer includes its CSD
        // shadow, so inset the frame rect or the band floats 2-4px away.
        const rect = win.get_frame_rect();
        const insets = this._borderInsets(win);
        const t = BORDER_WIDTH;
        const x = rect.x + insets.left;
        const y = rect.y + insets.top;
        const w = rect.width - insets.left - insets.right + 2 * t;
        const h = rect.height - insets.top - insets.bottom + 2 * t;

        if (w <= 2 * t || h <= 2 * t) {
            this._border.hide();
            return;
        }

        this._w = w;
        this._h = h;
        this._x = x - t;
        this._y = y - t;
        this._border.set_size(w, h);
        this._border.set_position(this._x, this._y);
        this._border.queue_repaint();
        // Above the windows, below every shell chrome actor (taskbars,
        // popups, overview, screen shield, notifications). `null` here would
        // put the border on top of the taskbar.
        Main.uiGroup.set_child_above_sibling(this._border,
            global.window_group);
        this._border.show();
    }
}
```

The step 7e enabled-extensions list loads it at the next login. To enable it immediately (the running shell may not have rescanned the new directory yet, so a failure here is harmless):

```bash
gnome-extensions enable <FOCUS_BORDER_UUID> 2>/dev/null || true
```

Editing this extension's source requires a logout/login on Shell 51.1 — the version-validation toggle refuses changed code with `A different version was loaded previously`.

## 10. Windows 11 titlebar — buttons and height

Button order is already right (`:minimize,maximize,close`); this step changes shape, colour and caption-bar height. Fluent's `round` tweak draws 26px circular buttons in a 44px headerbar; Windows 11 uses a 32px caption bar with flat, full-height 46×32 controls flush to the right edge, a subtle overlay hover, and `#C42B1C` for close. Step 10a switches the height; step 10 covers the button styling.

Coverage: GTK3 CSD and GTK4/libadwaita CSD only. Server-side-decorated windows (most Qt/xterm) are unthemeable because Mutter 51 no longer reads metacity themes. Chrome, Electron/VS Code, and Firefox draw their own titlebars and ignore GTK CSS.

Create the override files:

```bash
mkdir -p ~/.config/win11
```

`~/.config/win11/titlebuttons-gtk4.css`:

```css
/* Windows 11 titlebar buttons — GTK4 / libadwaita.
 * Imported by ~/.config/gtk-4.0/gtk.css AFTER the Fluent theme CSS, in the
 * same user provider. GTK CSS has no !important, so these selectors mirror
 * Fluent's windowcontrols selectors and use .image-button/state classes to
 * match specificity. alpha(currentColor, …) adapts to dark and light. */

headerbar windowcontrols:not(.empty) {
  border-spacing: 0;
  margin: 0;
}
headerbar windowcontrols:not(.empty).start:dir(ltr),
headerbar windowcontrols:not(.empty).end:dir(ltr),
headerbar windowcontrols:not(.empty).start:dir(rtl),
headerbar windowcontrols:not(.empty).end:dir(rtl) {
  margin: 0;
}

headerbar windowcontrols > button:not(.suggested-action):not(.destructive-action) {
  min-width: 46px;
  min-height: 44px;
  margin: 0;
  padding: 0;
  border: none;
  border-radius: 0;
  box-shadow: none;
  background-color: transparent;
  background-image: none;
}

/* libadwaita paints a circular tint behind each glyph by default */
headerbar windowcontrols > button:not(.suggested-action):not(.destructive-action) > image {
  background-color: transparent;
  border-radius: 0;
  padding: 0;
  margin: 0;
}

headerbar windowcontrols > button.image-button:hover:not(.suggested-action):not(.destructive-action) {
  background-color: alpha(currentColor, 0.06);
}

headerbar windowcontrols > button.image-button:active:not(.suggested-action):not(.destructive-action) {
  background-color: alpha(currentColor, 0.10);
}

/* Windows 11 close: #C42B1C hover / #B22A1E pressed, white glyph */
headerbar windowcontrols > button.image-button.close:hover:not(.suggested-action):not(.destructive-action),
headerbar windowcontrols > button.image-button.close:backdrop:hover:not(.suggested-action):not(.destructive-action) {
  background-color: #C42B1C;
  color: #ffffff;
}

headerbar windowcontrols > button.image-button.close:active:not(.suggested-action):not(.destructive-action) {
  background-color: #B22A1E;
  color: #ffffff;
}

/* Follow the 8px CSD window corner on the close button */
headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action) {
  border-top-right-radius: 8px;
}
headerbar windowcontrols > button.image-button.close:dir(rtl):not(.suggested-action):not(.destructive-action) {
  border-top-right-radius: 0;
  border-top-left-radius: 8px;
}

/* Maximized / tiled / fullscreen windows have square corners */
.maximized headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action),
.fullscreen headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action),
.tiled headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action),
.tiled-top headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action),
.tiled-right headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action),
.tiled-bottom headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action),
.tiled-left headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action) {
  border-top-right-radius: 0;
  border-top-left-radius: 0;
}

/* Dialogs and file choosers use a 32px default-decoration headerbar */
headerbar.default-decoration windowcontrols > button:not(.suggested-action):not(.destructive-action) {
  min-height: 32px;
  min-width: 46px;
}
headerbar.default-decoration windowcontrols > button:not(.suggested-action):not(.destructive-action) > image {
  padding: 0;
}
```

`~/.config/win11/titlebuttons-gtk3.css`:

```css
/* Windows 11 titlebar buttons — GTK3 CSD headerbars.
 * Loaded from ~/.config/gtk-3.0/gtk.css; as the only rule set in the GTK3
 * user provider, provider priority beats Fluent's circular 26px buttons. */

headerbar {
  padding-right: 0;
}

headerbar button.titlebutton,
.titlebar button.titlebutton {
  min-width: 46px;
  min-height: 44px;
  margin: 0;
  padding: 0;
  border: none;
  border-radius: 0;
  box-shadow: none;
  background-color: transparent;
  background-image: none;
}

headerbar button.titlebutton:hover,
.titlebar button.titlebutton:hover {
  background-color: alpha(currentColor, 0.06);
}

headerbar button.titlebutton:active,
.titlebar button.titlebutton:active {
  background-color: alpha(currentColor, 0.10);
}

/* Windows 11 close: #C42B1C hover / #B22A1E pressed, white glyph */
headerbar button.titlebutton.close:hover,
headerbar button.titlebutton.close:backdrop:hover,
.titlebar button.titlebutton.close:hover {
  background-color: #C42B1C;
  color: #ffffff;
}

headerbar button.titlebutton.close:active,
.titlebar button.titlebutton.close:active {
  background-color: #B22A1E;
  color: #ffffff;
}

/* Follow the 8px CSD window corner on the close button */
headerbar button.titlebutton.close {
  border-top-right-radius: 8px;
}
headerbar button.titlebutton.close:dir(rtl) {
  border-top-right-radius: 0;
  border-top-left-radius: 8px;
}

/* Maximized / tiled / fullscreen windows have square corners */
.maximized headerbar button.titlebutton.close,
.fullscreen headerbar button.titlebutton.close,
.tiled headerbar button.titlebutton.close,
.tiled-top headerbar button.titlebutton.close,
.tiled-right headerbar button.titlebutton.close,
.tiled-bottom headerbar button.titlebutton.close,
.tiled-left headerbar button.titlebutton.close {
  border-top-right-radius: 0;
  border-top-left-radius: 0;
}

/* Dialogs and file choosers use a 32px default-decoration headerbar */
headerbar.default-decoration button.titlebutton {
  min-height: 32px;
}
```

Wire them up:

```bash
# GTK3 user CSS import
printf '@import url("file://%s/.config/win11/titlebuttons-gtk3.css");\n' "$HOME" \
  > ~/.config/gtk-3.0/gtk.css

# GTK4: regenerate the wrapper so it imports the overrides after the theme
win11-theme <THEME_MODE>    # dark | light | mixed
```

The generated GTK4 wrapper should look like this when `<THEME_MODE>` is `dark` (light and mixed import `Fluent-round-Light`):

```css
/* Generated by win11-theme — edit files under ~/.config/win11 instead */
@import url("file:///home/<you>/.themes/Fluent-round-Dark/gtk-4.0/gtk.css");
@import url("file:///home/<you>/.config/win11/titlebuttons-gtk4.css");
@import url("file:///home/<you>/.config/win11/titlebar-size-gtk4.css");  /* after step 10a */
```

Verify both sheets parse (no errors printed):

```bash
python3 -I - <<'PY'
import gi, os
gi.require_version('Gtk', '4.0')
from gi.repository import Gtk
for path in ('~/.config/gtk-3.0/gtk.css', '~/.config/gtk-4.0/gtk.css'):
    p, errs = Gtk.CssProvider(), []
    p.connect('parsing-error', lambda pr, sec, e, errs=errs: errs.append(e.message))
    p.load_from_path(os.path.expanduser(path))
    print(path, 'OK' if not errs else errs)
PY
```

Restart GTK apps afterwards (they cache CSS at startup). No per-mode CSS is needed — `alpha(currentColor, …)` adapts to the headerbar foreground. With Fluent's default 44px headerbar the buttons are 44px tall; step 10a switches the bar and these buttons to the Windows 11 32px caption bar (46×32), which is the setup this guide uses. `default-decoration` dialogs stay 32px either way.

### 10a. Titlebar height — Windows 11 32px

Fluent's GTK4 headerbar is 44px tall; Windows 11's caption bar is 32px. `win11-titlebar` switches GTK CSD titlebars between the two, for both GTK3 and GTK4, without changing the theme:

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/win11-titlebar <<'W11_TITLEBAR_EOF'
#!/usr/bin/env bash
# Switch GTK CSD titlebars between Fluent's default 44px and the Windows 11
# caption bar height (32px). Both GTK3 and GTK4 read a dedicated user-CSS file
# that is imported after the theme and the Win11 titlebutton overrides.
# Usage: win11-titlebar win11|default
set -euo pipefail

MODE="${1:-}"
GTK3_CSS="$HOME/.config/win11/titlebar-size-gtk3.css"
GTK4_CSS="$HOME/.config/win11/titlebar-size-gtk4.css"
GTK3_USER="$HOME/.config/gtk-3.0/gtk.css"

ensure_import() {
  local file="$1" url="$2"
  mkdir -p "$(dirname "$file")"
  touch "$file"
  grep -qF "@import url(\"$url\")" "$file" ||
    printf '@import url("%s");\n' "$url" >> "$file"
}

case "$MODE" in
  win11)
    cat > "$GTK4_CSS" <<'EOF'
/* Windows 11 caption bar: 32px tall. Imported after the Fluent theme and the
 * Win11 titlebutton overrides. libadwaita loads its own headerbar rules at the
 * same provider priority, so the selectors below out-specify them. */
headerbar,
window headerbar,
headerbar.titlebar,
window:not(.ssd-frame) > headerbar.titlebar,
window:not(.ssd-frame) > .titlebar headerbar,
window:not(.ssd-frame) > headerbar.titlebar.titlebar,
window:not(.ssd-frame) > .titlebar headerbar.titlebar,
window toolbarview > .top-bar headerbar,
window toolbarview > .bottom-bar headerbar,
toolbarview > .top-bar headerbar,
toolbarview > .bottom-bar headerbar {
  min-height: 32px;
  padding: 0;
}
/* libadwaita and Fluent both reserve vertical padding inside the headerbar;
 * the toolbarview selectors out-specify Fluent's `padding: 6px` rule. */
window toolbarview > .top-bar headerbar > windowhandle > box,
window toolbarview > .bottom-bar headerbar > windowhandle > box,
window:not(.ssd-frame) > headerbar.titlebar > windowhandle > box,
window:not(.ssd-frame) > .titlebar headerbar > windowhandle > box,
window headerbar > windowhandle > box {
  padding: 0 6px;
}
/* Nautilus path pill: 32px button + 3px margins would force a 38px bar */
window .nautilus-path-button {
  margin: 0 3px;
}
headerbar windowcontrols {
  border-spacing: 0;
  margin: 0;
}
headerbar windowcontrols:not(.empty).start:dir(ltr),
headerbar windowcontrols:not(.empty).end:dir(ltr),
headerbar windowcontrols:not(.empty).start:dir(rtl),
headerbar windowcontrols:not(.empty).end:dir(rtl) {
  margin: 0;
}
headerbar windowcontrols > button:not(.suggested-action):not(.destructive-action) {
  min-width: 46px;
  min-height: 32px;
  margin: 0;
  padding: 0;
}
headerbar.default-decoration windowcontrols > button:not(.suggested-action):not(.destructive-action) {
  min-height: 32px;
}
EOF
    cat > "$GTK3_CSS" <<'EOF'
/* Windows 11 caption bar: 32px tall. Loaded after titlebuttons-gtk3.css. */
headerbar {
  min-height: 32px;
  padding: 0 6px;
}
headerbar button.titlebutton,
.titlebar button.titlebutton {
  min-width: 46px;
  min-height: 32px;
  margin: 0;
  padding: 0;
}
headerbar button,
headerbar entry,
headerbar spinbutton {
  margin-top: 0;
  margin-bottom: 0;
}
EOF
    ;;
  default)
    printf '/* Fluent default titlebar height (win11-titlebar default) */\n' > "$GTK4_CSS"
    printf '/* Fluent default titlebar height (win11-titlebar default) */\n' > "$GTK3_CSS"
    ;;
  *)
    echo "Usage: win11-titlebar win11|default" >&2
    exit 1
    ;;
esac

# GTK3 has no generated wrapper: keep both imports idempotently.
ensure_import "$GTK3_USER" "file://$HOME/.config/win11/titlebuttons-gtk3.css"
ensure_import "$GTK3_USER" "file://$HOME/.config/win11/titlebar-size-gtk3.css"

# GTK4 wrapper: regenerate so it imports the size override when present.
if [ -x "$HOME/.local/bin/win11-theme" ]; then
  "$HOME/.local/bin/win11-theme" refresh
fi

echo "Titlebar set to $MODE. Restart GTK apps to apply."
W11_TITLEBAR_EOF
chmod +x ~/.local/bin/win11-titlebar

win11-titlebar win11     # Windows 11 32px caption bar — used by this setup

# revert (run separately): back to Fluent's default 44px GTK4 bar
# win11-titlebar default
```

This guide uses `win11-titlebar win11`; `win11-titlebar default` is the revert path and leaves the theme untouched.

How it works:

- It writes `~/.config/win11/titlebar-size-gtk4.css` and `~/.config/win11/titlebar-size-gtk3.css`. The GTK4 wrapper generated by `win11-theme` imports the GTK4 file after the theme and the titlebutton CSS; `~/.config/gtk-3.0/gtk.css` imports the GTK3 file.
- The selectors out-specify Fluent and libadwaita, which set the height with `toolbarview > .top-bar headerbar` / `headerbar.titlebar` and add 6–7px of `windowhandle` padding, and they remove the Nautilus path pill's 3px vertical margins so the pill (32px) does not force the bar back to 38px. GTK CSS has no `!important`; specificity is used instead.
- GTK3 has a hard 40px floor: an empty `GtkHeaderBar` still requests 40px even with `min-height: 0px`, so GTK3 titlebars shrink 44 → 40 but cannot reach 32. GTK4/libadwaita apps (Files, Settings, Text Editor, Calculator) reach the full 32px.
- Restart running GTK apps after switching; GTK reads this CSS at startup. No logout is needed.
- `win11-titlebar` calls `win11-theme refresh` internally, so a later `win11-theme light|dark|mixed` regenerates the wrapper with the titlebar import. Do not edit `~/.config/gtk-4.0/gtk.css` by hand — it is generated.

Verify with the step 10 CSS parser (both sheets should print `OK`), then open Files: the headerbar is 32px and the window buttons are 46×32 instead of 46×44. Revert with `win11-titlebar default`; GTK apps must be restarted either way.

## 11. Log out, log in, verify

Log out and back in — Wayland requires it for the shell theme, Blur My Shell, and the custom extension. Then check the shell's own extension state (state 1 = ENABLED, 3 = ERROR, 4 = OUT_OF_DATE):

```bash
python3 -I - <<'PY'
import gi
gi.require_version('Gio', '2.0')
from gi.repository import Gio
bus = Gio.bus_get_sync(Gio.BusType.SESSION, None)
proxy = Gio.DBusProxy.new_sync(bus, Gio.DBusProxyFlags.NONE, None,
    'org.gnome.Shell', '/org/gnome/Shell', 'org.gnome.Shell.Extensions', None)
d = proxy.call_sync('ListExtensions', None, Gio.DBusCallFlags.NONE, -1, None).unpack()[0]
for uuid in sorted(d):
    i = d[uuid]
    print(f"{uuid}  state={i.get('state')}  enabled={i.get('enabled')}")
PY

gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.interface icon-theme
gsettings get org.gnome.desktop.interface cursor-theme
gsettings get org.gnome.desktop.interface font-name
fc-match 'Segoe UI Variable'
ls ~/.local/share/icons/Win11/cursors | wc -l
ls ~/.local/share/themes/Fluent-round-Dark

# Focus border patch: each of the eight sheets must print 1
grep -cF 'Active-window accent border: 3px #0969C8' \
  ~/.themes/Fluent-round-{Light,Dark}/gtk-{3.0,4.0}/gtk{,-dark}.css

systemctl --user is-active win11-taskbar-sync.service
win11-taskbar-sync status
```

Visual checklist:

- [ ] Bottom 48px full-width taskbar on every display (or the single chosen display); Start centered immediately left of the app icons on **every** display and showing the blue Windows 11 logo; clock/tray/show-desktop on the right
- [ ] Taskbar shows the Windows 11 acrylic tint (`#F3F3F3` light / `#202020` dark) with readable dark-on-light or light-on-dark clock and tray text
- [ ] If `<THEME_MODE>` is `mixed`: taskbar and ArcMenu are dark with white text/icons, while Files/Settings windows and app icons stay light
- [ ] `win11-taskbar-sync status` reports every detected display id seeded, and `systemctl --user is-active win11-taskbar-sync.service` prints `active`
- [ ] Chrome/Edge PWA windows show their own icon on the taskbar, not the browser's (step 7f)
- [ ] `Super` opens ArcMenu's Windows 11 layout (search, pinned grid, All Apps, power)
- [ ] Dark Fluent styling in Files and Settings; Chromium's ⋮ menu and `chrome://settings` consistently dark (restart Chromium after theme changes)
- [ ] Segoe UI Variable, Win11 app/folder icons, Win11 cursors, Bloom wallpaper, mica blur on panel and overview
- [ ] Window buttons minimize/maximize/close on the right, Windows 11 style (flat, 46px, `#C42B1C` close hover) in GTK3/GTK4 apps
- [ ] GTK4/libadwaita windows use the 32px Windows 11 caption bar (`win11-titlebar win11`); GTK3 apps cap at 40px; `win11-titlebar default` restores the theme heights
- [ ] No hot-corner activation; no Activities overview at session start
- [ ] Notifications bottom-right, sliding in from the right edge
- [ ] `Super`-drag snaps windows; top-edge layout picker works
- [ ] 3px `#0969C8` border on the focused window — from the patched Fluent CSS (step 2a) for GTK apps, from the extension for non-GTK apps; the extension never paints over the taskbar or menus (clipped to the work area)
- [ ] If step 8 ran: CJK text uses the correct regional font and is ~10% larger than Latin (YaHei/JhengHei/Malgun `… Scaled`; Yu Gothic stays unscaled unless added to step 8a)
- [ ] Right-clicking an empty taskbar area shows "Mission Center"

## 12. Uninstall / revert

```bash
# Extensions
gnome-extensions disable user-theme@gnome-shell-extensions.gcampax.github.com 2>/dev/null || true
gnome-extensions disable blur-my-shell@aunetx 2>/dev/null || true
for e in arcmenu@arcmenu.com dash-to-panel@jderose9.github.com \
         notification-banner-reloaded@marcinjakubowski.github.com no-overview@fthx \
         appindicatorsupport@rgcjonas.gmail.com tilingshell@ferrarodomenico.com; do
  gnome-extensions uninstall "$e" 2>/dev/null || true
done
rm -rf ~/.local/share/gnome-shell/extensions/<FOCUS_BORDER_UUID>

# PWA icon fixer
systemctl --user disable --now pwa-icon-fix.path 2>/dev/null || true
rm -f ~/.config/systemd/user/pwa-icon-fix.path ~/.config/systemd/user/pwa-icon-fix.service
systemctl --user daemon-reload
rm -f ~/.local/bin/pwa-icon-fix

# Per-display taskbar sync
systemctl --user disable --now win11-taskbar-sync.service 2>/dev/null || true
rm -f ~/.config/systemd/user/win11-taskbar-sync.service ~/.local/bin/win11-taskbar-sync
systemctl --user daemon-reload
# optional: rm -rf ~/.local/state/win11-taskbar-sync
# Seeded panel-element-positions/panel-sizes ids are left in place.

# optional: clear the taskbar acrylic tint and Blur My Shell panel/popup overrides
dconf reset -f /org/gnome/shell/extensions/dash-to-panel/
dconf reset -f /org/gnome/shell/extensions/blur-my-shell/

# Themes, icons, assets
rm -rf ~/.themes/Fluent-round{,-compact,-Dark,-Dark-compact,-Light,-Light-compact}
rm -rf ~/.local/share/themes/Fluent-round{,-compact,-Dark,-Dark-compact,-Light,-Light-compact}
rm -rf ~/.local/share/fonts/microsoft/scaled ~/.local/share/win11-fontscale
rm -rf ~/.local/share/icons/Win11 ~/.local/share/icons/Win11-dark ~/.local/share/icons/win11-start.svg ~/.local/share/icons/win11-start-button.svg
rm -rf ~/.config/win11 ~/.config/gtk-4.0/assets
rm -f ~/.config/gtk-4.0/gtk.css ~/.config/gtk-4.0/gtk-dark.css
rm -f ~/.config/gtk-3.0/gtk.css ~/.config/gtk-3.0/settings.ini ~/.config/gtk-4.0/settings.ini
rm -f ~/.config/fontconfig/fonts.conf
rm -f ~/.local/bin/win11-theme ~/.local/bin/win11-titlebar
# optional: rm -rf ~/Pictures/Wallpapers/Win11 ~/msfonts-work ~/.local/share/fonts/microsoft

# Desktop settings back to defaults
gsettings reset org.gnome.desktop.interface gtk-theme
gsettings reset org.gnome.desktop.interface icon-theme
gsettings reset org.gnome.desktop.interface cursor-theme
gsettings reset org.gnome.desktop.interface color-scheme
gsettings reset org.gnome.desktop.interface accent-color
gsettings reset org.gnome.desktop.interface font-name
gsettings reset org.gnome.desktop.interface document-font-name
gsettings reset org.gnome.desktop.interface monospace-font-name
gsettings reset org.gnome.desktop.wm.preferences button-layout
gsettings reset org.gnome.desktop.background picture-uri
gsettings reset org.gnome.desktop.background picture-uri-dark
gsettings reset org.gnome.desktop.screensaver picture-uri
```

Packages installed from the repos/AUR (`ttf-segoe-ui-variable`, `gnome-shell-extension-blur-my-shell`, `win2xcur`, `python-fonttools`, …) can be removed with `paru -Rns` / `pacman -Rns` if no longer wanted.

## Troubleshooting

- **Taskbar empty, extension in ERROR:** `panel-element-positions` must be a monitor-keyed object whose value is an **array of 9 element objects**, with the dconf value wrapped in single quotes (`'s'` schema type). Fix it and **log out/in** — the shell caches extension ES modules for the whole session, so disable/enable does not recover.
- **External display shows the default layout (Start/Activities far left) or no Start button:** the display's monitor id is missing from `panel-element-positions` — Dash to Panel falls back to its defaults — and/or ArcMenu's `multi-monitor` is `false`. Check `systemctl --user status win11-taskbar-sync.service` and `journalctl --user -u win11-taskbar-sync`; run `win11-taskbar-sync status` to see the missing id, then `win11-taskbar-sync apply`. The manual step 7b block remains a fallback if the service is not installed. Ids are `<vendor>-<serial>` of the first physical monitor behind each logical monitor.
- **Start button is missing, blank, or still shows the old logo:** confirm `dconf read /org/gnome/shell/extensions/arcmenu/menu-button-icon` matches step 7b and the file exists (`ls -l ~/.local/share/icons/win11-start-button.svg`; re-run step 5c if not). The setting must be a full path or a bundled `resource:///` URI. GNOME caches icon textures by path, so a stale image at an unchanged path needs a new filename or an icon-size toggle to force a reload.
- **A per-display taskbar tweak was overwritten:** `win11-taskbar-sync apply` only seeds missing ids and never rewrites existing ones; only `apply --force` resets currently detected ids. Force backs up the old maps under `~/.local/state/win11-taskbar-sync/`; restore a backup with `dconf write` if needed.
- **Taskbar looks grey or too dark in light mode:** the acrylic tint is missing or still being darkened. Run `win11-theme light`, then check `dconf read /org/gnome/shell/extensions/dash-to-panel/trans-bg-color` (`'#F3F3F3'`) and `gsettings get org.gnome.shell.extensions.blur-my-shell.panel pipeline-auto-mode` (`true`). Over a very dark wallpaper 95% opacity still reads as light grey (~`#E8`); set `trans-panel-opacity` to `1.0` for solid `#F3F3F3`.
- **Panel clock/tray text is white on the light taskbar:** Blur My Shell is overriding the panel background. Set `gsettings set org.gnome.shell.extensions.blur-my-shell.panel override-background false` — when it is `true`, BMS adds `light-panel` and Fluent Light's shell CSS forces `rgba(255,255,255,0.7) !important` on the panel buttons.
- **ArcMenu and the other shell menus stay light in mixed mode:** Blur My Shell's popup override is on. Run `win11-theme mixed` (it sets `gsettings set org.gnome.shell.extensions.blur-my-shell.popup override-background false`). BMS picks its popup style from `color-scheme`, which stays `prefer-light` in mixed mode, so its white popup background wins over Fluent Dark and ArcMenu stays light.
- **GTK apps turn dark or lose the light Win11 icons in mixed mode:** the GTK side was switched too. Run `win11-theme mixed`; it keeps `gtk-theme=Fluent-round-Light`, `icon-theme=Win11` and `color-scheme=prefer-light`, with `gtk-application-prefer-dark-theme=0` in both `settings.ini` files. Restart the apps afterwards.
- **A Chrome/Edge PWA shows the browser icon on the taskbar:** its desktop file still has the X11 `StartupWMClass=crx_<id>` instead of the Wayland app_id (`chrome-<app-id>-<Profile>` / `msedge-<app-id>-<Profile>`). Run `pwa-icon-fix` (step 7f) and close/reopen the PWA window — GNOME only re-evaluates the window→app association when the window is created. A custom non-`crx_` value is left alone; use `--force`. If the script reports no fix, a stale window is the likely cause, not the entry.
- **Notification banners stay at the top:** Notification Banner Reloaded is `OUT_OF_DATE` (state 4) and inert. Re-apply the metadata bump and version-validation toggle from step 6, then confirm state 1.
- **Focused GTK window has no blue border:** the Fluent theme patch from step 2a is missing, predates the app start, or only Dark was patched. Re-run the step 2a block (it is idempotent; `install.sh` wipes the patch), then restart the GTK app. `mixed`/`light` use `Fluent-round-Light`; the focus-border extension intentionally skips GTK windows.
- **Chromium-based browser border floats a few pixels off the window:** the extension's Chromium inset (step 9) is missing or the browser's shadow changed. Re-apply the step 9 `CHROMIUM_CLASS_RE` / `CHROMIUM_INSETS` logic and log out/in; Chromium-based Wayland buffers include their CSD shadow (3px left, 2px top, 2px right, 4px bottom).
- **Accent border draws over the taskbar or menus:** the border actor must be stacked above `global.window_group`, not at the top of `Main.uiGroup`, and the repaint must be clipped to the monitors' work areas. Re-apply the step 9 code and log out/in — `set_child_above_sibling(this._border, null)` and an unclipped repaint are the old buggy form.
- **GTK apps appear light:** check `gtk-application-prefer-dark-theme=1` in both `~/.config/gtk-{3.0,4.0}/settings.ini`, keep the `~/.local/share/themes` symlinks, and restart the apps (Chromium caches GTK colours at startup).
- **Titlebar height did not change:** GTK apps read user CSS only at startup — restart them. Confirm `~/.config/gtk-4.0/gtk.css` imports `titlebar-size-gtk4.css` (`win11-titlebar` and `win11-theme` keep it; `win11-theme refresh` rewrites the wrapper) and that `~/.config/gtk-3.0/gtk.css` imports `titlebar-size-gtk3.css`. GTK3 cannot go below 40px — `GtkHeaderBar` enforces that floor even with `min-height: 0px`; the 32px bar applies to GTK4/libadwaita apps. `win11-titlebar default` restores the theme heights.
- **GTK4 titlebar buttons stay circular:** Fluent's selectors changed and won specificity. The override must mirror `headerbar windowcontrols > button:not(.suggested-action):not(.destructive-action)` and add `.image-button`/state classes; GTK CSS has no `!important`.
- **Edited extension code does not reload:** Shell 51.1 refuses with `A different version was loaded previously. You need to log out for changes to take effect.` Log out/in.
- **Chrome/Firefox/Electron/Qt titlebars unchanged:** they draw their own titlebars or use server-side decorations; GTK CSS cannot reach them. The focus-border extension only covers non-GTK window borders.
- **CJK text is not larger:** the scaled families are missing or rank behind the originals. `fc-match -s '<UI_FONT_FAMILY>:charset=4e2d' | head -3` must list `… Scaled` first (use `d55c` for Korean; only applies to languages in `<CJK_LANGUAGES>`); re-run the 8a build, `fc-cache -f ~/.local/share/fonts/microsoft/scaled/`, and restart apps (shell: log out/in).
