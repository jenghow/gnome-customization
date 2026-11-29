[← Setup index](../Windows11-GNOME51-Setup.md) · Step 7c — Notifications

### 7c. Notifications — bottom-right, slide in from the right

```bash
dconf write /org/gnome/shell/extensions/notification-banner-reloaded/anchor-horizontal "1"   # 0 left / 1 right / 2 center
dconf write /org/gnome/shell/extensions/notification-banner-reloaded/anchor-vertical "1"     # 0 top / 1 bottom / 2 center
dconf write /org/gnome/shell/extensions/notification-banner-reloaded/animation-direction "1" # 0 left / 1 right / 2 top / 3 bottom
dconf write /org/gnome/shell/extensions/notification-banner-reloaded/padding-vertical "56"   # clears the 48px taskbar + 8px gap
dconf write /org/gnome/shell/extensions/notification-banner-reloaded/padding-horizontal "12"
```

If banners still appear at the top, the extension is not running — check its state (1 = ENABLED, 4 = OUT_OF_DATE) in step 11 and re-apply the step 6 metadata bump.
