[← Setup index](../Windows11-GNOME51-Setup.md) · Step 7h — Stacked date/time clock

### 7h. Windows 11 stacked clock — custom `dtp-stacked-clock` extension

Windows 11's taskbar clock is stacked in two lines, while Dash to Panel's horizontal taskbar renders GNOME's date menu as a single line (e.g. `Sat, Dec 5 1:47 PM`); its built-in stacked formatting only applies to vertical panels. This local extension re-formats the date-menu label of every Dash to Panel panel into:

```text
Sat, Dec 5
1:47 PM
```

The date line is drawn one Pango size smaller than the time and always includes the short weekday; month and weekday names come from `Intl.DateTimeFormat`, so they follow the session locale. The time follows `clock-format` (12h/24h) and `clock-show-seconds`; with `clock-show-date` off the clock collapses back to a single time-only line.

GNOME binds its `WallClock` directly to the label text and rewrites it every tick, so the extension re-applies its markup on each `notify::clock`. It hooks every Dash to Panel panel's `statusArea.dateMenu` (plus the stock panel's date menu as a fallback), and rebuilds those hooks when Dash to Panel creates panels or changes state — so multi-monitor taskbars all get the stacked clock.

The UUID is `<STACKED_CLOCK_UUID>` (default `dtp-stacked-clock@win11.local`); substitute it in the path and in `metadata.json`. As with `<FOCUS_BORDER_UUID>`, do not use the user's username, email address, or hostname.

```bash
mkdir -p ~/.local/share/gnome-shell/extensions/<STACKED_CLOCK_UUID>
```

`~/.local/share/gnome-shell/extensions/<STACKED_CLOCK_UUID>/metadata.json`:

```json
{
  "uuid": "<STACKED_CLOCK_UUID>",
  "name": "DTP Stacked Clock",
  "description": "Two-line Windows 11 style clock for Dash to Panel: date above the time.",
  "shell-version": ["51"],
  "version": 1
}
```

`~/.local/share/gnome-shell/extensions/<STACKED_CLOCK_UUID>/extension.js`:

