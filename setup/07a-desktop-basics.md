[← Setup index](../Windows11-GNOME51-Setup.md) · Step 7a — Desktop basics

## 7. Desktop and extension settings

### 7a. Desktop basics

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Win11'
gsettings set org.gnome.desktop.interface cursor-size 24        # 32 = Windows 100%
gsettings set org.gnome.desktop.interface accent-color 'blue'
gsettings set org.gnome.desktop.interface font-name '<UI_FONT_FAMILY> 10'
gsettings set org.gnome.desktop.interface document-font-name '<UI_FONT_FAMILY> 10'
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

`<UI_FONT_FAMILY>` is the exact family name printed by `fc-match 'SF Pro Text'` after step 0a; substitute it literally, including spaces. Size 10 is the tuned default for SF Pro Text (Apple's small-text optical cut); raise it to 10.5 if the desktop text feels too small.
