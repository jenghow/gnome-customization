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
- The UI font and Apple Color Emoji (`macos-sequoia-fonts`) are installed in step 0a; the remaining AUR packages (`win2xcur`, `gtk-engine-murrine`, `gnome-shell-extension-blur-my-shell`) are installed in step 1.

### 0a. UI font — SF Pro Text and Apple Color Emoji (AUR)

The Windows 11 look uses Apple's **SF Pro Text** as the UI font (Apple's small-text optical cut) and Apple's **Apple Color Emoji** for emoji. Neither is in the Arch repositories; install `macos-sequoia-fonts` from the AUR after the repository packages above (it needs `paru`). **LLM: ask the user to run this block themselves — `paru` installs the built package through `pacman`, so it may prompt for their password; never run it for them.**

```bash
paru -S --needed macos-sequoia-fonts
fc-cache -f
fc-match 'SF Pro Text'    # must print an "SF Pro Text" family
```

**Emoji must use Apple Color Emoji, not Noto Color Emoji.** CachyOS ships `noto-fonts-emoji`, and fontconfig's stock `/etc/fonts/conf.d/45-generic.conf` ranks `Noto Color Emoji` first for the generic `emoji` family, so `fc-match 'emoji'` keeps returning Noto even after `macos-sequoia-fonts` is installed. Write this user-level drop-in so every emoji pattern — the generic `emoji` family and per-character emoji fallback, all of which carry fontconfig's emoji language `und-zsye` — prefers the Apple set:

```bash
mkdir -p ~/.config/fontconfig/conf.d
cat > ~/.config/fontconfig/conf.d/00-apple-emoji.conf <<'EOF'
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
<fontconfig>
  <!-- Emoji must use Apple Color Emoji (macos-sequoia-fonts), not the stock
       Noto Color Emoji that 45-generic.conf ranks first for the generic
       "emoji" family. Emoji patterns carry lang=und-zsye. -->
  <match target="pattern">
    <test name="lang"><string>und-zsye</string></test>
    <edit name="family" mode="prepend" binding="strong">
      <string>Apple Color Emoji</string>
    </edit>
  </match>
</fontconfig>
EOF
fc-match 'emoji'    # must print an "Apple Color Emoji" family, not Noto Color Emoji
```

- The package provides Apple's SF Pro Text/Display families and Apple Color Emoji among the macOS Sequoia system fonts. Step 7a sets SF Pro Text at 10 as the interface and document font; step 8b keys the CJK fallback on the exact `SF Pro Text` string and repeats this Apple emoji rule in `fonts.conf` (keep it there too: the Flatpak per-app copies in step 8b copy only `fonts.conf`).
- `fc-match 'emoji'` printing `Noto Color Emoji` means the drop-in is missing or `macos-sequoia-fonts` is not installed. Restart open apps afterwards (log out/in for GNOME Shell) — they cache fontconfig at startup.
- Flatpak apps do not read the host `~/.config/fontconfig/`: if the user runs Flatpak apps and skips optional step 8, copy the drop-in into each app's sandbox (`~/.var/app/<app-id>/config/fontconfig/conf.d/00-apple-emoji.conf`); step 8b's Flatpak copy carries the equivalent rule in `fonts.conf`.
- **Firefox is the exception:** Firefox on Linux cannot render Apple Color Emoji's sbix color bitmaps (it loads the family but draws no glyphs) and resolves families itself instead of following fontconfig aliases. Its default `font.name-list.emoji` (`Noto Color Emoji, Twemoji Mozilla`) therefore keeps Noto Color Emoji; setting that pref to `Apple Color Emoji` only falls back to Firefox's bundled Twemoji Mozilla. Leave Firefox's pref alone — the Apple preference applies to GTK/GNOME apps.

### 0a.1 System-wide Flatpak font-cache fix (sudo)

`macos-sequoia-fonts` hides its private macOS faces by deleting their family names at font-cache **scan** time (`90-macos-sequoia-internal.conf`). Flatpak apps reuse the host-built font cache but do not load that rule, so those faces end up with an **empty family**; fontconfig then treats an empty family as a perfect match for every font request, and every Flatpak app renders all text in Apple's hidden Hiragino face. Fix the shared cache once — it covers every current and future Flathub app. **LLM: ask the user to run this block themselves — it needs sudo; never run it for them. Wait for confirmation, then verify.**

```bash
sudo tee /etc/fonts/conf.d/99-macos-sequoia-flatpak-fontfix.conf >/dev/null <<'EOF'
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "fonts.dtd">
<fontconfig>
  <!-- macos-sequoia-fonts deletes hidden Apple face families at scan time in
       90-macos-sequoia-internal.conf. Flatpak sandboxes do not run those scan
       rules but reuse the host-built caches, so those faces end up with an
       empty family; fontconfig then treats an empty family as a perfect match
       for every request. Give every face in this tree a non-empty family so
       the shared host caches are safe for sandboxed apps. -->
  <match target="scan">
    <test name="file" compare="contains"><string>/usr/share/fonts/macos-sequoia/</string></test>
    <edit name="family" mode="append" binding="weak"><string>Hidden Apple UI</string></edit>
  </match>
</fontconfig>
EOF
sudo fc-cache -f /usr/share/fonts/macos-sequoia
```

- The drop-in is read only by host fontconfig; Flatpak apps never read it. It works through the **cache**: every host scan now records a non-empty family for the hidden faces, and the sandboxes reuse that metadata.
- It sorts after `90-macos-sequoia-internal.conf` (`99` > `90`) and survives `macos-sequoia-fonts` updates. Re-run `sudo fc-cache -f /usr/share/fonts/macos-sequoia` after updating the font package.
- Side effect: font pickers show one extra `Hidden Apple UI` family (covering all Apple faces). Nothing requests it, so rendering is unchanged.

Verify (no sudo):

```bash
fc-cat /var/cache/fontconfig/*-le64.cache-* 2>/dev/null \
  | grep -m1 '"HiraginoSans-W4.ttc" 1'
```

The entry must contain `Hidden Apple UI`; if it starts with an empty family (`"HiraginoSans-W4.ttc" 1 ":familylang=…`), the rebuild did not apply the drop-in. Restart any Flatpak app that was already running so it picks up the new cache.
