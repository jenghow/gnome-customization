[← Setup index](../Windows11-GNOME51-Setup.md) · Step 7i — Desktop widgets

### 7i. Right-edge desktop widgets — custom `desktop-widgets` extension

GNOME's desktop shows only the wallpaper. This local extension adds a column of three translucent cards on the right edge of the primary monitor: the weather (today plus a 5-day forecast), the machine's static specifications, and its network addresses. The column lives in the desktop layer, so it paints above the wallpaper and below every window, the focus border, the taskbar, menus and notifications, and it disappears automatically while the overview is open.

**Cards**

- **Weather** — location title, current icon and temperature, condition, feels-like / humidity / wind, and a 5-day forecast (Today, weekday, icon, max / min). Data comes from [Open-Meteo](https://open-meteo.com) (`api.open-meteo.com/v1/forecast`), which is free and needs no API key, and refreshes every 30 minutes by default (60-second retry after a failure). The configured `city` name is resolved to coordinates through Open-Meteo's geocoding API (`geocoding-api.open-meteo.com/v1/search`) the first time it is used. The last successful forecast and the geocoded cities are cached under `~/.cache/desktop-widgets/`, so the card shows data immediately after login and while offline.
- **System** — CPU model with core/thread count (`lscpu -J`), total memory (`/proc/meminfo`), GPU (`lspci -vmm -d ::0300`), physical disks (`lsblk -J`), OS and kernel (`/etc/os-release`, `/proc/sys/kernel/osrelease`) and hostname. These are specifications only — no usage sampling and no timer; the values are read once whenever the widget loads (that is, on every login) so they follow hardware changes across reboots.
- **Network** — every non-loopback interface with a global IPv4/IPv6 address from `ip -j addr show`, plus the public IPv4 address from `api.ipify.org`, refreshed every 60 seconds by default. Loopback and IPv6 link-local (`fe80::`) addresses are omitted.

### Placement and stacking

The widget root is added to `Main.layoutManager._backgroundGroup` — the `Meta.BackgroundGroup` GNOME Shell 51 keeps as the bottom child of `global.window_group`, alongside the wallpaper actors. Children added there paint above the wallpaper and below every window actor (and the step 9 focus border); the taskbar, menus and notifications live in `Main.uiGroup` above the whole window group. The overview hides `window_group`, so the widget hides with it, and maximized or fullscreen windows cover it naturally. The actor is non-reactive, so clicks fall through to the desktop. The column is 340 px wide, sits `RIGHT_MARGIN` (44 px) from the right edge of the primary monitor's work area (which already excludes the 48 px taskbar), is vertically centred, clamps 24 px from the top (`TOP_MARGIN`), and repositions on `monitors-changed` and `workareas-changed`.

### Appearance

Card surfaces and spacing live in `widgets.css` (rounded 10 px, translucent white `rgba(255, 255, 255, 0.74)`, 1 px border, soft shadow). Font family, font size and text color are deliberately not in the CSS: the `appearance` section of `config.json` is applied as inline St styles (`font-family`, `font-size`, `color`) to every label and symbolic icon, with secondary text drawn at reduced alpha of the same color. Editing the config restyles the widget live without reloading the extension.

### Live reload

GNOME Shell 51 scans extension directories only at startup, imports `extension.js` once per session, caches ES modules for the whole session, and exposes no reload API. The extension therefore reloads itself:

- `extension.js` is a small **loader** — the module the Shell caches. On `enable()`, and again 300 ms after any `.js` or `.css` file beside it changes (directory `Gio.FileMonitor`), it copies the current sources into a fresh revision directory under `$XDG_RUNTIME_DIR/desktop-widgets-reload/rev-*`, removes the previous revision, and imports `impl.js` from that new URL with a `?rev=…` query. The query string bypasses gjs's ESM module cache; because relative imports do not inherit it, the snapshot copy gives every helper module a fresh URL too. A load error (syntax error, bad import) is caught and logged as `[desktop-widgets] load failed: …`; the widget hides, the shell is unaffected, and the next successful save reloads it.
- `impl.js` implements the widget lifecycle. It loads `widgets.css` itself from the revision directory through `St.ThemeContext.get_for_stage(global.stage).get_theme().load_stylesheet()` / `unload_stylesheet()`. The file is deliberately **not** named `stylesheet.css`: the Shell auto-loads only that name, once, and would not swap it on reload.
- **Theme reloads (load-bearing):** `Main.loadTheme()` — called by `user-theme` on shell-theme changes and at every lock/unlock, and by the Shell on `color-scheme`/high-contrast changes — builds a **new** `St.Theme` and copies every custom stylesheet path from the previous theme into it. A stale path to a deleted `rev-*/widgets.css` makes `Main.loadTheme()` throw before it swaps the theme, so the Shell stays on the light fallback theme (dark tray text/icons over Dash to Panel's dark taskbar) and `user-theme` ends up in the ERROR state. `impl.js` therefore (a) unloads from the theme that is **current at unload time**, not the one captured at load, and (b) prunes every custom stylesheet under the snapshot directory before loading its own, so old revision paths left by a theme swap cannot linger. Keep both when editing `impl.js`.
- While enabled, the loader owns the session-bus name `<DESKTOP_WIDGETS_DBUS_NAME>` and exports `<DESKTOP_WIDGETS_DBUS_NAME>.Reload()` at `/org/win11/DesktopWidgets` (returns `(bs)`: success and message). The `desktop-widgets-reload` CLI calls it. Saving an extension file and running the CLI are equivalent; the CLI additionally reports success or the load error.

Only edits to `extension.js` itself still require a logout/login — the Shell caches that module (and can refuse changed sources with `A different version was loaded previously. You need to log out for changes to take effect.`). Edits to `impl.js`, `widget.js`, `config.js`, `weather.js`, `geocode.js`, `system.js`, `network.js`, `http.js` or `widgets.css` apply on save, or on demand with `desktop-widgets-reload`.

| File | Purpose |
|---|---|
| `extension.js` | Loader: Shell entry point, revision snapshots, live reload, D-Bus reload service |
| `impl.js` | Widget lifecycle: placement, timers, config watching, weather and network refresh |
| `widget.js` | St actor tree: weather, system and network cards; inline appearance styles |
| `config.js` | Config schema, defaults, validation and clamping; unit symbols |
| `weather.js` | Open-Meteo forecast request, WMO code to label/icon table, forecast cache |
| `geocode.js` | City-name to coordinates lookup (Open-Meteo geocoding) and cache |
| `system.js` | One-shot specification probes |
| `network.js` | `ip -j addr show` parser and public IP request |
| `http.js` | libsoup 3 JSON GET helper (promisify guard shared across reloads) |
| `widgets.css` | Card surfaces and spacing only |
| `metadata.json` | Extension manifest |

The UUID is `<DESKTOP_WIDGETS_UUID>` (default `desktop-widgets@win11.local`) and the D-Bus name is `<DESKTOP_WIDGETS_DBUS_NAME>` (default `org.win11.DesktopWidgets`, object path `/org/win11/DesktopWidgets`); substitute both in the files below. Neither default contains personal data — do not replace them with the user's username, email address, or hostname.

```bash
mkdir -p ~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID> ~/.local/bin
```
`~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID>/metadata.json`:

```json
{
  "uuid": "<DESKTOP_WIDGETS_UUID>",
  "name": "Desktop Widgets",
  "description": "Right-side desktop widget column: weather (today + 5-day forecast), static system specifications, and network addresses (LAN IPv4/IPv6 + public IP). Font family, text size and text color are configurable in ~/.config/desktop-widgets/config.json.",
  "shell-version": ["51"],
  "version": 1,
  "url": ""
}
```
`~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID>/extension.js`:

```js
// Desktop Widgets — extension loader with live reload.
//
// GNOME Shell imports this entry file once per session and caches the module,
// so the widget itself lives in impl.js. On enable(), and again whenever a
// .js or .css file next to this loader changes, the loader copies the current
// sources into a fresh revision directory and imports impl.js from there.
// Distinct URLs bypass gjs's ESM module cache, so edits to impl.js, the
// helper modules and widgets.css apply on save without logging out.
// The same reload can be triggered on demand with the `desktop-widgets-reload`
// CLI (D-Bus <DESKTOP_WIDGETS_DBUS_NAME>.Reload).
// Only edits to this loader file itself still require a logout/login.

import Gio from 'gi://Gio';
import GLib from 'gi://GLib';

import {Extension} from 'resource:///org/gnome/shell/extensions/extension.js';

const LOADER_FILENAME = 'extension.js';
const ENTRY_FILENAME = 'impl.js';
const SNAPSHOT_DIRNAME = 'desktop-widgets-reload';
const RELOAD_DELAY_MS = 300;

// Session-bus service used by the `desktop-widgets-reload` CLI.
const RELOAD_BUS_NAME = '<DESKTOP_WIDGETS_DBUS_NAME>';
const RELOAD_OBJECT_PATH = '/org/win11/DesktopWidgets';
const RELOAD_INTERFACE = `<node>
  <interface name="<DESKTOP_WIDGETS_DBUS_NAME>">
    <method name="Reload">
      <arg type="b" name="success" direction="out"/>
      <arg type="s" name="message" direction="out"/>
    </method>
  </interface>
</node>`;

export default class DesktopWidgetsExtension extends Extension {
    enable() {
        this._disabled = false;
        this._loadSeq = 0;
        this._reloadId = 0;
        this._impl = null;
        this._snapshotDir = null;
        this._sourceMonitor = null;
        this._sourceMonitorId = 0;
        this._dbusExport = null;
        this._busNameId = 0;
        this._watchSources();
        this._exportReloadService();
        this._load().catch(e => console.error(`[desktop-widgets] load failed: ${e.message}`));
    }

    disable() {
        this._disabled = true;
        this._loadSeq++;
        if (this._reloadId) {
            GLib.source_remove(this._reloadId);
            this._reloadId = 0;
        }
        if (this._sourceMonitor) {
            if (this._sourceMonitorId)
                this._sourceMonitor.disconnect(this._sourceMonitorId);
            this._sourceMonitorId = 0;
            this._sourceMonitor.cancel();
            this._sourceMonitor = null;
        }
        this._unexportReloadService();
        this._teardownImpl();
        this._removeEmptySnapshotBase();
    }

    // --- D-Bus reload service --------------------------------------------

    _exportReloadService() {
        try {
            const exported = Gio.DBusExportedObject.wrapJSObject(RELOAD_INTERFACE, this);
            exported.export(Gio.DBus.session, RELOAD_OBJECT_PATH);
            this._dbusExport = exported;
            this._busNameId = Gio.bus_own_name(Gio.BusType.SESSION,
                RELOAD_BUS_NAME, Gio.BusNameOwnerFlags.NONE, null, null, null);
        } catch (e) {
            console.warn(`[desktop-widgets] cannot export reload service: ${e.message}`);
            this._unexportReloadService();
        }
    }

    _unexportReloadService() {
        if (this._dbusExport) {
            try {
                this._dbusExport.unexport();
            } catch (e) {
                // already unexported
            }
            this._dbusExport = null;
        }
        if (this._busNameId) {
            Gio.bus_unown_name(this._busNameId);
            this._busNameId = 0;
        }
    }

    async ReloadAsync(_params, invocation) {
        try {
            await this._load();
            invocation.return_value(GLib.Variant.new('(bs)', [true, 'reloaded']));
        } catch (e) {
            console.error(`[desktop-widgets] reload failed: ${e.message}`);
            invocation.return_value(GLib.Variant.new('(bs)', [false, e.message]));
        }
    }

    // --- source watching -------------------------------------------------

    _watchSources() {
        try {
            const monitor = Gio.File.new_for_path(this.path)
                .monitor_directory(Gio.FileMonitorFlags.WATCH_MOVES, null);
            this._sourceMonitor = monitor;
            this._sourceMonitorId = monitor.connect('changed',
                (_monitor, file, otherFile) => {
                    if (this._isSourceFile(file) || this._isSourceFile(otherFile))
                        this._queueReload();
                });
        } catch (e) {
            console.warn(`[desktop-widgets] cannot watch sources for live reload: ${e.message}`);
        }
    }

    _isSourceFile(file) {
        const name = file?.get_basename?.();
        if (!name || name.startsWith('.') || name === LOADER_FILENAME)
            return false;
        return name.endsWith('.js') || name.endsWith('.css');
    }

    _queueReload() {
        if (this._disabled)
            return;
        if (this._reloadId)
            GLib.source_remove(this._reloadId);
        this._reloadId = GLib.timeout_add(GLib.PRIORITY_DEFAULT,
            RELOAD_DELAY_MS, () => {
                this._reloadId = 0;
                this._load().catch(
                    e => console.error(`[desktop-widgets] reload failed: ${e.message}`));
                return GLib.SOURCE_REMOVE;
            });
    }

    // --- loading ---------------------------------------------------------

    async _load() {
        if (this._disabled)
            return;
        const seq = ++this._loadSeq;
        this._teardownImpl();

        let snapshotDir = null;
        let impl = null;
        try {
            snapshotDir = this._makeSnapshot(seq);
            const entry = Gio.File.new_for_path(
                GLib.build_filenamev([snapshotDir, ENTRY_FILENAME]));
            const url = `${entry.get_uri()}?rev=${seq}-${GLib.get_monotonic_time()}`;
            const module = await import(url);
            if (typeof module.default !== 'function')
                throw new Error(`${ENTRY_FILENAME} has no default export`);
            impl = new module.default(snapshotDir);
            await impl.enable();
        } catch (e) {
            if (impl) {
                try {
                    impl.disable();
                } catch (_e) {
                    // best effort
                }
            }
            if (snapshotDir)
                this._removeDir(snapshotDir);
            throw e;
        }

        if (this._disabled || seq !== this._loadSeq) {
            // Superseded by a newer reload or by disable() while loading.
            try {
                impl.disable();
            } catch (e) {
                // best effort
            }
            this._removeDir(snapshotDir);
            throw new Error('reload superseded by a newer reload or by disable');
        }
        this._impl = impl;
        this._snapshotDir = snapshotDir;
    }

    _teardownImpl() {
        if (this._impl) {
            try {
                this._impl.disable();
            } catch (e) {
                console.warn(`[desktop-widgets] error during teardown: ${e.message}`);
            }
            this._impl = null;
        }
        if (this._snapshotDir) {
            this._removeDir(this._snapshotDir);
            this._snapshotDir = null;
        }
    }

    // --- revision snapshots ----------------------------------------------

    _snapshotBase() {
        const runtime = GLib.get_user_runtime_dir?.() || GLib.get_tmp_dir();
        return GLib.build_filenamev([runtime, SNAPSHOT_DIRNAME]);
    }

    _makeSnapshot(seq) {
        const base = this._snapshotBase();
        GLib.mkdir_with_parents(base, 0o700);
        const dir = GLib.build_filenamev([
            base, `rev-${GLib.get_monotonic_time()}-${seq}`,
        ]);
        GLib.mkdir_with_parents(dir, 0o700);

        const sourceDir = Gio.File.new_for_path(this.path);
        const enumerator = sourceDir.enumerate_children(
            'standard::name,standard::type', Gio.FileQueryInfoFlags.NONE, null);
        let info;
        while ((info = enumerator.next_file(null)) !== null) {
            if (info.get_file_type() !== Gio.FileType.REGULAR)
                continue;
            const name = info.get_name();
            if (name === LOADER_FILENAME || name.startsWith('.'))
                continue;
            if (!name.endsWith('.js') && !name.endsWith('.css'))
                continue;
            sourceDir.get_child(name).copy(
                Gio.File.new_for_path(GLib.build_filenamev([dir, name])),
                Gio.FileCopyFlags.OVERWRITE, null, null);
        }
        enumerator.close(null);
        return dir;
    }

    _removeDir(path) {
        try {
            const dir = Gio.File.new_for_path(path);
            const enumerator = dir.enumerate_children(
                'standard::name', Gio.FileQueryInfoFlags.NONE, null);
            let info;
            while ((info = enumerator.next_file(null)) !== null)
                dir.get_child(info.get_name()).delete(null);
            enumerator.close(null);
            dir.delete(null);
        } catch (e) {
            // best effort cleanup
        }
    }

    _removeEmptySnapshotBase() {
        try {
            Gio.File.new_for_path(this._snapshotBase()).delete(null);
        } catch (e) {
            // not empty or already gone
        }
    }
}
```
`~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID>/impl.js`:

```js
// Desktop Widgets implementation: right-edge widget column placed in GNOME
// Shell's background group, so it paints above the wallpaper and below all
// windows, menus, the taskbar and notifications. Contents:
//   - Weather card: current conditions + 5-day forecast (Open-Meteo, 30 min).
//   - System card:  static specifications, re-read whenever the widget loads.
//   - Network card: interface IPv4/IPv6 + public IP, refreshed every minute.
// Appearance (font family, text size, text color) and refresh settings live in
// ~/.config/desktop-widgets/config.json and reload live via Gio.FileMonitor.
//
// This file is loaded by the extension.js loader from a fresh revision
// snapshot on every enable and on every source edit (live reload), so
// changes here and in the helper modules / widgets.css apply on save.

import Gio from 'gi://Gio';
import GLib from 'gi://GLib';
import Soup from 'gi://Soup?version=3.0';
import St from 'gi://St';

import * as Main from 'resource:///org/gnome/shell/ui/main.js';

import {
    CONFIG_FILENAME, CONFIG_PATH, loadConfig, parseHexColor,
} from './config.js';
import {isCancelled} from './http.js';
import {
    cacheMatches, fetchWeather, loadWeatherCache, saveWeatherCache,
} from './weather.js';
import {
    geocodeCity, geocodeKey, loadGeocodeCache, saveGeocodeCache,
} from './geocode.js';
import {collectSystemSpecs} from './system.js';
import {fetchPublicIp, readLocalAddresses} from './network.js';
import {COLUMN_WIDTH, WidgetView} from './widget.js';

const RIGHT_MARGIN = 44;
const TOP_MARGIN = 24;
const WEATHER_RETRY_SECONDS = 60;
const CONFIG_RELOAD_DELAY_MS = 250;
const STYLESHEET_FILENAME = 'widgets.css';

export default class DesktopWidgetsImpl {
    constructor(snapshotDir) {
        this._snapshotDir = snapshotDir;
        this._theme = null;
        this._stylesheet = null;
    }

    // The stylesheet is loaded here rather than by the Shell's extension
    // manager (it is named widgets.css, not stylesheet.css) so that a live
    // reload swaps the CSS along with the JS.
    //
    // Main.loadTheme() (user-theme reloads, color-scheme changes, session
    // lock/unlock) replaces the stage's St.Theme and copies every custom
    // stylesheet path into the new theme object, so unload must always target
    // the theme that is current at unload time. A lingering custom stylesheet
    // whose snapshot file was deleted makes the next Main.loadTheme() throw
    // before it switches themes, leaving the Shell on the fallback theme and
    // user-theme stuck in the ERROR state.
    _currentTheme() {
        return St.ThemeContext.get_for_stage(global.stage).get_theme();
    }

    _loadStylesheet() {
        try {
            const theme = this._currentTheme();
            this._pruneStaleStylesheets(theme);
            const file = Gio.File.new_for_path(
                GLib.build_filenamev([this._snapshotDir, STYLESHEET_FILENAME]));
            theme.load_stylesheet(file);
            this._theme = theme;
            this._stylesheet = file;
        } catch (e) {
            console.warn(`[desktop-widgets] cannot load ${STYLESHEET_FILENAME}: ${e.message}`);
            this._theme = null;
            this._stylesheet = null;
        }
    }

    // Drop every custom stylesheet that points into our revision snapshot
    // directory. Copies of stale rev-*/widgets.css paths can outlive a theme
    // reload (the old theme object is replaced while extensions still hold a
    // reference to it), and once the snapshot directory is gone they break
    // Main.loadTheme() for every later theme switch.
    _pruneStaleStylesheets(theme) {
        const prefix = `${GLib.path_get_dirname(this._snapshotDir)}/`;
        for (const file of theme.get_custom_stylesheets()) {
            const path = file?.get_path?.() ?? '';
            if (!path.startsWith(prefix))
                continue;
            try {
                theme.unload_stylesheet(file);
            } catch (e) {
                // already unloaded
            }
        }
    }

    _unloadStylesheet() {
        if (this._stylesheet) {
            for (const theme of new Set([this._currentTheme(), this._theme])) {
                if (!theme)
                    continue;
                try {
                    theme.unload_stylesheet(this._stylesheet);
                } catch (e) {
                    // not loaded in this theme / already unloaded
                }
            }
        }
        this._theme = null;
        this._stylesheet = null;
    }

    enable() {
        this._disabled = false;
        this._config = loadConfig();
        this._appearance = this._makeAppearance(this._config);
        this._loadStylesheet();

        this._session = new Soup.Session();
        try {
            this._session.timeout = 15;
            this._session.idle_timeout = 15;
        } catch (e) {
            // keep libsoup defaults
        }

        this._weatherCancellable = null;
        this._netCancellable = null;
        this._weatherTimeoutId = 0;
        this._weatherRetryId = 0;
        this._networkTimeoutId = 0;
        this._relayoutId = 0;
        this._configReloadId = 0;
        this._monitorsId = 0;
        this._workareasId = 0;
        this._configMonitor = null;
        this._configMonitorId = 0;
        this._localIfaces = [];
        this._publicIp = null;
        this._publicIpPending = false;

        this._location = null;
        this._view = new WidgetView(this._appearance, collectSystemSpecs());
        const initialWeather = this._initialWeatherConfig();
        this._view.prepareWeather(initialWeather.config);

        // Private but stable on Shell 51: the Meta.BackgroundGroup created in
        // layout.js, kept as the bottom child of global.window_group with the
        // wallpaper actors. Children added here stay above the wallpaper and
        // below every window (and the focus border), and hide with
        // window_group in the overview.
        const backgroundGroup = Main.layoutManager._backgroundGroup;
        if (!backgroundGroup) {
            console.warn('[desktop-widgets] background group unavailable; widget not shown');
            return;
        }
        backgroundGroup.add_child(this._view.actor);

        this._monitorsId = Main.layoutManager.connect('monitors-changed',
            () => this._queueRelayout());
        this._workareasId = global.display.connect('workareas-changed',
            () => this._queueRelayout());

        this._watchConfig();

        const cached = loadWeatherCache();
        if (initialWeather.resolved && cached &&
            cacheMatches(cached, initialWeather.config))
            this._view.renderWeather(cached, initialWeather.config);

        this._armWeatherTimer();
        this._armNetworkTimer();
        this._refreshWeather();
        this._refreshNetwork();
        this._queueRelayout();
    }

    disable() {
        this._disabled = true;
        for (const prop of ['_configReloadId', '_weatherTimeoutId',
            '_weatherRetryId', '_networkTimeoutId', '_relayoutId']) {
            if (this[prop]) {
                GLib.source_remove(this[prop]);
                this[prop] = 0;
            }
        }

        this._weatherCancellable?.cancel();
        this._weatherCancellable = null;
        this._netCancellable?.cancel();
        this._netCancellable = null;
        if (this._session) {
            this._session.abort();
            this._session = null;
        }

        if (this._configMonitor) {
            if (this._configMonitorId)
                this._configMonitor.disconnect(this._configMonitorId);
            this._configMonitorId = 0;
            this._configMonitor.cancel();
            this._configMonitor = null;
        }
        if (this._monitorsId) {
            Main.layoutManager.disconnect(this._monitorsId);
            this._monitorsId = 0;
        }
        if (this._workareasId) {
            global.display.disconnect(this._workareasId);
            this._workareasId = 0;
        }

        this._view?.destroy();
        this._view = null;
        this._unloadStylesheet();
        this._config = null;
        this._appearance = null;
        this._localIfaces = [];
        this._publicIp = null;
        this._publicIpPending = false;
        this._snapshotDir = null;
        this._location = null;
    }

    // --- placement -------------------------------------------------------

    _queueRelayout() {
        if (this._disabled || this._relayoutId)
            return;
        this._relayoutId = GLib.idle_add(GLib.PRIORITY_DEFAULT_IDLE, () => {
            this._relayoutId = 0;
            this._relayout();
            return GLib.SOURCE_REMOVE;
        });
    }

    _relayout() {
        if (this._disabled || !this._view?.actor)
            return;
        const layoutManager = Main.layoutManager;
        if (!layoutManager.primaryMonitor)
            return;

        const workArea = layoutManager.getWorkAreaForMonitor(layoutManager.primaryIndex);
        const [, height] = this._view.actor.get_preferred_height(COLUMN_WIDTH);
        this._view.actor.set_size(COLUMN_WIDTH, height);

        const x = workArea.x + workArea.width - COLUMN_WIDTH - RIGHT_MARGIN;
        let y = workArea.y + Math.round((workArea.height - height) / 2);
        y = Math.max(workArea.y + TOP_MARGIN, y);
        this._view.actor.set_position(Math.round(x), y);
    }

    // --- config ----------------------------------------------------------

    _makeAppearance(config) {
        const rgb = parseHexColor(config.appearance.text_color) ??
            {r: 0x1a, g: 0x1a, b: 0x1a};
        return {
            font_family: config.appearance.font_family,
            font_size: config.appearance.font_size,
            rgb,
        };
    }

    _watchConfig() {
        try {
            const dir = Gio.File.new_for_path(GLib.path_get_dirname(CONFIG_PATH));
            this._configMonitor = dir.monitor_directory(
                Gio.FileMonitorFlags.WATCH_MOVES, null);
            this._configMonitorId = this._configMonitor.connect('changed',
                (_monitor, file, otherFile) => {
                    const names = [file?.get_basename?.(), otherFile?.get_basename?.()];
                    if (names.includes(CONFIG_FILENAME))
                        this._queueConfigReload();
                });
        } catch (e) {
            console.warn(`[desktop-widgets] cannot watch config: ${e.message}`);
        }
    }

    _queueConfigReload() {
        if (this._disabled)
            return;
        if (this._configReloadId)
            GLib.source_remove(this._configReloadId);
        this._configReloadId = GLib.timeout_add(GLib.PRIORITY_DEFAULT,
            CONFIG_RELOAD_DELAY_MS, () => {
                this._configReloadId = 0;
                this._applyConfigReload();
                return GLib.SOURCE_REMOVE;
            });
    }

    _applyConfigReload() {
        if (this._disabled || !this._view)
            return;
        const old = this._config;
        const next = loadConfig();
        this._config = next;

        if (JSON.stringify(old.appearance) !== JSON.stringify(next.appearance)) {
            this._appearance = this._makeAppearance(next);
            this._view.setAppearance(this._appearance);
        }

        const oldW = old.weather;
        const newW = next.weather;
        const weatherChanged = oldW.city !== newW.city ||
            oldW.country_code !== newW.country_code ||
            oldW.location !== newW.location ||
            oldW.latitude !== newW.latitude || oldW.longitude !== newW.longitude ||
            oldW.temperature_unit !== newW.temperature_unit ||
            oldW.wind_speed_unit !== newW.wind_speed_unit;
        if (weatherChanged) {
            this._location = null;
            this._view.prepareWeather(this._displayWeatherConfig(newW));
            this._refreshWeather();
        }
        if (oldW.refresh_minutes !== newW.refresh_minutes)
            this._armWeatherTimer();

        if (old.network.refresh_seconds !== next.network.refresh_seconds)
            this._armNetworkTimer();
        if (old.network.show_public_ip !== next.network.show_public_ip) {
            if (next.network.show_public_ip)
                this._refreshNetwork();
            else
                this._renderNetwork();
        }

        this._queueRelayout();
    }

    // --- weather ---------------------------------------------------------

    _armWeatherTimer() {
        if (this._weatherTimeoutId) {
            GLib.source_remove(this._weatherTimeoutId);
            this._weatherTimeoutId = 0;
        }
        if (this._disabled || !this._config)
            return;
        const seconds = this._config.weather.refresh_minutes * 60;
        this._weatherTimeoutId = GLib.timeout_add_seconds(GLib.PRIORITY_DEFAULT,
            seconds, () => {
                this._refreshWeather();
                return GLib.SOURCE_CONTINUE;
            });
    }

    _clearWeatherRetry() {
        if (this._weatherRetryId) {
            GLib.source_remove(this._weatherRetryId);
            this._weatherRetryId = 0;
        }
    }

    _scheduleWeatherRetry() {
        if (this._disabled || this._weatherRetryId)
            return;
        this._weatherRetryId = GLib.timeout_add_seconds(GLib.PRIORITY_DEFAULT,
            WEATHER_RETRY_SECONDS, () => {
                this._weatherRetryId = 0;
                this._refreshWeather();
                return GLib.SOURCE_REMOVE;
            });
    }

    // Card title / display label for a weather config: the configured city
    // name, or the legacy "location" label / coordinates in coordinate mode.
    _displayWeatherConfig(weatherConfig) {
        const w = weatherConfig;
        return {
            ...w,
            location: w.city || w.location || `${w.latitude}, ${w.longitude}`,
        };
    }

    // Synchronous view of the location at enable(), so cached weather can be
    // shown immediately before the async geocoding lookup completes.
    _initialWeatherConfig() {
        const w = this._config.weather;
        if (!w.city)
            return {config: this._displayWeatherConfig(w), resolved: true};
        const cached = loadGeocodeCache(w.city, w.country_code);
        if (cached) {
            this._location = {
                key: geocodeKey(w.city, w.country_code),
                name: cached.name,
                latitude: cached.latitude,
                longitude: cached.longitude,
            };
            return {
                config: {
                    ...w,
                    location: cached.name,
                    latitude: cached.latitude,
                    longitude: cached.longitude,
                },
                resolved: true,
            };
        }
        return {config: this._displayWeatherConfig(w), resolved: false};
    }

    // Resolves the configured city name (Open-Meteo geocoding, cached on
    // disk) to coordinates. Empty "city" uses latitude/longitude directly.
    async _resolveLocation(weatherConfig, cancellable) {
        if (!weatherConfig.city) {
            return {
                name: this._displayWeatherConfig(weatherConfig).location,
                latitude: weatherConfig.latitude,
                longitude: weatherConfig.longitude,
            };
        }
        const key = geocodeKey(weatherConfig.city, weatherConfig.country_code);
        if (this._location?.key === key)
            return this._location;
        const cached = loadGeocodeCache(weatherConfig.city, weatherConfig.country_code);
        if (cached) {
            const entry = {
                key,
                name: cached.name,
                latitude: cached.latitude,
                longitude: cached.longitude,
            };
            this._location = entry;
            return entry;
        }
        const result = await geocodeCity(this._session, weatherConfig.city,
            weatherConfig.country_code, cancellable);
        const entry = {
            key,
            name: result.name,
            latitude: result.latitude,
            longitude: result.longitude,
        };
        saveGeocodeCache(weatherConfig.city, weatherConfig.country_code, {
            name: result.name,
            admin1: result.admin1,
            country: result.country,
            country_code: result.country_code,
            latitude: result.latitude,
            longitude: result.longitude,
        });
        this._location = entry;
        return entry;
    }

    async _refreshWeather() {
        if (this._disabled || !this._view)
            return;
        // A newer request (timer tick or config change) supersedes this one.
        this._weatherCancellable?.cancel();
        const cancellable = new Gio.Cancellable();
        this._weatherCancellable = cancellable;
        const baseConfig = this._config.weather;

        let location;
        try {
            location = await this._resolveLocation(baseConfig, cancellable);
        } catch (e) {
            if (this._disabled || this._weatherCancellable !== cancellable)
                return;
            this._weatherCancellable = null;
            if (isCancelled(e))
                return;
            if (e.notFound) {
                console.warn(`[desktop-widgets] ${e.message}`);
                this._view?.showWeatherError(
                    this._displayWeatherConfig(baseConfig).location, e.message);
                this._queueRelayout();
                return;
            }
            console.debug(`[desktop-widgets] location lookup failed: ${e.message}`);
            this._scheduleWeatherRetry();
            return;
        }
        if (this._disabled || this._weatherCancellable !== cancellable)
            return;

        const weatherConfig = {
            ...baseConfig,
            location: location.name,
            latitude: location.latitude,
            longitude: location.longitude,
        };

        const cached = loadWeatherCache();
        if (cached && cacheMatches(cached, weatherConfig))
            this._view?.renderWeather(cached, weatherConfig);

        try {
            const payload = await fetchWeather(this._session, weatherConfig, cancellable);
            if (this._disabled || this._weatherCancellable !== cancellable)
                return;
            this._weatherCancellable = null;
            this._clearWeatherRetry();
            saveWeatherCache(payload);
            this._view?.renderWeather(payload, weatherConfig);
            this._queueRelayout();
        } catch (e) {
            if (this._disabled || this._weatherCancellable !== cancellable)
                return;
            this._weatherCancellable = null;
            if (isCancelled(e))
                return;
            console.debug(`[desktop-widgets] weather refresh failed: ${e.message}`);
            this._scheduleWeatherRetry();
        }
    }

    // --- network ---------------------------------------------------------

    _armNetworkTimer() {
        if (this._networkTimeoutId) {
            GLib.source_remove(this._networkTimeoutId);
            this._networkTimeoutId = 0;
        }
        if (this._disabled || !this._config)
            return;
        const seconds = this._config.network.refresh_seconds;
        this._networkTimeoutId = GLib.timeout_add_seconds(GLib.PRIORITY_DEFAULT,
            seconds, () => {
                this._refreshNetwork();
                return GLib.SOURCE_CONTINUE;
            });
    }

    _refreshNetwork() {
        if (this._disabled || !this._view)
            return;
        this._localIfaces = readLocalAddresses();

        this._netCancellable?.cancel();
        this._netCancellable = null;
        this._publicIpPending = false;

        if (!this._config.network.show_public_ip) {
            this._renderNetwork();
            return;
        }

        const cancellable = new Gio.Cancellable();
        this._netCancellable = cancellable;
        this._publicIpPending = true;
        this._renderNetwork();

        fetchPublicIp(this._session, cancellable).then(ip => {
            if (this._disabled || this._netCancellable !== cancellable)
                return;
            this._netCancellable = null;
            this._publicIpPending = false;
            this._publicIp = ip;
            this._renderNetwork();
        }).catch(e => {
            if (this._disabled || this._netCancellable !== cancellable)
                return;
            this._netCancellable = null;
            this._publicIpPending = false;
            if (!isCancelled(e))
                console.debug(`[desktop-widgets] public IP lookup failed: ${e.message}`);
            this._renderNetwork();
        });
    }

    _renderNetwork() {
        if (!this._view || !this._config)
            return;
        this._view.renderNetwork({
            local: this._localIfaces,
            publicIp: this._publicIp,
            publicIpPending: this._publicIpPending,
            showPublicIp: this._config.network.show_public_ip,
        });
        this._queueRelayout();
    }
}
```
`~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID>/widget.js`:

```js
// St widget tree for the desktop column: weather card, system card, network
// card. Card surfaces come from widgets.css; every text/icon color, font
// family and font size is applied inline from config.json so changes take
// effect without re-enabling the extension.

import Clutter from 'gi://Clutter';
import GLib from 'gi://GLib';
import Pango from 'gi://Pango';
import St from 'gi://St';

import {unitSymbols} from './config.js';
import {describeWeather} from './weather.js';

const VBOX = Clutter.Orientation.VERTICAL;
const HBOX = Clutter.Orientation.HORIZONTAL;

function vbox(props) {
    return new St.BoxLayout({orientation: VBOX, ...props});
}

function hbox(props) {
    return new St.BoxLayout({orientation: HBOX, ...props});
}

export const COLUMN_WIDTH = 340;
const FORECAST_DAYS = 5;
const LABEL_COLUMN_EM = 5.6;
const FORECAST_DAY_EM = 4.4;

function dayName(isoDate) {
    const match = /^(\d{4})-(\d{2})-(\d{2})$/.exec(isoDate ?? '');
    if (!match)
        return '';
    const date = GLib.DateTime.new_local(
        Number(match[1]), Number(match[2]), Number(match[3]), 0, 0, 0);
    return date ? date.format('%a') : '';
}

function formatWind(speed) {
    if (!Number.isFinite(speed))
        return '—';
    return Math.round(speed * 10) / 10;
}

export class WidgetView {
    constructor(appearance, systemRows) {
        this._appearance = appearance;
        this._styled = [];
        this._forecastRows = [];
        this._netState = null;

        this._root = vbox({
            style_class: 'dw-column',
            reactive: false,
            can_focus: false,
        });
        this._root.set_width(COLUMN_WIDTH);

        this._buildWeatherCard();
        this._buildSystemCard(systemRows);
        this._buildNetworkCard();
    }

    get actor() {
        return this._root;
    }

    // --- styling ---------------------------------------------------------

    _styleString(entry) {
        const {rgb, font_family: family, font_size: size} = this._appearance;
        const alpha = Math.max(0, Math.min(1, entry.alpha ?? 1));
        const color = `rgba(${rgb.r},${rgb.g},${rgb.b},${alpha})`;
        if (entry.kind === 'icon')
            return `color: ${color};`;
        const px = Math.max(6, Math.round(size * (entry.scale ?? 1)));
        const safeFamily = family.replace(/\\/g, '\\\\').replace(/"/g, '\\"');
        let style = `font-family: "${safeFamily}"; font-size: ${px}px; color: ${color};`;
        if (entry.bold)
            style += ' font-weight: bold;';
        return style;
    }

    _applyEntry(entry) {
        entry.actor.set_style(this._styleString(entry));
        if (entry.widthEm)
            entry.actor.set_width(Math.round(this._appearance.font_size * entry.widthEm));
    }

    _register(actor, opts = {}) {
        const entry = {
            actor,
            kind: opts.kind ?? 'text',
            scale: opts.scale ?? 1,
            alpha: opts.alpha ?? 1,
            bold: opts.bold ?? false,
            widthEm: opts.widthEm ?? 0,
        };
        this._styled.push(entry);
        this._applyEntry(entry);
        return actor;
    }

    _makeLabel(text, opts = {}, persistent = true) {
        const label = new St.Label({
            text: text ?? '',
            style_class: ['dw-text', opts.styleClass].filter(Boolean).join(' '),
            reactive: false,
        });
        if (opts.wrap) {
            label.clutter_text.line_wrap = true;
            label.clutter_text.line_wrap_mode = Pango.WrapMode.WORD_CHAR;
            label.clutter_text.ellipsize = Pango.EllipsizeMode.NONE;
        }
        if (opts.expand)
            label.x_expand = true;
        if (persistent) {
            this._register(label, opts);
        } else {
            const entry = {...opts, kind: 'text'};
            label.set_style(this._styleString(entry));
            if (opts.widthEm)
                label.set_width(Math.round(this._appearance.font_size * opts.widthEm));
        }
        return label;
    }

    _makeCard(titleText) {
        const card = vbox({
            style_class: 'dw-card',
            reactive: false,
            x_expand: true,
        });
        if (titleText) {
            card.add_child(this._makeLabel(titleText, {
                scale: 1.05, bold: true, styleClass: 'dw-card-title',
            }));
        }
        return card;
    }

    setAppearance(appearance) {
        this._appearance = appearance;
        for (const entry of this._styled)
            this._applyEntry(entry);
        if (this._netState)
            this.renderNetwork(this._netState);
    }

    // --- weather ---------------------------------------------------------

    _buildWeatherCard() {
        const card = vbox({
            style_class: 'dw-card',
            reactive: false,
            x_expand: true,
        });

        const header = hbox({
            style_class: 'dw-header', reactive: false,
        });
        this._weatherTitle = this._makeLabel('Weather', {
            scale: 1.05, bold: true, expand: true, styleClass: 'dw-card-title',
        });
        this._weatherUpdated = this._makeLabel('', {scale: 0.8, alpha: 0.6});
        header.add_child(this._weatherTitle);
        header.add_child(this._weatherUpdated);
        card.add_child(header);

        const current = hbox({
            style_class: 'dw-current', reactive: false,
        });
        this._weatherIcon = new St.Icon({
            icon_name: 'weather-few-clouds-symbolic',
            icon_size: 46,
            reactive: false,
        });
        this._weatherIcon.y_align = Clutter.ActorAlign.CENTER;
        this._register(this._weatherIcon, {kind: 'icon', alpha: 0.95});

        const currentBox = vbox({ reactive: false, x_expand: true,
            style_class: 'dw-current-box',
        });
        this._weatherTemp = this._makeLabel('—', {scale: 2.1, bold: true});
        this._weatherCond = this._makeLabel('Loading…', {
            scale: 0.95, alpha: 0.8, wrap: true, expand: true,
        });
        currentBox.add_child(this._weatherTemp);
        currentBox.add_child(this._weatherCond);

        current.add_child(this._weatherIcon);
        current.add_child(currentBox);
        card.add_child(current);

        this._weatherDetails = this._makeLabel('', {
            scale: 0.85, alpha: 0.7, wrap: true, expand: true,
        });
        card.add_child(this._weatherDetails);

        this._divider = new St.Widget({
            style_class: 'dw-divider', reactive: false, x_expand: true,
        });
        card.add_child(this._divider);

        const forecast = vbox({ reactive: false, x_expand: true,
            style_class: 'dw-forecast',
        });
        for (let i = 0; i < FORECAST_DAYS; i++) {
            const row = hbox({ reactive: false, style_class: 'dw-forecast-row',
            });
            const day = this._makeLabel('', {scale: 0.95, widthEm: FORECAST_DAY_EM});
            const icon = new St.Icon({
                icon_name: 'weather-few-clouds-symbolic',
                icon_size: 20,
                reactive: false,
            });
            icon.y_align = Clutter.ActorAlign.CENTER;
            this._register(icon, {kind: 'icon', alpha: 0.85});
            const spacer = new St.Widget({reactive: false, x_expand: true});
            const temps = this._makeLabel('', {scale: 0.95, alpha: 0.9});

            row.add_child(day);
            row.add_child(icon);
            row.add_child(spacer);
            row.add_child(temps);
            forecast.add_child(row);
            this._forecastRows.push({row, day, icon, temps});
        }
        card.add_child(forecast);
        this._root.add_child(card);
    }

    _clearForecast() {
        this._divider.visible = false;
        for (const entry of this._forecastRows) {
            entry.row.visible = false;
            entry.day.text = '';
            entry.temps.text = '';
        }
    }

    prepareWeather(weatherConfig) {
        this._weatherTitle.text = weatherConfig.location;
        this._weatherUpdated.text = '';
        this._weatherTemp.text = '—';
        this._weatherCond.text = 'Loading…';
        this._weatherDetails.text = '';
        this._clearForecast();
    }

    showWeatherError(locationName, message) {
        this._weatherTitle.text = locationName;
        this._weatherUpdated.text = '';
        this._weatherTemp.text = '—';
        this._weatherCond.text = message;
        this._weatherDetails.text = '';
        this._clearForecast();
    }

    renderWeather(payload, weatherConfig) {
        const {data} = payload;
        const cur = data.current;
        const daily = data.daily;

        this._weatherTitle.text = weatherConfig.location;
        const updated = GLib.DateTime.new_from_unix_local(payload.fetchedAt);
        this._weatherUpdated.text = updated ? `Updated ${updated.format('%H:%M')}` : '';

        const desc = describeWeather(cur.weather_code, cur.is_day);
        this._weatherIcon.icon_name = desc.icon;
        const {temp, wind} = unitSymbols(weatherConfig);
        this._weatherTemp.text = `${Math.round(cur.temperature_2m)}${temp}`;
        this._weatherCond.text = desc.label;
        this._weatherDetails.text = [
            `Feels like ${Math.round(cur.apparent_temperature)}°`,
            `Humidity ${Math.round(cur.relative_humidity_2m)}%`,
            `Wind ${formatWind(cur.wind_speed_10m)} ${wind}`,
        ].join(' · ');

        this._divider.visible = true;
        for (let i = 0; i < this._forecastRows.length; i++) {
            const row = this._forecastRows[i];
            if (i >= daily.time.length) {
                row.row.visible = false;
                row.day.text = '';
                row.temps.text = '';
                continue;
            }
            row.row.visible = true;
            row.day.text = i === 0 ? 'Today' : dayName(daily.time[i]);
            row.icon.icon_name = describeWeather(daily.weather_code[i], 1).icon;
            row.temps.text =
                `${Math.round(daily.temperature_2m_max[i])}° / ${Math.round(daily.temperature_2m_min[i])}°`;
        }
    }

    // --- system ----------------------------------------------------------

    _buildSystemCard(systemRows) {
        const card = this._makeCard('System');
        const body = vbox({ reactive: false, x_expand: true,
            style_class: 'dw-rows',
        });
        for (const row of systemRows) {
            const line = hbox({ reactive: false, style_class: 'dw-spec-row',
            });
            const name = this._makeLabel(row.label, {
                scale: 0.9, alpha: 0.65, widthEm: LABEL_COLUMN_EM,
            });
            const valueBox = vbox({ reactive: false, x_expand: true,
                style_class: 'dw-value-box',
            });
            valueBox.add_child(this._makeLabel(row.value, {
                scale: 0.95, wrap: true, expand: true,
            }));
            if (row.detail) {
                valueBox.add_child(this._makeLabel(row.detail, {
                    scale: 0.85, alpha: 0.65, wrap: true, expand: true,
                }));
            }
            line.add_child(name);
            line.add_child(valueBox);
            body.add_child(line);
        }
        card.add_child(body);
        this._root.add_child(card);
    }

    // --- network ---------------------------------------------------------

    _buildNetworkCard() {
        const card = this._makeCard('Network');
        this._netBody = vbox({ reactive: false, x_expand: true,
            style_class: 'dw-rows',
        });
        card.add_child(this._netBody);
        this._root.add_child(card);
    }

    renderNetwork(state) {
        this._netState = state;
        this._netBody.destroy_all_children();

        const addRow = (labelText, valueText, muted = false) => {
            const row = hbox({ reactive: false, style_class: 'dw-net-row',
            });
            const name = this._makeLabel(labelText, {
                scale: 0.9, alpha: 0.65, widthEm: LABEL_COLUMN_EM,
            }, false);
            const value = this._makeLabel(valueText, {
                scale: 0.95, alpha: muted ? 0.55 : 0.95, wrap: true, expand: true,
            }, false);
            row.add_child(name);
            row.add_child(value);
            return row;
        };

        if (!state.local.length) {
            this._netBody.add_child(this._makeLabel('No active connection', {
                scale: 0.95, alpha: 0.65, wrap: true, expand: true,
            }, false));
        }

        for (const iface of state.local) {
            const group = vbox({ reactive: false, style_class: 'dw-net-group',
            });
            group.add_child(this._makeLabel(iface.ifname, {
                scale: 0.95, bold: true, alpha: 0.9,
            }, false));
            for (const ip of iface.ipv4)
                group.add_child(addRow('IPv4', ip));
            for (const ip of iface.ipv6)
                group.add_child(addRow('IPv6', ip));
            this._netBody.add_child(group);
        }

        if (state.showPublicIp) {
            if (state.publicIp) {
                this._netBody.add_child(addRow('Public IP', state.publicIp));
            } else if (state.publicIpPending) {
                this._netBody.add_child(addRow('Public IP', 'Checking…', true));
            } else {
                this._netBody.add_child(addRow('Public IP', 'Unavailable', true));
            }
        }
    }

    destroy() {
        this._styled = [];
        this._forecastRows = [];
        this._netState = null;
        this._root?.destroy();
        this._root = null;
    }
}
```
`~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID>/config.js`:

```js
// User configuration for the Desktop Widgets extension.
//
// Stored as plain JSON at ~/.config/desktop-widgets/config.json (created with
// defaults on first enable). Invalid values fall back to defaults and numeric
// values are clamped to sane ranges, so a partially edited file never breaks
// the widget. Ranges: font_size 8-28, refresh_minutes 5-360, refresh_seconds
// 10-3600.
//
// Weather location: set "city" (e.g. "Tokyo"); it is resolved to coordinates
// through Open-Meteo's geocoding API and shown as the card title. Set
// "country_code" (ISO 3166-1 alpha-2, e.g. "JP") only to disambiguate cities
// with the same name. Leaving "city" empty falls back to the configured
// "latitude"/"longitude" pair.

import Gio from 'gi://Gio';
import GLib from 'gi://GLib';

export const CONFIG_FILENAME = 'config.json';
export const CONFIG_PATH = GLib.build_filenamev([
    GLib.get_user_config_dir(), 'desktop-widgets', CONFIG_FILENAME,
]);

export const DEFAULT_CONFIG = {
    weather: {
        city: 'Kuala Lumpur',
        country_code: '',
        latitude: 3.139,
        longitude: 101.6869,
        refresh_minutes: 30,
        temperature_unit: 'celsius',
        wind_speed_unit: 'kmh',
    },
    network: {
        refresh_seconds: 60,
        show_public_ip: true,
    },
    appearance: {
        font_family: 'SF Pro Text',
        font_size: 14,
        text_color: '#1a1a1a',
    },
};

const TEMPERATURE_UNITS = new Set(['celsius', 'fahrenheit']);
const WIND_UNITS = new Set(['kmh', 'ms', 'mph', 'kn']);
const SAFE_FONT_FAMILY = /^[A-Za-z0-9 .\-]+$/;

// '#RGB' or '#RRGGBB' (leading '#' optional) -> {r, g, b, hex}, or null.
export function parseHexColor(text) {
    if (typeof text !== 'string')
        return null;
    const match = /^#?([0-9a-f]{3}|[0-9a-f]{6})$/i.exec(text.trim());
    if (!match)
        return null;
    let hex = match[1].toLowerCase();
    if (hex.length === 3)
        hex = hex.split('').map(ch => ch + ch).join('');
    const n = parseInt(hex, 16);
    return {r: (n >> 16) & 0xff, g: (n >> 8) & 0xff, b: n & 0xff, hex: `#${hex}`};
}

function clampInt(value, min, max, fallback) {
    const n = Number(value);
    if (!Number.isFinite(n))
        return fallback;
    return Math.min(max, Math.max(min, Math.round(n)));
}

function sanitizeFontFamily(value, fallback) {
    if (typeof value !== 'string')
        return fallback;
    const trimmed = value.trim();
    if (!trimmed || trimmed.length > 64 || !SAFE_FONT_FAMILY.test(trimmed))
        return fallback;
    return trimmed;
}

export function normalizeConfig(raw) {
    const w = raw?.weather ?? {};
    const n = raw?.network ?? {};
    const a = raw?.appearance ?? {};

    const lat = Number(w.latitude);
    const lon = Number(w.longitude);
    const color = parseHexColor(a.text_color);

    // Configs written before "city" existed stored the place name in
    // "location"; keep using it as the city name. "location" stays accepted
    // as the display label for coordinate-only mode (empty "city").
    const legacyLocation = typeof w.location === 'string' ? w.location.trim() : '';
    let city;
    if (typeof w.city === 'string')
        city = w.city.trim().slice(0, 60);
    else if (legacyLocation)
        city = legacyLocation.slice(0, 60);
    else
        city = DEFAULT_CONFIG.weather.city;

    const countryCode = typeof w.country_code === 'string' &&
        /^[A-Za-z]{2}$/.test(w.country_code.trim())
        ? w.country_code.trim().toUpperCase() : '';

    return {
        weather: {
            city,
            country_code: countryCode,
            location: legacyLocation.slice(0, 60),
            latitude: Number.isFinite(lat) && lat >= -90 && lat <= 90
                ? lat : DEFAULT_CONFIG.weather.latitude,
            longitude: Number.isFinite(lon) && lon >= -180 && lon <= 180
                ? lon : DEFAULT_CONFIG.weather.longitude,
            refresh_minutes: clampInt(w.refresh_minutes, 5, 360,
                DEFAULT_CONFIG.weather.refresh_minutes),
            temperature_unit: TEMPERATURE_UNITS.has(w.temperature_unit)
                ? w.temperature_unit : DEFAULT_CONFIG.weather.temperature_unit,
            wind_speed_unit: WIND_UNITS.has(w.wind_speed_unit)
                ? w.wind_speed_unit : DEFAULT_CONFIG.weather.wind_speed_unit,
        },
        network: {
            refresh_seconds: clampInt(n.refresh_seconds, 10, 3600,
                DEFAULT_CONFIG.network.refresh_seconds),
            show_public_ip: typeof n.show_public_ip === 'boolean'
                ? n.show_public_ip : DEFAULT_CONFIG.network.show_public_ip,
        },
        appearance: {
            font_family: sanitizeFontFamily(a.font_family,
                DEFAULT_CONFIG.appearance.font_family),
            font_size: clampInt(a.font_size, 8, 28,
                DEFAULT_CONFIG.appearance.font_size),
            text_color: color ? color.hex : DEFAULT_CONFIG.appearance.text_color,
        },
    };
}

export function unitSymbols(weatherConfig) {
    const temp = weatherConfig.temperature_unit === 'fahrenheit' ? '°F' : '°C';
    const wind = {
        kmh: 'km/h', ms: 'm/s', mph: 'mph', kn: 'kn',
    }[weatherConfig.wind_speed_unit] ?? 'km/h';
    return {temp, wind};
}

function ensureConfigFile() {
    const file = Gio.File.new_for_path(CONFIG_PATH);
    try {
        if (file.query_exists(null))
            return;
    } catch (e) {
        // fall through to the write attempt below
    }
    try {
        GLib.mkdir_with_parents(GLib.path_get_dirname(CONFIG_PATH), 0o755);
        const contents = new TextEncoder().encode(
            `${JSON.stringify(DEFAULT_CONFIG, null, 2)}\n`);
        file.replace_contents(contents, null, false,
            Gio.FileCreateFlags.REPLACE_DESTINATION, null);
    } catch (e) {
        console.warn(`[desktop-widgets] could not write default config: ${e.message}`);
    }
}

export function loadConfig() {
    ensureConfigFile();
    let raw = null;
    try {
        const [ok, bytes] = Gio.File.new_for_path(CONFIG_PATH).load_contents(null);
        if (ok)
            raw = JSON.parse(new TextDecoder().decode(bytes));
    } catch (e) {
        console.warn(`[desktop-widgets] ignoring invalid config: ${e.message}`);
    }
    return normalizeConfig(raw);
}
```
`~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID>/weather.js`:

```js
// Weather data from Open-Meteo (https://open-meteo.com, free, no API key):
// current conditions plus a 5-day daily forecast. The last successful response
// is cached under ~/.cache/desktop-widgets/weather.json so the card can show
// data immediately after login and while offline.

import Gio from 'gi://Gio';
import GLib from 'gi://GLib';

import {fetchJson} from './http.js';

const API_URL = 'https://api.open-meteo.com/v1/forecast';
const CACHE_PATH = GLib.build_filenamev([
    GLib.get_user_cache_dir(), 'desktop-widgets', 'weather.json',
]);

// WMO weather interpretation codes -> [label, day icon, night icon?].
// Icon names are the symbolic Adwaita weather icons shipped with GNOME.
const WMO_CODES = {
    0: ['Clear sky', 'weather-clear-symbolic', 'weather-clear-night-symbolic'],
    1: ['Mainly clear', 'weather-few-clouds-symbolic', 'weather-few-clouds-night-symbolic'],
    2: ['Partly cloudy', 'weather-few-clouds-symbolic', 'weather-few-clouds-night-symbolic'],
    3: ['Overcast', 'weather-overcast-symbolic'],
    45: ['Fog', 'weather-fog-symbolic'],
    48: ['Rime fog', 'weather-fog-symbolic'],
    51: ['Light drizzle', 'weather-showers-scattered-symbolic'],
    53: ['Drizzle', 'weather-showers-scattered-symbolic'],
    55: ['Dense drizzle', 'weather-showers-scattered-symbolic'],
    56: ['Freezing drizzle', 'weather-showers-symbolic'],
    57: ['Dense freezing drizzle', 'weather-showers-symbolic'],
    61: ['Light rain', 'weather-showers-symbolic'],
    63: ['Rain', 'weather-showers-symbolic'],
    65: ['Heavy rain', 'weather-showers-symbolic'],
    66: ['Freezing rain', 'weather-showers-symbolic'],
    67: ['Heavy freezing rain', 'weather-showers-symbolic'],
    71: ['Light snow', 'weather-snow-symbolic'],
    73: ['Snow', 'weather-snow-symbolic'],
    75: ['Heavy snow', 'weather-snow-symbolic'],
    77: ['Snow grains', 'weather-snow-symbolic'],
    80: ['Light showers', 'weather-showers-scattered-symbolic'],
    81: ['Showers', 'weather-showers-scattered-symbolic'],
    82: ['Heavy showers', 'weather-showers-symbolic'],
    85: ['Snow showers', 'weather-snow-symbolic'],
    86: ['Heavy snow showers', 'weather-snow-symbolic'],
    95: ['Thunderstorm', 'weather-storm-symbolic'],
    96: ['Thunderstorm, hail', 'weather-storm-symbolic'],
    99: ['Heavy thunderstorm, hail', 'weather-storm-symbolic'],
};

export function describeWeather(code, isDay = 1) {
    const entry = WMO_CODES[code];
    if (!entry)
        return {label: 'Unknown', icon: 'weather-few-clouds-symbolic'};
    const [label, dayIcon, nightIcon] = entry;
    return {label, icon: !isDay && nightIcon ? nightIcon : dayIcon};
}

export async function fetchWeather(session, weatherConfig, cancellable) {
    const params = {
        latitude: weatherConfig.latitude,
        longitude: weatherConfig.longitude,
        current: 'temperature_2m,relative_humidity_2m,apparent_temperature,is_day,weather_code,wind_speed_10m',
        daily: 'weather_code,temperature_2m_max,temperature_2m_min',
        timezone: 'auto',
        forecast_days: '5',
        temperature_unit: weatherConfig.temperature_unit,
        wind_speed_unit: weatherConfig.wind_speed_unit,
    };
    const query = Object.entries(params)
        .map(([key, value]) => `${key}=${encodeURIComponent(value)}`)
        .join('&');
    const data = await fetchJson(session, `${API_URL}?${query}`, cancellable);

    const current = data?.current;
    const daily = data?.daily;
    if (!current || !Array.isArray(daily?.time) || daily.time.length === 0)
        throw new Error('Unexpected weather response');

    return {
        fetchedAt: Math.floor(GLib.get_real_time() / 1e6),
        request: {
            latitude: weatherConfig.latitude,
            longitude: weatherConfig.longitude,
            temperature_unit: weatherConfig.temperature_unit,
            wind_speed_unit: weatherConfig.wind_speed_unit,
        },
        data,
    };
}

export function cacheMatches(cached, weatherConfig) {
    const request = cached?.request;
    if (!request)
        return false;
    return request.latitude === weatherConfig.latitude &&
        request.longitude === weatherConfig.longitude &&
        request.temperature_unit === weatherConfig.temperature_unit &&
        request.wind_speed_unit === weatherConfig.wind_speed_unit;
}

export function loadWeatherCache() {
    try {
        const [ok, bytes] = Gio.File.new_for_path(CACHE_PATH).load_contents(null);
        if (!ok)
            return null;
        const cached = JSON.parse(new TextDecoder().decode(bytes));
        return cached?.data?.current && cached?.request ? cached : null;
    } catch (e) {
        return null;
    }
}

export function saveWeatherCache(payload) {
    try {
        GLib.mkdir_with_parents(GLib.path_get_dirname(CACHE_PATH), 0o755);
        const contents = new TextEncoder().encode(JSON.stringify(payload));
        Gio.File.new_for_path(CACHE_PATH).replace_contents(contents, null, false,
            Gio.FileCreateFlags.REPLACE_DESTINATION, null);
    } catch (e) {
        console.warn(`[desktop-widgets] could not write weather cache: ${e.message}`);
    }
}
```
`~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID>/geocode.js`:

```js
// Open-Meteo geocoding (https://geocoding-api.open-meteo.com, free, no API
// key): resolves the configured city name to coordinates. Results are cached
// under ~/.cache/desktop-widgets/geocode.json so each city is looked up once.

import Gio from 'gi://Gio';
import GLib from 'gi://GLib';

import {fetchJson} from './http.js';

const GEOCODE_URL = 'https://geocoding-api.open-meteo.com/v1/search';
const CACHE_PATH = GLib.build_filenamev([
    GLib.get_user_cache_dir(), 'desktop-widgets', 'geocode.json',
]);

export function geocodeKey(city, countryCode = '') {
    return `${city.trim().toLowerCase()}|${(countryCode ?? '').toUpperCase()}`;
}

function readCache() {
    try {
        const [ok, bytes] = Gio.File.new_for_path(CACHE_PATH).load_contents(null);
        if (!ok)
            return {};
        const parsed = JSON.parse(new TextDecoder().decode(bytes));
        return parsed?.entries && typeof parsed.entries === 'object'
            ? parsed.entries : {};
    } catch (e) {
        return {};
    }
}

function writeCache(entries) {
    try {
        GLib.mkdir_with_parents(GLib.path_get_dirname(CACHE_PATH), 0o755);
        const contents = new TextEncoder().encode(JSON.stringify({entries}));
        Gio.File.new_for_path(CACHE_PATH).replace_contents(contents, null, false,
            Gio.FileCreateFlags.REPLACE_DESTINATION, null);
    } catch (e) {
        console.warn(`[desktop-widgets] could not write geocode cache: ${e.message}`);
    }
}

function isValidEntry(entry) {
    return !!entry && typeof entry.name === 'string' &&
        Number.isFinite(entry.latitude) && Number.isFinite(entry.longitude);
}

export function loadGeocodeCache(city, countryCode = '') {
    const entry = readCache()[geocodeKey(city, countryCode)];
    return isValidEntry(entry) ? entry : null;
}

export function saveGeocodeCache(city, countryCode, entry) {
    const entries = readCache();
    entries[geocodeKey(city, countryCode)] = entry;
    writeCache(entries);
}

export async function geocodeCity(session, city, countryCode, cancellable) {
    const params = {name: city, count: '1', language: 'en', format: 'json'};
    if (countryCode)
        params.countryCode = countryCode;
    const query = Object.entries(params)
        .map(([key, value]) => `${key}=${encodeURIComponent(value)}`)
        .join('&');
    const data = await fetchJson(session, `${GEOCODE_URL}?${query}`, cancellable);
    const result = data?.results?.[0];
    if (!result || !Number.isFinite(result.latitude) || !Number.isFinite(result.longitude)) {
        const error = new Error(`Location not found: ${city}`);
        error.notFound = true;
        throw error;
    }
    return {
        name: result.name,
        admin1: result.admin1 ?? '',
        country: result.country ?? '',
        country_code: result.country_code ?? '',
        latitude: result.latitude,
        longitude: result.longitude,
    };
}
```
`~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID>/system.js`:

```js
// Static machine specifications, read once when the extension enables (i.e.
// on every login). No timers and no usage sampling.

import Gio from 'gi://Gio';
import GLib from 'gi://GLib';

function readText(path) {
    try {
        const [ok, bytes] = Gio.File.new_for_path(path).load_contents(null);
        return ok ? new TextDecoder().decode(bytes) : null;
    } catch (e) {
        return null;
    }
}

// Synchronous helper for the quick local queries below. Returns stdout or null.
function run(argv) {
    try {
        const launcher = new Gio.SubprocessLauncher({
            flags: Gio.SubprocessFlags.STDOUT_PIPE | Gio.SubprocessFlags.STDERR_SILENCE,
        });
        launcher.setenv('LC_ALL', 'C', true);
        const proc = launcher.spawnv(argv);
        const [, stdout] = proc.communicate_utf8(null, null);
        if (!proc.get_if_exited() || proc.get_exit_status() !== 0)
            return null;
        return stdout ?? null;
    } catch (e) {
        return null;
    }
}

function readCpuSpec() {
    let model = null;
    let total = null;
    let cores = null;
    let threadsPerCore = null;

    const out = run(['lscpu', '-J']);
    if (out) {
        try {
            const rows = JSON.parse(out).lscpu ?? [];
            const get = name => {
                const row = rows.find(r => (r.field ?? '').replace(/:$/, '') === name);
                return row?.data ?? null;
            };
            model = get('Model name');
            total = parseInt(get('CPU(s)'), 10) || null;
            const coresPerSocket = parseInt(get('Core(s) per socket'), 10) || null;
            const sockets = parseInt(get('Socket(s)'), 10) || 1;
            if (coresPerSocket)
                cores = coresPerSocket * sockets;
            threadsPerCore = parseInt(get('Thread(s) per core'), 10) || null;
        } catch (e) {
            // fall back to /proc/cpuinfo below
        }
    }

    if (!model || !total) {
        const cpuinfo = readText('/proc/cpuinfo') ?? '';
        model = model ?? /^model name\s*:\s*(.+)$/m.exec(cpuinfo)?.[1]?.trim() ?? null;
        if (!total) {
            const count = (cpuinfo.match(/^processor\s*:/gm) ?? []).length;
            total = count || null;
        }
    }

    let detail = '';
    if (cores && total)
        detail = cores === total ? `${cores} cores` : `${cores} cores · ${total} threads`;
    else if (total && threadsPerCore && threadsPerCore > 1)
        detail = `${total} threads`;
    else if (total)
        detail = `${total} cores`;

    return {value: model ?? 'Unknown CPU', detail};
}

function readMemorySpec() {
    const text = readText('/proc/meminfo') ?? '';
    const match = /^MemTotal:\s+(\d+)\s+kB/m.exec(text);
    if (!match)
        return 'Unknown';
    const kib = parseInt(match[1], 10);
    const gib = kib / (1024 * 1024);
    if (gib >= 1)
        return `${gib.toFixed(1)} GiB`;
    return `${Math.round(kib / 1024)} MiB`;
}

const VENDOR_SHORT = [
    [/Advanced Micro Devices/i, 'AMD'],
    [/Intel Corporation/i, 'Intel'],
    [/NVIDIA Corporation/i, 'NVIDIA'],
];

function shortVendor(vendor) {
    for (const [pattern, name] of VENDOR_SHORT) {
        if (pattern.test(vendor))
            return name;
    }
    return vendor.replace(/\s*\[[^\]]*\]\s*/g, ' ').trim();
}

