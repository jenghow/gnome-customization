[← Setup index](../Windows11-GNOME51-Setup.md) · Step 9 — Active-window accent border

## 9. Active-window accent border — custom `focus-border` extension

GNOME has no native focused-window border. This local extension draws a 3px rounded border around the focused window for non-GTK apps only, using the color configured in `~/.config/win11/border-color` (default `#0969C8`; set it with `win11-theme border '#RRGGBB'` in step 4). GTK apps get the same border from the Fluent CSS patched in step 2a; the Firefox family is skipped to avoid a double border. The border actor lives in `global.window_group` and is stacked immediately above the focused window's actor (and re-stacked whenever windows restack), so windows stacked above the focused window — such as always-on-top windows — paint over the border instead of the border painting over them, while the border stays below the taskbar, menus, overview, and notifications. Its drawing is clipped to the monitors' work areas, so it cannot show through the translucent Dash to Panel taskbar even when a window extends beneath it. Both Fluent Light and Dark carry the step 2a patch, so GTK windows keep the border in `dark`, `light`, and `mixed`. The extension draws around Meta's frame rectangle, which is the visible window edge and already excludes client-side shadows (including Chrome's Wayland CSD shadow), so the border hugs Chrome and other Chromium-based apps as well as VLC/Electron/Qt windows without per-app insets.

The extension UUID is `<FOCUS_BORDER_UUID>` (default `focus-border@win11.local`); substitute it in both paths and in `metadata.json`. This default contains no personal data — do not replace it with the user's username, email address, or hostname.

```bash
mkdir -p ~/.local/share/gnome-shell/extensions/<FOCUS_BORDER_UUID>
```

`~/.local/share/gnome-shell/extensions/<FOCUS_BORDER_UUID>/metadata.json`:

```json
{
  "uuid": "<FOCUS_BORDER_UUID>",
  "name": "Active Window Border",
  "description": "Draws a 3px focus border around the focused window for non-GTK apps (Chrome, VLC, Electron, Qt), using the color configured in ~/.config/win11/border-color. GTK apps get the same border from the patched Fluent theme CSS (step 2a).",
  "shell-version": ["51"],
  "version": 5,
  "url": ""
}
```

`~/.local/share/gnome-shell/extensions/<FOCUS_BORDER_UUID>/extension.js`:

