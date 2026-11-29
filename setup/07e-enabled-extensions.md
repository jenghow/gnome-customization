[← Setup index](../Windows11-GNOME51-Setup.md) · Step 7e — Enabled-extension list

### 7e. Pin the enabled-extension list

Write the complete list before the logout; this **replaces** the current list, so merge anything else you want to keep:

```bash
# <FOCUS_BORDER_UUID> defaults to focus-border@win11.local.
# Never use the user's username, email address, or hostname in this UUID.
dconf write /org/gnome/shell/enabled-extensions "['user-theme@gnome-shell-extensions.gcampax.github.com', 'blur-my-shell@aunetx', 'arcmenu@arcmenu.com', 'dash-to-panel@jderose9.github.com', 'notification-banner-reloaded@marcinjakubowski.github.com', 'no-overview@fthx', 'appindicatorsupport@rgcjonas.gmail.com', 'tilingshell@ferrarodomenico.com', '<FOCUS_BORDER_UUID>']"
```

Unknown UUIDs are ignored, so listing `<FOCUS_BORDER_UUID>` before step 9 installs it is harmless.