function readGpuSpec() {
    let out = null;
    for (const pciClass of ['::0300', '::0380']) {
        const text = run(['lspci', '-vmm', '-d', pciClass]);
        if (text && text.trim()) {
            out = text;
            break;
        }
    }
    if (!out)
        return null;

    const devices = [];
    let vendor = '';
    let device = '';
    const flush = () => {
        if (!vendor && !device)
            return;
        const name = [vendor ? shortVendor(vendor) : '', device].filter(Boolean).join(' ');
        if (name)
            devices.push(name);
        vendor = '';
        device = '';
    };
    for (const line of out.split('\n')) {
        if (!line.trim()) {
            flush();
            continue;
        }
        if (line.startsWith('Vendor:'))
            vendor = line.slice('Vendor:'.length).trim();
        else if (line.startsWith('Device:'))
            device = line.slice('Device:'.length).trim();
    }
    flush();
    return devices.length ? devices.join(', ') : null;
}

function formatLsblkSize(size) {
    const match = /^([\d.,]+)([KMGTPE]?)(i?B)?$/.exec((size ?? '').trim());
    if (!match)
        return size ?? '';
    const suffix = {K: 'KB', M: 'MB', G: 'GB', T: 'TB', P: 'PB', E: 'EB', '': 'B'}[match[2]];
    return `${match[1]} ${suffix}`;
}

