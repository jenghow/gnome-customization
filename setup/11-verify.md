[← Setup index](../Windows11-GNOME51-Setup.md) · Step 11 — Log out, log in, verify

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
fc-match 'SF Pro Text'
fc-match 'emoji'        # must print an "Apple Color Emoji" family, not Noto Color Emoji
ls ~/.local/share/icons/Win11/cursors | wc -l
ls ~/.local/share/themes/Fluent-round-Dark

# Focus border: managed block present once in each of the eight Light/Dark sheets,
# and its color matches the configured color
win11-focus-border --show
BORDER_COLOR="$(win11-theme border)"
grep -cF '>>> win11 focus border' \
  ~/.themes/Fluent-round-{Light,Dark}/gtk-{3.0,4.0}/gtk{,-dark}.css
grep -cF "0 0 0 3px $BORDER_COLOR" \
  ~/.themes/Fluent-round-{Light,Dark}/gtk-{3.0,4.0}/gtk{,-dark}.css

systemctl --user is-active win11-taskbar-sync.service
win11-taskbar-sync status

# Desktop widgets: extension active, live-reload service reachable
gnome-extensions info <DESKTOP_WIDGETS_UUID> | grep State
desktop-widgets-reload
```

Visual checklist:

- [ ] Bottom 48px full-width taskbar on every display (or the single chosen display); Start centered immediately left of the app icons on **every** display and showing the blue Windows 11 logo; clock/tray/show-desktop on the right
- [ ] Taskbar clock is stacked on every display — the date above the time (e.g. `Sat, Dec 5` in the smaller line over `1:47 PM`), not a single line; 12/24h, seconds and time-only mode follow GNOME Settings
- [ ] Right edge of the desktop shows three translucent cards: Weather (city title, current temperature and condition, 5-day forecast), System (CPU, memory, GPU, storage, OS/kernel, host) and Network (interface, IPv4/IPv6, public IP). They sit behind windows and hide in the overview; `desktop-widgets-reload` prints `desktop-widgets: reloaded`
- [ ] Taskbar shows the Windows 11 acrylic tint (`#F3F3F3` light / `#202020` dark) with readable dark-on-light or light-on-dark clock and tray text
- [ ] If `<THEME_MODE>` is `mixed`: taskbar and ArcMenu are dark with white text/icons, while Files/Settings windows and app icons stay light
- [ ] `win11-taskbar-sync status` reports every detected display id seeded, and `systemctl --user is-active win11-taskbar-sync.service` prints `active`
- [ ] Chrome/Edge PWA windows show their own icon on the taskbar, not the browser's (step 7f)
- [ ] `Super` opens ArcMenu's Windows 11 layout (search, pinned grid, All Apps, power)
- [ ] Dark Fluent styling in Files and Settings; Chromium's ⋮ menu and `chrome://settings` consistently dark (restart Chromium after theme changes)
- [ ] SF Pro Text, Win11 app/folder icons, Win11 cursors, Bloom wallpaper, mica blur on panel and overview
- [ ] Emoji use Apple's artwork (Apple Color Emoji) in GNOME/GTK apps; `fc-match 'emoji'` prints an `Apple Color Emoji` family, not `Noto Color Emoji`. Firefox on Linux keeps Noto Color Emoji (see step 0a)
- [ ] Window buttons minimize/maximize/close on the right, Windows 11 style (flat, 46px, `#C42B1C` close hover) in GTK3/GTK4 apps
- [ ] GTK4/libadwaita windows use the 32px Windows 11 caption bar (`win11-titlebar win11`); GTK3 apps cap at 40px; `win11-titlebar default` restores the theme heights
- [ ] No hot-corner activation; no Activities overview at session start
- [ ] Notifications bottom-right, sliding in from the right edge
- [ ] `Super`-drag snaps windows; top-edge layout picker works
- [ ] 3px focus border in the configured color (default `#0969C8`; `win11-theme border`) on the focused window — from the patched Fluent CSS (step 2a) for GTK apps, from the extension for non-GTK apps; it hugs all four visible window edges with no overlap, gap, or white sliver at the corners (check Chrome's bottom corners), never paints over the taskbar or menus (clipped to the work area), and stays underneath an always-on-top window that overlaps the focused window
- [ ] If step 8 ran: CJK text uses the correct regional font and is ~15% larger than Latin in apps and browsers (YaHei/JhengHei/Malgun `… Scaled`; Yu Gothic stays unscaled unless added to step 8a)
- [ ] If Flatpak/Flathub apps are used: their text uses the configured fonts, not a fallback Hiragino face (step 0a.1 applied); apps that need the 8b CJK rules have the copied `fonts.conf` and were restarted
- [ ] Right-clicking an empty taskbar area shows "Mission Center"