```js
// Stacked (Windows 11 style) clock for Dash to Panel.
//
// Renders the date above the time in every Dash to Panel clock:
//
//   Sat, Dec 5
//   1:37 PM
//
// The GNOME date menu binds its WallClock straight to the label text, so we
// re-apply our markup after each clock tick. To get time above date instead,
// set DATE_ON_TOP to false (and log out/in to reload, since GNOME caches
// extension modules for the whole session).

import {Extension} from 'resource:///org/gnome/shell/extensions/extension.js';
import * as Main from 'resource:///org/gnome/shell/ui/main.js';
import Gio from 'gi://Gio';
import GLib from 'gi://GLib';

const DTP_UUID = 'dash-to-panel@jderose9.github.com';
const INTERFACE_SCHEMA = 'org.gnome.desktop.interface';

const DATE_ON_TOP = true;
// Pango relative size for the date line ("smaller", "x-small", ...).
// Time keeps the panel's normal font size.
const DATE_SIZE = 'smaller';

export default class DtpStackedClockExtension extends Extension {
    enable() {
        this._settings = new Gio.Settings({schema_id: INTERFACE_SCHEMA});
        this._settingsIds = [
            'clock-format',
            'clock-show-date',
            'clock-show-seconds',
        ].map(key =>
            this._settings.connect(`changed::${key}`, () => this._updateAll())
        );

        this._targets = [];
        this._dtpEmitter = null;
        this._dtpPanelsId = 0;

        this._dtpStateId = Main.extensionManager.connect(
            'extension-state-changed',
            (_manager, extension) => {
                if (extension.uuid === DTP_UUID)
                    this._rebuildTargets();
            });

        this._rebuildTargets();
    }

    disable() {
        this._teardownTargets();
        this._removeDtpListener();

        if (this._dtpStateId) {
            Main.extensionManager.disconnect(this._dtpStateId);
            this._dtpStateId = 0;
        }

        this._settingsIds.forEach(id => this._settings.disconnect(id));
        this._settingsIds = [];
        this._settings = null;
    }

    _addDtpListener() {
        const emitter = global.dashToPanel;
        if (!emitter || this._dtpEmitter === emitter)
            return;

        this._removeDtpListener();
        this._dtpEmitter = emitter;
        this._dtpPanelsId = emitter.connect('panels-created',
            () => this._rebuildTargets());
    }

    _removeDtpListener() {
        if (this._dtpEmitter && this._dtpPanelsId) {
            try {
                this._dtpEmitter.disconnect(this._dtpPanelsId);
            } catch (e) {
                // Emitter already destroyed.
            }
        }

        this._dtpEmitter = null;
        this._dtpPanelsId = 0;
    }

    _rebuildTargets() {
        this._teardownTargets();
        this._addDtpListener();

        const dateMenus = new Set();
        const panels = global.dashToPanel?.panels;

        if (Array.isArray(panels)) {
            for (const panel of panels) {
                const dateMenu = panel?.statusArea?.dateMenu;
                if (dateMenu)
                    dateMenus.add(dateMenu);
            }
        }

        // Fallback when Dash to Panel isn't running (or hasn't finished
        // creating panels yet).
        const mainDateMenu = Main.panel?.statusArea?.dateMenu;
        if (mainDateMenu)
            dateMenus.add(mainDateMenu);

        for (const dateMenu of dateMenus)
            this._addTarget(dateMenu);

        this._updateAll();
    }

    _addTarget(dateMenu) {
        const clock = dateMenu._clock;
        const label = dateMenu._clockDisplay;

        if (!clock || !label)
            return;

        const target = {
            clock,
            label,
            clutterText: label.clutter_text,
            handlerId: 0,
        };

        target.handlerId = clock.connect('notify::clock',
            () => this._updateTarget(target));

        this._targets.push(target);
        this._updateTarget(target);
    }

    _teardownTargets() {
        for (const target of this._targets) {
            try {
                target.clock.disconnect(target.handlerId);
            } catch (e) {
                // Clock already gone.
            }

            try {
                target.clutterText.set_use_markup(false);
                target.label.text = target.clock.clock;
            } catch (e) {
                // Label already destroyed (e.g. monitor was unplugged).
            }
        }

        this._targets = [];
    }

    _updateAll() {
        for (const target of this._targets)
            this._updateTarget(target);
    }

    _updateTarget(target) {
        try {
            // set_text() would reset the markup flag, so use set_markup().
            target.clutterText.set_markup(this._buildMarkup());
        } catch (e) {
            console.error(`[dtp-stacked-clock] Failed to update clock: ${e}`);
        }
    }

    _buildMarkup() {
        const {date, time} = this._formatNow();

        const timeMarkup = GLib.markup_escape_text(time, -1);
        if (!date)
            return timeMarkup;

        const dateMarkup = `<span size="${DATE_SIZE}">${
            GLib.markup_escape_text(date, -1)
        }</span>`;

        return DATE_ON_TOP
            ? `${dateMarkup}\n${timeMarkup}`
            : `${timeMarkup}\n${dateMarkup}`;
    }

    _formatNow() {
        const now = new Date();
        const use12h = this._settings.get_string('clock-format') === '12h';
        const showSeconds = this._settings.get_boolean('clock-show-seconds');

        const time = new Intl.DateTimeFormat(undefined, {
            hour: 'numeric',
            minute: '2-digit',
            ...(showSeconds ? {second: '2-digit'} : {}),
            hour12: use12h,
            hourCycle: use12h ? 'h12' : 'h23',
        }).format(now);

        if (!this._settings.get_boolean('clock-show-date'))
            return {date: '', time};

        const date = new Intl.DateTimeFormat(undefined, {
            weekday: 'short',
            month: 'short',
            day: 'numeric',
        }).format(now);

        return {date, time};
    }
}
```

`DATE_ON_TOP` is `true` (date above time); set it to `false` to put the time above the date. `DATE_SIZE` controls the date line's relative Pango size (the time keeps the panel's normal font size).

Step 7e's enabled-extension list already contains `<STACKED_CLOCK_UUID>`; unknown UUIDs are ignored, so if step 7e ran before this file, the extension starts at the logout in step 11. When adding it to an existing setup, enable it explicitly:

```bash
gnome-extensions enable <STACKED_CLOCK_UUID> 2>/dev/null || true
```

This extension cannot hot-load: Shell 51 scans extension directories only at startup and caches extension ES modules for the whole session. Installing it — or editing `extension.js` later — only takes effect after a logout/login; disable/enable refuses changed source with `A different version was loaded previously. You need to log out for changes to take effect.` The step 11 logout covers the initial install.