```js
import Gio from 'gi://Gio';
import GLib from 'gi://GLib';
import Meta from 'gi://Meta';
import St from 'gi://St';

import {Extension} from 'resource:///org/gnome/shell/extensions/extension.js';
import * as Main from 'resource:///org/gnome/shell/ui/main.js';

const DEFAULT_BORDER_COLOR = '#0969C8';
const BORDER_WIDTH = 3;
const BORDER_RADIUS = 8;
const BORDER_COLOR_FILENAME = 'border-color';

// '#RGB' or '#RRGGBB' (leading '#' optional) -> [r, g, b], or null.
function parseColor(text) {
    const match = /^#?([0-9a-f]{3}|[0-9a-f]{6})$/i.exec(text.trim());
    if (!match)
        return null;
    let hex = match[1].toLowerCase();
    if (hex.length === 3)
        hex = hex.split('').map(ch => ch + ch).join('');
    const n = parseInt(hex, 16);
    return [(n >> 16) & 0xff, (n >> 8) & 0xff, n & 0xff];
}

const DEFAULT_RGB = parseColor(DEFAULT_BORDER_COLOR);
const BORDER_COLOR_PATH = GLib.build_filenamev([
    GLib.get_user_config_dir(), 'win11', BORDER_COLOR_FILENAME,
]);
const BORDER_COLOR_DIR = GLib.path_get_dirname(BORDER_COLOR_PATH);

// GTK-decorated but not GtkApplication windows — skip to avoid a double border.
const SKIP_WM_CLASSES = new Set([
    'navigator', 'firefox', 'firefox-esr', 'librewolf', 'waterfox',
]);

export default class FocusBorderExtension extends Extension {
    enable() {
        // Mutter 51 removed Clutter.Canvas, so paint on an St.DrawingArea.
        // The repaint context is in device pixels; scale it so the 3px border
        // keeps its CSS-pixel width on HiDPI displays.
        this._w = 0;
        this._h = 0;
        this._x = 0;
        this._y = 0;
        this._warned = new Set();
        this._rgb = this._readColor();
        this._colorMonitor = null;
        this._colorMonitorHandler = 0;

        this._border = new St.DrawingArea({ reactive: false });
        this._border.connect('repaint', area => {
            const cr = area.get_context();
            const [surfaceW, surfaceH] = area.get_surface_size();
            if (!this._w || !this._h || !surfaceW || !surfaceH) {
                cr.$dispose();
                return;
            }
            cr.scale(surfaceW / this._w, surfaceH / this._h);

            // Panels and docks reserve their space via struts, so the work
            // areas end at the taskbar edge. Clip to their union: a window
            // that extends under the (translucent) taskbar must not draw the
            // border on top of it. Coordinates are stage-global, translated
            // into this actor's local space.
            for (let i = 0; i < Main.layoutManager.monitors.length; i++) {
                const wa = Main.layoutManager.getWorkAreaForMonitor(i);
                cr.rectangle(wa.x - this._x, wa.y - this._y,
                    wa.width, wa.height);
            }
            cr.clip();

            this._draw(cr, this._w, this._h);
            cr.$dispose();
        });
        this._border.hide();
        // Inside the window group so it can be stacked relative to window
        // actors. Shell chrome (taskbar, menus, overview) and
        // top_window_group popups stay above the whole window group.
        global.window_group.add_child(this._border);

        this._watchColor();

        this._focusHandler = global.display.connect('notify::focus-window', this._sync.bind(this));
        this._restackHandler = global.display.connect('restacked', this._sync.bind(this));
        this._showingHandler = Main.overview.connect('showing', () => this._border.hide());
        this._hidingHandler = Main.overview.connect('hiding', () => this._sync());

        this._trackedWindow = null;
        this._handlers = [];
        this._sync();
    }

    disable() {
        if (this._colorMonitor) {
            if (this._colorMonitorHandler)
                this._colorMonitor.disconnect(this._colorMonitorHandler);
            this._colorMonitorHandler = 0;
            this._colorMonitor.cancel();
            this._colorMonitor = null;
        }

        global.display.disconnect(this._focusHandler);
        global.display.disconnect(this._restackHandler);
        Main.overview.disconnect(this._showingHandler);
        Main.overview.disconnect(this._hidingHandler);
        this._focusHandler = null;
        this._restackHandler = null;
        this._showingHandler = null;
        this._hidingHandler = null;

        this._untrack();

        if (this._border) {
            this._border.destroy();
            this._border = null;
        }
        this._w = 0;
        this._h = 0;
        this._x = 0;
        this._y = 0;
    }

    _warnOnce(key, message) {
        if (this._warned.has(key))
            return;
        this._warned.add(key);
        console.warn(`focus-border: ${message}`);
    }

    _readColor() {
        if (!GLib.file_test(BORDER_COLOR_PATH, GLib.FileTest.EXISTS))
            return DEFAULT_RGB;
        let raw;
        try {
            const [ok, bytes] = Gio.File.new_for_path(BORDER_COLOR_PATH)
                .load_contents(null);
            if (!ok)
                throw new Error('load_contents returned false');
            raw = new TextDecoder().decode(bytes);
        } catch (e) {
            this._warnOnce('unreadable',
                `cannot read ${BORDER_COLOR_PATH}: ${e.message}; using ${DEFAULT_BORDER_COLOR}`);
            return DEFAULT_RGB;
        }
        const rgb = parseColor(raw);
        if (!rgb) {
            this._warnOnce(`invalid:${raw.trim()}`,
                `invalid color in ${BORDER_COLOR_PATH}: ${JSON.stringify(raw.trim())}; using ${DEFAULT_BORDER_COLOR}`);
            return DEFAULT_RGB;
        }
        return rgb;
    }

    _watchColor() {
        try {
            // The helper creates this directory; make sure it exists so the
            // monitor works even if step 2a has not run yet.
            GLib.mkdir_with_parents(BORDER_COLOR_DIR, 0o755);
            const monitor = Gio.File.new_for_path(BORDER_COLOR_DIR)
                .monitor_directory(Gio.FileMonitorFlags.WATCH_MOVES, null);
            if (!monitor)
                throw new Error('monitor_directory returned null');
            this._colorMonitor = monitor;
            this._colorMonitorHandler = monitor.connect('changed',
                (_monitor, file, otherFile) => {
                    const names = [];
                    if (file)
                        names.push(file.get_basename());
                    if (otherFile)
                        names.push(otherFile.get_basename());
                    if (!names.includes(BORDER_COLOR_FILENAME))
                        return;
                    this._rgb = this._readColor();
                    if (this._border)
                        this._border.queue_repaint();
                });
        } catch (e) {
            this._warnOnce('monitor',
                `cannot watch ${BORDER_COLOR_DIR}: ${e.message}; color changes apply after re-login`);
        }
    }

    _untrack() {
        if (this._trackedWindow) {
            for (const id of this._handlers) {
                try {
                    this._trackedWindow.disconnect(id);
                } catch (e) {
                    // window already destroyed
                }
            }
        }
        this._handlers = [];
        this._trackedWindow = null;
    }

    _track(win) {
        if (win === this._trackedWindow)
            return;
        this._untrack();
        this._trackedWindow = win;
        if (!win)
            return;

        this._handlers = [
            win.connect('position-changed', () => this._sync()),
            win.connect('size-changed', () => this._sync()),
        ];
    }

    _shouldBorder(win) {
        if (!win || !this._border)
            return false;

        if (Main.overview.visible)
            return false;

        if (win.minimized || win.is_fullscreen())
            return false;

        if (win.maximized_horizontally || win.maximized_vertically)
            return false;

        if (win.get_tile_match() !== null)
            return false;

        const type = win.get_window_type();
        if (type !== Meta.WindowType.NORMAL &&
            type !== Meta.WindowType.DIALOG &&
            type !== Meta.WindowType.MODAL_DIALOG)
            return false;

        // GTK windows already get a crisp border from the Fluent theme CSS.
        if (win.get_gtk_application_id() ||
            win.get_gtk_unique_bus_name() ||
            win.get_gtk_application_object_path() ||
            win.get_gtk_window_object_path())
            return false;

        const names = [win.get_wm_class_instance(), win.get_wm_class()];
        if (names.some(n => typeof n === 'string' && SKIP_WM_CLASSES.has(n.toLowerCase())))
            return false;

        return true;
    }

    _draw(ctx, w, h) {
        const t = BORDER_WIDTH;
        const r = Math.max(0, Math.min(BORDER_RADIUS, (w - t) / 2, (h - t) / 2));
        const inset = t / 2;
        const x0 = inset;
        const y0 = inset;
        const x1 = w - inset;
        const y1 = h - inset;

        const [red, green, blue] = this._rgb;
        ctx.setSourceRGBA(red / 255, green / 255, blue / 255, 1.0);
        ctx.setLineWidth(t);
        ctx.newPath();
        ctx.moveTo(x0 + r, y0);
        ctx.lineTo(x1 - r, y0);
        ctx.arc(x1 - r, y0 + r, r, -Math.PI / 2, 0);          // top-right
        ctx.lineTo(x1, y1 - r);
        ctx.arc(x1 - r, y1 - r, r, 0, Math.PI / 2);            // bottom-right
        ctx.lineTo(x0 + r, y1);
        ctx.arc(x0 + r, y1 - r, r, Math.PI / 2, Math.PI);      // bottom-left
        ctx.lineTo(x0, y0 + r);
        ctx.arc(x0 + r, y0 + r, r, Math.PI, 3 * Math.PI / 2);  // top-left
        ctx.closePath();
        ctx.stroke();
    }

    _sync() {
        if (!this._border)
            return;

        const win = global.display.focus_window;
        this._track(win);

        if (!this._shouldBorder(win)) {
            this._border.hide();
            return;
        }

        const windowActor = win.get_compositor_private();
        const parent = windowActor ? windowActor.get_parent() : null;
        if (!parent) {
            this._border.hide();
            return;
        }

        // Expand the drawing area by the border width on every side. _draw()
        // strokes inside the actor's edge, so the 3px band lands just outside
        // the visible window frame. Meta's frame rect is the window's visible
        // edge and already excludes client-side shadows (including Chrome's
        // Wayland CSD shadow), so no per-app inset is applied.
        const rect = win.get_frame_rect();
        const t = BORDER_WIDTH;
        const x = rect.x;
        const y = rect.y;
        const w = rect.width + 2 * t;
        const h = rect.height + 2 * t;

        if (w <= 2 * t || h <= 2 * t) {
            this._border.hide();
            return;
        }

        this._w = w;
        this._h = h;
        // Actor origin in stage coordinates; the repaint handler uses these
        // to translate the monitors' work areas into the actor's local space.
        this._x = x - t;
        this._y = y - t;

        if (this._border.get_parent() !== parent)
            parent.add_child(this._border);

        const [parentX, parentY] = parent.get_transformed_position();
        this._border.set_size(w, h);
        this._border.set_position(this._x - parentX, this._y - parentY);
        this._border.queue_repaint();
        // Stack immediately above the focused window's actor. Higher-stacked
        // windows (e.g. always-on-top windows) are above the border in the
        // window group and paint over it; shell chrome and override-redirect
        // popups are outside the window group and stay above everything here.
        // Mutter pushes non-window window-group children to the top whenever
        // it restacks window actors, so the 'restacked' handler calls _sync()
        // again to restore this position.
        parent.set_child_above_sibling(this._border, windowActor);
        this._border.show();
    }
}
```