function readStorageSpec() {
    const out = run(['lsblk', '-J', '-d', '-o', 'NAME,SIZE,MODEL,TYPE']);
    if (!out)
        return null;
    let devices = [];
    try {
        devices = JSON.parse(out).blockdevices ?? [];
    } catch (e) {
        return null;
    }
    const disks = devices.filter(d =>
        d.type === 'disk' && !/^(zram|ram|loop|sr|fd|nbd|md|dm-)/.test(d.name ?? ''));
    if (!disks.length)
        return null;
    return disks.map(d => {
        const model = (d.model ?? '').trim();
        const size = formatLsblkSize(d.size);
        return model ? `${model} · ${size}` : `${d.name} · ${size}`;
    }).join(', ');
}

function readOsSpec() {
    const release = readText('/etc/os-release') ?? '';
    const pretty = /^PRETTY_NAME="?([^"\n]+)"?/m.exec(release)?.[1]?.trim() ?? 'Linux';
    const kernel = readText('/proc/sys/kernel/osrelease')?.trim();
    return kernel ? `${pretty} · Linux ${kernel}` : pretty;
}

function readHostSpec() {
    return readText('/proc/sys/kernel/hostname')?.trim() || 'Unknown';
}

export function collectSystemSpecs() {
    const cpu = readCpuSpec();
    const rows = [
        {label: 'CPU', value: cpu.value, detail: cpu.detail},
        {label: 'Memory', value: readMemorySpec()},
    ];
    const gpu = readGpuSpec();
    if (gpu)
        rows.push({label: 'GPU', value: gpu});
    const storage = readStorageSpec();
    if (storage)
        rows.push({label: 'Storage', value: storage});
    rows.push({label: 'OS', value: readOsSpec()});
    rows.push({label: 'Host', value: readHostSpec()});
    return rows;
}
```
`~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID>/network.js`:

```js
// Network addresses: LAN IPv4/IPv6 from `ip -j addr show` and the public IP
// from ipify (https://api.ipify.org, returns the public IPv4 address).

