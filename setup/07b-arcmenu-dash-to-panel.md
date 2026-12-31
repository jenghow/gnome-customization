[← Setup index](../Windows11-GNOME51-Setup.md) · Step 7b — ArcMenu and Dash to Panel

### 7b. ArcMenu and Dash to Panel

```bash
# ArcMenu: Windows 11 layout + Start logo
dconf write /org/gnome/shell/extensions/arcmenu/menu-layout "'11'"
dconf write /org/gnome/shell/extensions/arcmenu/menu-button-icon \
  "'$HOME/.local/share/icons/win11-start-button.svg'"

# ArcMenu defaults to one button on the primary panel only; with Dash to
# Panel this puts a Start button on every display's taskbar.
dconf write /org/gnome/shell/extensions/arcmenu/multi-monitor "true"
```

`menu-layout` is global, so every ArcMenu instance uses the Windows 11 menu; `multi-monitor` controls whether the non-primary panels get an instance at all. Without it the external displays show a taskbar with no Start button.

Dash to Panel 74 stores its settings per **logical** monitor, keyed `<vendor>-<serial>` of the first physical monitor backing it. Discover every display id Mutter reports, then write the same taskbar layout for each id — this works with one display or several. The query lists physical monitors too, so the built-in panel is included even while the lid is closed; that entry is what makes the laptop display keep the same layout when the external displays are disconnected:

```bash
mapfile -t MONITOR_IDS < <(
  gdbus call --session --dest org.gnome.Mutter.DisplayConfig \
    --object-path /org/gnome/Mutter/DisplayConfig \
    --method org.gnome.Mutter.DisplayConfig.GetCurrentState \
    | grep -oE "\('[A-Za-z0-9-]+', '[A-Z]{3}', '[^']*', '[^']*'\)" \
    | sed -E "s/\('[A-Za-z0-9-]+', '([A-Z]{3})', '[^']*', '([^']*)'\)/\1-\2/" \
    | sort -u
)
printf 'Detected monitor ids:\n'
printf '  %s\n' "${MONITOR_IDS[@]}"
if [ ${#MONITOR_IDS[@]} -eq 0 ]; then
  echo "No monitor ids detected — check the DisplayConfig call before continuing." >&2
fi

# Merge one entry per detected display into the existing maps (do not
# replace them), so displays seeded earlier keep their layout — e.g. running
# this undocked does not drop the external panels. Zones: Start + app icons
# as one centered group, tray on the right. For a left-aligned taskbar
# (Start far left, Windows 11's "Left" alignment option), use "stackedTL"
# for leftBox and taskbar. The settings MUST be monitor-keyed
# objects whose values are ARRAYS (schema type "s", hence the outer single
# quotes); a bare array crashes the extension and empties the panel.
python3 -I - "${MONITOR_IDS[@]}" <<'PY'
import json, subprocess, sys

BASE = '/org/gnome/shell/extensions/dash-to-panel'
ELEMENTS = [
    {"element": "showAppsButton", "visible": False, "position": "stackedTL"},
    {"element": "activitiesButton", "visible": False, "position": "stackedTL"},
    {"element": "leftBox", "visible": True, "position": "centerMonitor"},
    {"element": "taskbar", "visible": True, "position": "centerMonitor"},
    {"element": "centerBox", "visible": True, "position": "stackedBR"},
    {"element": "rightBox", "visible": True, "position": "stackedBR"},
    {"element": "dateMenu", "visible": True, "position": "stackedBR"},
    {"element": "systemMenu", "visible": True, "position": "stackedBR"},
    {"element": "desktopButton", "visible": True, "position": "stackedBR"},
]

def read(key):
    out = subprocess.check_output(['dconf', 'read', key], text=True).strip()
    return json.loads(out[1:-1]) if out else {}

def write(key, value):
    data = json.dumps(value, separators=(',', ':'))
    subprocess.check_call(['dconf', 'write', key, "'" + data + "'"])

positions = read(BASE + '/panel-element-positions')
sizes = read(BASE + '/panel-sizes')
for mid in sys.argv[1:]:
    positions[mid] = ELEMENTS
    sizes[mid] = 48

write(BASE + '/panel-element-positions', positions)
write(BASE + '/panel-sizes', sizes)
print('Configured:', ', '.join(sorted(sys.argv[1:])))
PY

# Taskbar and favorites on every display; element-position edits in the
# preferences UI are mirrored across displays.
dconf write /org/gnome/shell/extensions/dash-to-panel/multi-monitors "true"
dconf write /org/gnome/shell/extensions/dash-to-panel/show-favorites-all-monitors "true"
dconf write /org/gnome/shell/extensions/dash-to-panel/panel-element-positions-monitors-sync "true"

# Windows 11-style running underline
dconf write /org/gnome/shell/extensions/dash-to-panel/dot-style-focused "'METRO'"
dconf write /org/gnome/shell/extensions/dash-to-panel/dot-style-unfocused "'METRO'"
```