### Border geometry

The border is placed around `win.get_frame_rect()`, which Meta documents as the visible window edge ("what the user thinks of as the edge of the window") and explicitly excludes client-side shadows. No per-app inset table is needed or wanted: the removed `CHROMIUM_INSETS` workaround hardcoded 3/2/2/4px shadow margins and later drifted out of sync with Chrome, shifting the border inside the window and leaving a white sliver at the bottom corners. If a Chromium window's border ever looks offset after a Chrome or GNOME Shell update, disable the extension (`gnome-extensions disable <FOCUS_BORDER_UUID>`), measure a border-free screenshot against the visible window bounds, and fix the geometry against Meta's frame rect — do not reintroduce fixed per-app pixel offsets.

### Stacking

The border actor is a child of `global.window_group`, placed with `set_child_above_sibling(border, focusedWindowActor)` immediately above the focused window's actor (`win.get_compositor_private()`). This keeps it below anything stacked higher than the focused window — always-on-top windows in particular — while shell chrome (taskbar, overview, notifications) and `global.top_window_group` (override-redirect menus/popups) remain above the entire window group. GNOME Shell 51's Mutter reorders window actors inside the window group on every stack sync and lowers them to the bottom, which pushes non-window children such as the border to the top; the extension therefore listens to `global.display`'s `restacked` signal (emitted after Mutter's sync) and re-stacks the border above the focused window actor. Do not move the border back into `Main.uiGroup` above `global.window_group`: that stacks it above every window and makes the focused window's border paint over always-on-top windows.