import Gio from 'gi://Gio';

import {fetchJson} from './http.js';

const PUBLIC_IP_URL = 'https://api.ipify.org?format=json';

export function readLocalAddresses() {
    let out = '';
    try {
        const launcher = new Gio.SubprocessLauncher({
            flags: Gio.SubprocessFlags.STDOUT_PIPE | Gio.SubprocessFlags.STDERR_SILENCE,
        });
        const proc = launcher.spawnv(['ip', '-j', 'addr', 'show']);
        const [, stdout] = proc.communicate_utf8(null, null);
        if (!proc.get_if_exited() || proc.get_exit_status() !== 0)
            return [];
        out = stdout ?? '';
    } catch (e) {
        return [];
    }

    let interfaces = [];
    try {
        interfaces = JSON.parse(out);
    } catch (e) {
        return [];
    }

    const result = [];
    for (const iface of interfaces) {
        const name = iface.ifname;
        if (!name || name === 'lo')
            continue;
        const addrs = iface.addr_info ?? [];
        // "global" scope excludes loopback and IPv6 link-local (fe80::).
        const ipv4 = addrs
            .filter(a => a.family === 'inet' && a.scope === 'global')
            .map(a => a.local);
        const ipv6 = addrs
            .filter(a => a.family === 'inet6' && a.scope === 'global')
            .map(a => a.local);
        if (!ipv4.length && !ipv6.length)
            continue;
        result.push({ifname: name, ipv4, ipv6});
    }
    return result;
}