#### Taskbar acrylic tint

`win11-theme` (step 4) gives the taskbar the Windows 11 acrylic tint on every switch: `#F3F3F3` in light mode, `#202020` in dark and mixed, at 95% opacity by default. It also sets these Blur My Shell keys:

- `panel override-background false` — required. With it on, BMS adds its `light-panel` class; under the light shell theme Fluent applies `color: rgba(255, 255, 255, 0.7) !important` to every panel button, i.e. white clock/tray text on a light taskbar. Dash to Panel's inline background beats the class anyway, so the class only breaks the text.
- `pipeline-auto-mode false` and `pipeline` on every shell component (`panel`, `overview`, `popup`, `appfolder`, `dash-to-dock`, `coverflow-alt-tab`, `lockscreen`, `screenshot`, `window-list`) — `win11-theme` selects the blur pipeline from the shell theme: `pipeline_default` (`pipeline_dock` for the dock), the dark pipeline, which multiplies the blurred backdrop's brightness by 0.6, in `dark` and `mixed`; `pipeline_default_light` (`pipeline_dock_light`, brightness 1.0 plus a white overlay) in `light`. Auto mode cannot be used here: it picks light/dark from `color-scheme`, which stays `prefer-light` in `mixed`, and the default light pipeline blends its 50% white overlay in Normal mode, which turns the dark `#202020` taskbar tint, overview backdrop and popups light grey.
- BMS 81 style enums — `overview style-components` (with `override-overview-component-style true`), `appfolder style-dialogs`, `dash-to-dock style-dash-to-dock` and `popup style-popup` are set to `1` (dark) in `dark`/`mixed` and `0` (light) in `light`. BMS 81 renumbered the popup/dock/folder enums to 0 light / 1 dark / 2 automatic without migrating saved values, and automatic resolves light under `prefer-light`.
- `popup override-background` — `true` in light/dark, `false` in mixed. BMS chooses its popup style from `color-scheme`, which stays `prefer-light` in mixed mode; leaving it on would force the light popup background over Fluent Dark and ArcMenu would stay white.

In mixed mode the shell theme is Fluent Dark, so the panel text and status icons are white from the theme while GTK apps, titlebars and the Win11 app icons remain light. The rest of the shell chrome (date/system menus, notifications) follows the dark shell theme.

At the default 0.95 the taskbar is nearly opaque; over the light Bloom wallpaper it stays close to `#F3F3F3`. Lower it for a stronger acrylic effect — at `0.80` noticeably more of the blurred wallpaper shows through while the tint still keeps the clock and tray legible; `1.0` gives a solid taskbar.

`win11-theme` rewrites these keys on every switch, so set the opacity in `~/.config/win11/panel-opacity` instead of editing `trans-panel-opacity` directly, then rerun the active mode:

```bash
# 80% tint for a stronger acrylic effect
mkdir -p ~/.config/win11
echo 0.80 > ~/.config/win11/panel-opacity
win11-theme mixed    # or dark / light
```

Display choices:

- **1 or more displays, same layout:** the commands above; the taskbar and a Start button are shown on every display.
- **Single display only:** set Dash to Panel's `multi-monitors` to `false` (ArcMenu's `multi-monitor` can stay `true` — with one panel it still shows a single button).
- **Start on the primary display only:** set ArcMenu's `multi-monitor` to `false` and leave Dash to Panel's `multi-monitors` at `true`.
- **Per-display window lists:** set `isolate-monitors` to `true` so each taskbar shows only that display's windows.
- **Different layout per display:** set `panel-element-positions-monitors-sync` to `false`, then adjust each display in Dash to Panel preferences.
- **Added or rearranged displays later:** the automatic sync service in step 7g seeds a new display id within about a second; the manual block above is only the initial seed or a fallback.

Panel position changes apply live. The clock is still a single line at this point; step 7h replaces it with the two-line Windows 11 layout.