### Border color

The color lives in `${XDG_CONFIG_HOME:-$HOME/.config}/win11/border-color` as a single `#RGB` or `#RRGGBB` line (leading `#` optional; the helper normalizes `#RGB` to `#RRGGBB`). Default when the file is absent: `#0969C8`. Set it with `win11-theme border '#7B2FF7'` (step 4), which saves the file and rewrites the GTK CSS through `win11-focus-border` (step 2a).

- **Live updates (non-GTK windows):** the extension watches the `win11` config **directory** with `Gio.FileMonitor` (`WATCH_MOVES`) and checks both `file` and `other_file` basenames for `border-color`, so it catches the helper's atomic temp+rename as well as direct writes or deletion. On a change it re-reads the file and calls `queue_repaint()`; Chrome/VLC/Electron/Qt windows change color within about a second, no logout or extension reload.
- **GTK windows:** the border comes from the Fluent theme CSS (step 2a), which the helper rewrites at the same time. GTK apps read theme CSS only at startup, so restart them after changing the color.
- **Fallback:** a missing config file silently uses `#0969C8`. An unreadable or invalid config falls back to `#0969C8` and logs one `console.warn` per problem (visible in `journalctl --user -b _COMM=gnome-shell`).
- **Revert to default:** `rm ~/.config/win11/border-color` reverts non-GTK windows live; run `win11-focus-border` afterwards to rewrite the GTK CSS with the default (or use `win11-theme border '#0969C8'`).

The step 7e enabled-extensions list loads it at the next login. To enable it immediately (the running shell may not have rescanned the new directory yet, so a failure here is harmless):

```bash
gnome-extensions enable <FOCUS_BORDER_UUID> 2>/dev/null || true
```

Editing this extension's source requires a logout/login on Shell 51.1 — the version-validation toggle refuses changed code with `A different version was loaded previously`. Updating the extension to this color-config version therefore needs one logout/login; after that, changing the color with `win11-theme border` is live for non-GTK windows (GTK apps still need a restart).
