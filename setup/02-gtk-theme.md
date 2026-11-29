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
