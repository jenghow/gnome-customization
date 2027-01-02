[← Setup index](../Windows11-GNOME51-Setup.md) · Step 12 — Uninstall / revert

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
rm -rf ~/.local/share/gnome-shell/extensions/<FOCUS_BORDER_UUID> \
       ~/.local/share/gnome-shell/extensions/<STACKED_CLOCK_UUID> \
       ~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID>

# Desktop widgets: config, caches, reload CLI, and runtime snapshots
rm -rf ~/.config/desktop-widgets ~/.cache/desktop-widgets
rm -f ~/.local/bin/desktop-widgets-reload
rm -rf "${XDG_RUNTIME_DIR:-/run/user/$(id -u)}/desktop-widgets-reload"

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
rm -f ~/.config/fontconfig/fonts.conf ~/.config/fontconfig/conf.d/00-apple-emoji.conf
rm -f ~/.local/bin/win11-theme ~/.local/bin/win11-titlebar ~/.local/bin/win11-focus-border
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

Also revert the system-wide Flatpak font-cache drop-in from step 0a.1 (sudo; the LLM must ask the user to run it):

```bash
sudo rm -f /etc/fonts/conf.d/99-macos-sequoia-flatpak-fontfix.conf
sudo fc-cache -f
```

Remove the per-app fontconfig copies from step 8b (and any older Hiragino workaround files in the same place):

```bash
rm -f ~/.var/app/*/config/fontconfig/fonts.conf
```

Packages installed from the repos/AUR (`macos-sequoia-fonts`, `gnome-shell-extension-blur-my-shell`, `win2xcur`, `python-fonttools`, …) can be removed with `paru -Rns` / `pacman -Rns` if no longer wanted.