export async function fetchPublicIp(session, cancellable) {
    const data = await fetchJson(session, PUBLIC_IP_URL, cancellable);
    if (typeof data?.ip !== 'string' || !data.ip)
        throw new Error('Unexpected public IP response');
    return data.ip;
}
```
`~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID>/http.js`:

```js
// Shared libsoup 3 helpers. Gio._promisify is applied once per process.

import Gio from 'gi://Gio';
import GLib from 'gi://GLib';
import Soup from 'gi://Soup?version=3.0';

// Live reload re-imports this module fresh each time, so the guard lives on
// globalThis to promisify the shared Soup.Session prototype only once.
export function ensurePromisified() {
    if (globalThis.__desktopWidgetsSoupPromisified)
        return;
    Gio._promisify(Soup.Session.prototype, 'send_and_read_async');
    globalThis.__desktopWidgetsSoupPromisified = true;
}

export function isCancelled(error) {
    return error?.matches?.(Gio.IOErrorEnum, Gio.IOErrorEnum.CANCELLED) ?? false;
}

export async function fetchJson(session, url, cancellable) {
    ensurePromisified();
    const message = Soup.Message.new('GET', url);
    if (!message)
        throw new Error(`Invalid URL: ${url}`);
    const bytes = await session.send_and_read_async(message, GLib.PRIORITY_DEFAULT, cancellable);
    if (message.get_status() !== Soup.Status.OK)
        throw new Error(`HTTP ${message.get_status()} for ${url}`);
    return JSON.parse(new TextDecoder().decode(bytes.get_data()));
}
```
`~/.local/share/gnome-shell/extensions/<DESKTOP_WIDGETS_UUID>/widgets.css`:

```css
/* Desktop Widgets — card surfaces and spacing only.
 * Loaded by impl.js from the active revision snapshot (not auto-loaded as
 * stylesheet.css), so edits here apply on the next live reload.
 * Font family, font size and text color are applied inline from
 * ~/.config/desktop-widgets/config.json (appearance section). */

