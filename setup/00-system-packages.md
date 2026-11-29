[← Setup index](../Windows11-GNOME51-Setup.md) · Step 0 — System packages

## 0. System packages (sudo)

Every repository package the setup needs, in one place. **LLM: the P3 check above has already found the missing ones — show the user this command and ask them to run it in their own terminal; never run `sudo` yourself. Wait for their confirmation and re-run P3.** `paru` is in the list because step 0a and step 1 use it for the AUR packages; the AUR commands themselves do not need `sudo`.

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
- The UI font (`macos-sequoia-fonts`) is installed in step 0a; the remaining AUR packages (`win2xcur`, `gtk-engine-murrine`, `gnome-shell-extension-blur-my-shell`) are installed in step 1.

### 0a. UI font — SF Pro Text (AUR)

The Windows 11 look uses Apple's **SF Pro Text** as the UI font (Apple's small-text optical cut). It is not in the Arch repositories; install `macos-sequoia-fonts` from the AUR after the repository packages above (it needs `paru`). **LLM: ask the user to run this block themselves — `paru` installs the built package through `pacman`, so it may prompt for their password; never run it for them.**

```bash
paru -S --needed macos-sequoia-fonts
fc-cache -f
fc-match 'SF Pro Text'    # must print an "SF Pro Text" family
```

The package provides Apple's SF Pro Text/Display families among the macOS Sequoia system fonts. Step 7a sets it at 10 as the interface and document font; step 8b keys the CJK fallback on the exact `SF Pro Text` string.
