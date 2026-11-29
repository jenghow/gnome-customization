[← Setup index](../Windows11-GNOME51-Setup.md) · Step 9 — Active-window accent border

## 9. Active-window accent border — custom `focus-border` extension

GNOME has no native focused-window border. This local extension draws a 3px `#0969C8` rounded border around the focused window for non-GTK apps only (GTK apps get the same border from Fluent's CSS; the Firefox family is skipped to avoid a double border). The border actor is stacked directly above the window group — below the taskbar, menus, overview, and notifications — and its drawing is clipped to the monitors' work areas, so it cannot paint over the Dash to Panel taskbar even when a window extends beneath it.

The extension UUID is `<FOCUS_BORDER_UUID>` (default `focus-border@win11.local`); substitute it in both paths and in `metadata.json`. This default contains no personal data — do not replace it with the user's username, email address, or hostname.

```bash
mkdir -p ~/.local/share/gnome-shell/extensions/<FOCUS_BORDER_UUID>
```

`~/.local/share/gnome-shell/extensions/<FOCUS_BORDER_UUID>/metadata.json`:

```json
{
  "uuid": "<FOCUS_BORDER_UUID>",
  "name": "Active Window Border (#0969C8)",
  "description": "Draws a 3px #0969C8 border around the focused window for non-GTK apps (Chrome, VLC, Electron, Qt). GTK apps get the same border natively from the Fluent theme CSS.",
  "shell-version": ["51"],
  "version": 3,
  "url": ""
}
```

`~/.local/share/gnome-shell/extensions/<FOCUS_BORDER_UUID>/extension.js`:

```js
import Meta from 'gi://Meta';
import St from 'gi://St';

import {Extension} from 'resource:///org/gnome/shell/extensions/extension.js';
import * as Main from 'resource:///org/gnome/shell/ui/main.js';

const BORDER_COLOR = '#0969C8';
const BORDER_WIDTH = 3;
const BORDER_RADIUS = 8;

function hexToRgb(hex) {
    const n = parseInt(hex.slice(1), 16);
    return [(n >> 16) & 0xff, (n >> 8) & 0xff, n & 0xff];
}
const [CR, CG, CB] = hexToRgb(BORDER_COLOR);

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
        Main.uiGroup.add_child(this._border);

        this._focusHandler = global.display.connect('notify::focus-window', this._sync.bind(this));
        this._showingHandler = Main.overview.connect('showing', () => this._border.hide());
        this._hidingHandler = Main.overview.connect('hiding', () => this._sync());

        this._trackedWindow = null;
        this._handlers = [];
        this._sync();
    }

    disable() {
        global.display.disconnect(this._focusHandler);
        Main.overview.disconnect(this._showingHandler);
        Main.overview.disconnect(this._hidingHandler);
        this._focusHandler = null;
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

        ctx.setSourceRGBA(CR / 255, CG / 255, CB / 255, 1.0);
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

        // Expand the drawing area by the border width on every side. _draw()
        // strokes inside the actor's edge, so the 3px band lands just outside
        // the window frame and never covers app content.
        const rect = win.get_frame_rect();
        const t = BORDER_WIDTH;
        const w = rect.width + 2 * t;
        const h = rect.height + 2 * t;

        this._w = w;
        this._h = h;
        this._x = rect.x - t;
        this._y = rect.y - t;
        this._border.set_size(w, h);
        this._border.set_position(this._x, this._y);
        this._border.queue_repaint();
        // Above the windows, below every shell chrome actor (taskbars,
        // popups, overview, screen shield, notifications). `null` here would
        // put the border on top of the taskbar.
        Main.uiGroup.set_child_above_sibling(this._border,
            global.window_group);
        this._border.show();
    }
}
```

The step 7e enabled-extensions list loads it at the next login. To enable it immediately (the running shell may not have rescanned the new directory yet, so a failure here is harmless):

```bash
gnome-extensions enable <FOCUS_BORDER_UUID> 2>/dev/null || true
```

Editing this extension's source requires a logout/login on Shell 51.1 — the version-validation toggle refuses changed code with `A different version was loaded previously`.