.dw-column {
    spacing: 14px;
}

.dw-card {
    background-color: rgba(255, 255, 255, 0.74);
    border: 1px solid rgba(0, 0, 0, 0.08);
    border-radius: 10px;
    padding: 14px 16px;
    spacing: 10px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);
}

.dw-header {
    spacing: 8px;
}

.dw-current {
    spacing: 10px;
}

.dw-current-box {
    spacing: 0px;
}

.dw-forecast {
    spacing: 4px;
}

.dw-forecast-row {
    spacing: 8px;
}

.dw-rows {
    spacing: 6px;
}

.dw-spec-row {
    spacing: 10px;
}

.dw-net-row {
    spacing: 10px;
}

.dw-net-group {
    spacing: 4px;
}

.dw-value-box {
    spacing: 1px;
}

.dw-divider {
    height: 1px;
    background-color: rgba(0, 0, 0, 0.10);
}
```
`~/.local/bin/desktop-widgets-reload`:

```bash
#!/usr/bin/env bash
# Trigger a live reload of the <DESKTOP_WIDGETS_UUID> GNOME Shell extension.
#
# Asks the running extension's loader (D-Bus <DESKTOP_WIDGETS_DBUS_NAME>.Reload)
# to re-import impl.js, its helper modules and widgets.css from the current
# sources. Equivalent to saving any extension file, but on demand.
#
# Exit status: 0 reloaded, 1 reload failed or extension not running.

