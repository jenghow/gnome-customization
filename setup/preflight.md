[← Setup index](../Windows11-GNOME51-Setup.md) · Preflight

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

Ask the user for `<THEME_MODE>`, `<CJK_LANGUAGES>`, `<FONT_ROUTE>`, `<INSTALL_MISSION_CENTER>`, and `<INSTALL_PWA_FIX>`, using the defaults in the table. Ask for `<WINDOWS_ISO_PATH>` only when the ISO font route is chosen. Optionally ask for `<FOCUS_BORDER_COLOR>` only if the user wants a non-default focus-border color (default `#0969C8`). Do not ask for, derive, or write the user's username, email address, or hostname into the document or into `<FOCUS_BORDER_UUID>`.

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
aur = ['macos-sequoia-fonts', 'win2xcur', 'gtk-engine-murrine',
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
- **Any missing AUR package:** after the step 0 repo packages are installed, show the user the relevant `paru -S --needed ...` command — the step 0a UI-font block for `macos-sequoia-fonts`, and the step 1 command for the rest — and ask them to run it.
- **Missing `gi`:** install `python-gobject` from step 0. **Missing `fontTools`:** required only when `<CJK_LANGUAGES>` is not `none`; install `python-fonttools` from step 0.
- **CJK fonts with the AUR route:** `macos-sequoia-fonts` does not provide YaHei/JhengHei/Yu Gothic/Malgun (and neither does the rest of the AUR route). If `<CJK_LANGUAGES>` is not `none`, use the ISO font route (step 1) or stop and ask the user how to proceed; do not silently skip the CJK step.
- **Optional packages:** `mission-center` is installed from step 0 only when `<INSTALL_MISSION_CENTER>` is `yes`. Step 7f needs no extra package.
- Do not start the configuration steps (2+) until P3 reports `none` for every package, command, and module required by the user's choices; steps 0 and 1 are the install steps that make it clean.

### P4. Resolve the font family

After step 0a installs the Apple font package, run `fc-match 'SF Pro Text'` and use the first quoted name in its output (the family, before the style) as `<UI_FONT_FAMILY>` for the rest of the guide. If it does not resolve to `SF Pro Text`, stop and ask the user to finish the font installation before continuing.

---
