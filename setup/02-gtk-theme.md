[← Setup index](../Windows11-GNOME51-Setup.md) · Step 2 — GTK theme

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