set -u

DEST=<DESKTOP_WIDGETS_DBUS_NAME>
OBJECT=/org/win11/DesktopWidgets
IFACE=<DESKTOP_WIDGETS_DBUS_NAME>

if ! out=$(gdbus call --session --dest "$DEST" --object-path "$OBJECT" \
        --method "$IFACE.Reload" 2>&1); then
    if [[ $out == *"was not provided by any .service files"* ||
          $out == *"ServiceUnknown"* || $out == *"No such name"* ]]; then
        echo "desktop-widgets-reload: extension is not running" \
             "(<DESKTOP_WIDGETS_UUID> must be enabled in this session)" >&2
    else
        echo "desktop-widgets-reload: $out" >&2
    fi
    exit 1
fi

# gdbus prints the (bs) reply as (true, 'reloaded') or (false, 'message').
if [[ $out == "(true,"* ]]; then
    echo "desktop-widgets: reloaded"
    exit 0
fi

msg=${out#(false, }
msg=${msg%)}
echo "desktop-widgets: reload failed: $msg" >&2
exit 1
```
```bash
chmod +x ~/.local/bin/desktop-widgets-reload
```
### Configuration

The extension creates `~/.config/desktop-widgets/config.json` with these defaults on first enable. It watches the directory with `Gio.FileMonitor` (`WATCH_MOVES`, checking both `file` and `other_file` basenames, so atomic replace works), so edits apply live:

```json
{
  "weather": {
    "city": "Kuala Lumpur",
    "country_code": "",
    "latitude": 3.139,
    "longitude": 101.6869,
    "refresh_minutes": 30,
    "temperature_unit": "celsius",
    "wind_speed_unit": "kmh"
  },
  "network": {
    "refresh_seconds": 60,
    "show_public_ip": true
  },
  "appearance": {
    "font_family": "SF Pro Text",
    "font_size": 14,
    "text_color": "#1a1a1a"
  }
}
```

| Key | Meaning |
|---|---|
| `weather.city` | City name shown as the card title and resolved to coordinates through Open-Meteo geocoding. Change it to change the forecast — no coordinates needed. |
| `weather.country_code` | Optional ISO 3166-1 alpha-2 filter (`MY`, `JP`, `GB`, …) to disambiguate same-named cities; empty means no filter. |
| `weather.latitude`, `weather.longitude` | Coordinates used only when `city` is empty; the legacy `location` key, if present, then supplies the title label. Geocoding results override them. |
| `weather.refresh_minutes` | Forecast refresh interval, clamped 5–360 (default 30). Failures retry every 60 s. |
| `weather.temperature_unit` | `celsius` (default) or `fahrenheit`. |
| `weather.wind_speed_unit` | `kmh` (default), `ms`, `mph` or `kn`. |
| `network.refresh_seconds` | Network card refresh interval, clamped 10–3600 (default 60). |
| `network.show_public_ip` | `false` hides the public IP row and skips the api.ipify.org request. |
| `appearance.font_family` | Font family for all widget text (default `SF Pro Text`, step 0a). |
| `appearance.font_size` | Base text size in px, clamped 8–28 (default 14); titles, labels and the large temperature scale relative to it. |
| `appearance.text_color` | `#RGB` or `#RRGGBB` text and icon color (default `#1a1a1a`). |

Invalid values fall back to the defaults individually and numbers are clamped to the ranges above, so a partial edit never breaks the widget. Unknown cities show `Location not found: <city>` in a compacted weather card until the name is fixed; an offline geocoding lookup keeps the last displayed data and retries with the weather refresh. The weather card sends the city name to Open-Meteo and the network card sends one HTTPS request per refresh to `api.ipify.org`; both are plain internet lookups, and `show_public_ip: false` disables the latter.

### Enabling

Step 7e's enabled-extension list already contains `<DESKTOP_WIDGETS_UUID>`; unknown UUIDs are ignored, so the extension starts at the step 11 logout. When adding it to an existing setup, enable it explicitly (the running shell may not have rescanned the new directory yet, so a failure here is harmless):

```bash
gnome-extensions enable <DESKTOP_WIDGETS_UUID> 2>/dev/null || true
```

Post-setup commands:

```bash
desktop-widgets-reload    # force a live reload after editing extension code or widgets.css
```

The CLI prints `desktop-widgets: reloaded` (exit 0), `desktop-widgets: reload failed: <error>` (exit 1) when the edited file does not load, or `desktop-widgets-reload: extension is not running` (exit 1) when `<DESKTOP_WIDGETS_UUID>` is not enabled in the current session. Changing `~/.config/desktop-widgets/config.json` needs neither the CLI nor a reload. The first install — and any later edit to `extension.js` itself — needs a logout/login (step 11).

