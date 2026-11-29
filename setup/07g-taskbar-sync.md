[← Setup index](../Windows11-GNOME51-Setup.md) · Step 7g — Taskbar sync

### 7g. Automatic per-display taskbar sync

A monitor id missing from `panel-element-positions` falls back to Dash to Panel's built-in layout (Start/Activities far left), and Dash to Panel never writes that fallback back to dconf. `win11-taskbar-sync` closes that gap: it mirrors Dash to Panel's id derivation, watches Mutter's `MonitorsChanged` signal, and merges the Windows 11 template into `panel-element-positions` and `panel-sizes` for every connected display. It never deletes ids, so layouts for docked, undocked, lid-closed, and mirrored displays survive.

Install the watcher and its systemd user service:

```bash
mkdir -p ~/.local/bin ~/.config/systemd/user
cat > ~/.local/bin/win11-taskbar-sync <<'PY'
#!/usr/bin/env python3
"""Keep the Windows 11 Dash to Panel layout seeded for every connected display.

Dash to Panel 74 keys its per-monitor settings by `<vendor>-<serial>` of the
first physical monitor behind each active logical monitor. An id it has never
seen falls back in memory to its built-in layout (Start/Activities far left)
and is never written back, so a newly connected display shows the wrong
taskbar until something seeds its id.

This tool mirrors Dash to Panel's id derivation, merges the Windows 11
template into the JSON settings maps for every detected display, and never
deletes ids. It can run once (status/apply) or as a systemd user service that
watches Mutter's org.gnome.Mutter.DisplayConfig MonitorsChanged signal.

Usage:
  win11-taskbar-sync status               # displays, ids, seeded/missing, flags
  win11-taskbar-sync apply --dry-run      # show the planned changes, write nothing
  win11-taskbar-sync apply                # seed missing ids only
  win11-taskbar-sync apply --force        # reset currently detected ids
  win11-taskbar-sync watch [-v]           # apply once, then react to hotplug
"""

from __future__ import annotations

import argparse
import json
import os
import signal
import sys
import time
from dataclasses import dataclass
from pathlib import Path

import gi

gi.require_version("Gio", "2.0")
gi.require_version("GLib", "2.0")
gi.require_version("GLibUnix", "2.0")
from gi.repository import Gio, GLib, GLibUnix

APP = "win11-taskbar-sync"

DTP_UUID = "dash-to-panel@jderose9.github.com"
ARC_UUID = "arcmenu@arcmenu.com"
DTP_SCHEMA_ID = "org.gnome.shell.extensions.dash-to-panel"
ARC_SCHEMA_ID = "org.gnome.shell.extensions.arcmenu"

EXTENSION_DIR = Path.home() / ".local/share/gnome-shell/extensions"
DTP_SCHEMA_DIR = EXTENSION_DIR / DTP_UUID / "schemas"
ARC_SCHEMA_DIR = EXTENSION_DIR / ARC_UUID / "schemas"

POSITIONS_KEY = "panel-element-positions"
SIZES_KEY = "panel-sizes"
PANEL_SIZE = 48

DISPLAYCONFIG_NAME = "org.gnome.Mutter.DisplayConfig"
DISPLAYCONFIG_PATH = "/org/gnome/Mutter/DisplayConfig"
DISPLAYCONFIG_IFACE = "org.gnome.Mutter.DisplayConfig"

DBUS_TIMEOUT_MS = 5000
DEBOUNCE_MS = 800
CONFIRM_SECONDS = 2
RETRY_MAX_SECONDS = 30

_state_home = os.environ.get("XDG_STATE_HOME")
STATE_DIR = (
    Path(_state_home) if _state_home else Path.home() / ".local/state"
) / APP

# The Windows 11 layout used by setup step 7b: Start and app icons in one
# centered group, tray on the right. Order matters to Dash to Panel.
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


class ToolError(Exception):
    """A user-facing, non-crash error."""


@dataclass(frozen=True)
class Monitor:
    connector: str
    vendor: str
    product: str
    serial: str

    @property
    def stable_id(self) -> str | None:
        if self.vendor and self.serial:
            return f"{self.vendor}-{self.serial}"
        return None


@dataclass(frozen=True)
class LogicalMonitor:
    index: int
    primary: bool
    physical: tuple[Monitor, ...]


@dataclass
class DisplayState:
    monitors: list[Monitor]
    logical: list[LogicalMonitor]


@dataclass(frozen=True)
class IdEntry:
    id: str
    source: str
    description: str


@dataclass(frozen=True)
class Change:
    key: str
    monitor_id: str
    action: str  # "add" or "rewrite"


def log(message: str) -> None:
    print(f"{APP}: {message}", file=sys.stderr, flush=True)


def template() -> list[dict]:
    return [dict(element) for element in ELEMENTS]


def load_settings(schema_dir: Path, schema_id: str) -> Gio.Settings:
    compiled = schema_dir / "gschemas.compiled"
    if not compiled.is_file():
        raise ToolError(f"compiled schema not found: {compiled}")
    source = Gio.SettingsSchemaSource.new_from_directory(
        str(schema_dir), Gio.SettingsSchemaSource.get_default(), False
    )
    schema = source.lookup(schema_id, True) if source is not None else None
    if schema is None:
        raise ToolError(f"schema {schema_id} not found in {schema_dir}")
    return Gio.Settings.new_full(schema, None, None)


def read_json_map(settings: Gio.Settings, key: str) -> dict:
    raw = settings.get_string(key)
    if not raw:
        return {}
    try:
        value = json.loads(raw)
    except json.JSONDecodeError as error:
        raise ToolError(f"{key} is not valid JSON: {error}") from error
    if not isinstance(value, dict):
        raise ToolError(
            f"{key} must be a JSON object, got {type(value).__name__}"
        )
    return value


def write_json_map(settings: Gio.Settings, key: str, value: dict) -> None:
    settings.set_string(key, json.dumps(value, separators=(",", ":")))


def make_proxy(bus: Gio.DBusConnection | None = None) -> Gio.DBusProxy:
    flags = Gio.DBusProxyFlags.DO_NOT_LOAD_PROPERTIES
    if bus is None:
        return Gio.DBusProxy.new_for_bus_sync(
            Gio.BusType.SESSION,
            flags,
            None,
            DISPLAYCONFIG_NAME,
            DISPLAYCONFIG_PATH,
            DISPLAYCONFIG_IFACE,
            None,
        )
    return Gio.DBusProxy.new_sync(
        bus,
        flags,
        None,
        DISPLAYCONFIG_NAME,
        DISPLAYCONFIG_PATH,
        DISPLAYCONFIG_IFACE,
        None,
    )


def read_display_state(proxy: Gio.DBusProxy) -> DisplayState:
    try:
        reply = proxy.call_sync(
            "GetCurrentState",
            None,
            Gio.DBusCallFlags.NONE,
            DBUS_TIMEOUT_MS,
            None,
        )
    except GLib.Error as error:
        raise ToolError(f"GetCurrentState failed: {error.message}") from error

    _serial, monitors_raw, logical_raw, _properties = reply.unpack()

    monitors = [Monitor(*spec) for spec, _modes, _props in monitors_raw]

    logical = []
    for index, entry in enumerate(logical_raw):
        _x, _y, _scale, _transform, primary, physical_raw, _props = entry
        physical = tuple(Monitor(*spec) for spec in physical_raw)
        logical.append(
            LogicalMonitor(index=index, primary=bool(primary), physical=physical)
        )

    return DisplayState(monitors=monitors, logical=logical)


def derive_ids(state: DisplayState) -> list[IdEntry]:
    """Mirror Dash to Panel's monitor-id derivation, plus connected-but-off ids.

    Dash to Panel 74 uses the first physical monitor behind each active logical
    monitor, prefers `<vendor>-<serial>`, and falls back to the connector name
    and then the logical index on duplicates. This function reproduces that
    order exactly, then adds every connected monitor's stable id so displays
    that are off (lid closed) or mirrored are pre-seeded too.
    """
    active_connectors = {
        monitor.connector
        for logical in state.logical
        for monitor in logical.physical
    }

    entries: list[IdEntry] = []
    used: set[str] = set()

    for logical in state.logical:
        if logical.physical:
            first = logical.physical[0]
            connector = first.connector
            monitor_id = str(logical.index)
            if first.vendor and first.serial:
                monitor_id = f"{first.vendor}-{first.serial}"
            if monitor_id in used:
                if connector and connector not in used:
                    monitor_id = connector
                else:
                    monitor_id = str(logical.index)
            description = (
                f"logical {logical.index} ({connector}"
                f"{', primary' if logical.primary else ''})"
            )
        else:
            monitor_id = str(logical.index)
            description = f"logical {logical.index} (no physical monitor)"
            log(
                f"warning: logical monitor {logical.index} has no physical "
                "monitor"
            )

        used.add(monitor_id)
        entries.append(IdEntry(monitor_id, "logical", description))

    for monitor in state.monitors:
        stable = monitor.stable_id
        if stable is None:
            log(
                f"warning: {monitor.connector} has no stable vendor/serial; "
                "not pre-seeding it"
            )
            continue
        if stable in used:
            continue
        used.add(stable)
        state_text = (
            "active"
            if monitor.connector in active_connectors
            else "connected, inactive"
        )
        entries.append(
            IdEntry(stable, "physical", f"{monitor.connector} ({state_text})")
        )

    return entries


def plan_changes(
    settings: Gio.Settings, state: DisplayState, force: bool = False
) -> tuple[
    list[IdEntry],
    list[Change],
    dict,
    dict,
    dict,
    dict,
]:
    positions = read_json_map(settings, POSITIONS_KEY)
    sizes = read_json_map(settings, SIZES_KEY)
    new_positions = dict(positions)
    new_sizes = dict(sizes)

    entries = derive_ids(state)
    changes: list[Change] = []

    for entry in entries:
        monitor_id = entry.id

        if monitor_id not in new_positions:
            new_positions[monitor_id] = template()
            changes.append(Change(POSITIONS_KEY, monitor_id, "add"))
        elif force and new_positions[monitor_id] != ELEMENTS:
            new_positions[monitor_id] = template()
            changes.append(Change(POSITIONS_KEY, monitor_id, "rewrite"))

        if monitor_id not in new_sizes:
            new_sizes[monitor_id] = PANEL_SIZE
            changes.append(Change(SIZES_KEY, monitor_id, "add"))
        elif force and new_sizes[monitor_id] != PANEL_SIZE:
            new_sizes[monitor_id] = PANEL_SIZE
            changes.append(Change(SIZES_KEY, monitor_id, "rewrite"))

    return entries, changes, positions, sizes, new_positions, new_sizes


def write_backup(positions: dict, sizes: dict) -> None:
    stamp = time.strftime("%Y%m%d-%H%M%S")
    backup_dir = STATE_DIR / f"backup-{stamp}"
    backup_dir.mkdir(parents=True, exist_ok=True)
    (backup_dir / f"{POSITIONS_KEY}.json").write_text(
        json.dumps(positions, indent=2) + "\n", encoding="utf-8"
    )
    (backup_dir / f"{SIZES_KEY}.json").write_text(
        json.dumps(sizes, indent=2) + "\n", encoding="utf-8"
    )
    log(f"backup written to {backup_dir}")


def perform_apply(
    settings: Gio.Settings,
    changes: list[Change],
    positions: dict,
    sizes: dict,
    new_positions: dict,
    new_sizes: dict,
    force: bool,
) -> None:
    if not changes:
        return
    if force:
        write_backup(positions, sizes)
    if new_positions != positions:
        write_json_map(settings, POSITIONS_KEY, new_positions)
    if new_sizes != sizes:
        write_json_map(settings, SIZES_KEY, new_sizes)
    settings.sync()


def cmd_status(_args: argparse.Namespace) -> int:
    dtp = load_settings(DTP_SCHEMA_DIR, DTP_SCHEMA_ID)
    state = read_display_state(make_proxy())
    entries = derive_ids(state)
    positions = read_json_map(dtp, POSITIONS_KEY)
    sizes = read_json_map(dtp, SIZES_KEY)

    print("Mutter displays:")
    active = {
        monitor.connector
        for logical in state.logical
        for monitor in logical.physical
    }
    if not state.monitors:
        print("  (none)")
    for monitor in state.monitors:
        state_text = (
            "active" if monitor.connector in active else "connected, inactive"
        )
        stable = monitor.stable_id or "no stable id"
        print(
            f"  {monitor.connector:<8} {monitor.vendor:<4} "
            f"{monitor.product:<20} serial={monitor.serial or '-':<16} "
            f"[{state_text}] id={stable}"
        )

    print("\nLogical monitors:")
    if not state.logical:
        print("  (none)")
    for logical in state.logical:
        connectors = ", ".join(m.connector for m in logical.physical) or "?"
        suffix = "  primary" if logical.primary else ""
        print(f"  [{logical.index}] {connectors}{suffix}")

    print("\nDash to Panel ids:")
    detected: set[str] = set()
    missing: list[str] = []
    for entry in entries:
        detected.add(entry.id)
        if entry.id not in positions:
            position_state = "MISSING"
        elif positions[entry.id] == ELEMENTS:
            position_state = "seeded"
        else:
            position_state = "seeded (custom)"

        if entry.id not in sizes:
            size_state = "MISSING"
        elif sizes[entry.id] == PANEL_SIZE:
            size_state = "seeded"
        else:
            size_state = f"seeded ({sizes[entry.id]}px)"

        if entry.id not in positions or entry.id not in sizes:
            missing.append(entry.id)

        print(
            f"  {entry.id:<28} positions={position_state:<18} "
            f"sizes={size_state:<14} {entry.source}: {entry.description}"
        )

    stale = sorted((set(positions) | set(sizes)) - detected)
    if stale:
        print("\nRetained ids for displays not currently detected (not pruned):")
        for monitor_id in stale:
            print(f"  {monitor_id}")

    print("\nProfile flags:")
    for key in (
        "multi-monitors",
        "show-favorites-all-monitors",
        "panel-element-positions-monitors-sync",
    ):
        value = dtp.get_boolean(key)
        verdict = "OK" if value else "WARNING (expected true)"
        print(f"  {key}={str(value).lower():<5} {verdict}")

    try:
        arc = load_settings(ARC_SCHEMA_DIR, ARC_SCHEMA_ID)
        value = arc.get_boolean("multi-monitor")
        verdict = "OK" if value else "WARNING (expected true)"
        print(f"  multi-monitor={str(value).lower():<5} {verdict}")
    except ToolError as error:
        print(f"  multi-monitor: unavailable ({error})")

    print()
    if missing:
        print(f"{len(missing)} display id(s) missing. Run: {APP} apply")
        return 1
    print("All detected display ids are seeded.")
    return 0


def cmd_apply(args: argparse.Namespace) -> int:
    dtp = load_settings(DTP_SCHEMA_DIR, DTP_SCHEMA_ID)
    state = read_display_state(make_proxy())
    _entries, changes, positions, sizes, new_positions, new_sizes = plan_changes(
        dtp, state, force=args.force
    )

    if not changes:
        print(
            "No changes: every detected display id already matches the "
            "Windows 11 template."
        )
        return 0

    if args.dry_run:
        for change in changes:
            print(f"Would {change.action} {change.key}[{change.monitor_id}]")
        print(f"\nDry run: {len(changes)} change(s) planned; nothing written.")
        return 0

    perform_apply(
        dtp, changes, positions, sizes, new_positions, new_sizes, args.force
    )
    for change in changes:
        past = "Added" if change.action == "add" else "Rewrote"
        print(f"{past} {change.key}[{change.monitor_id}]")
    print(
        f"\nApplied {len(changes)} change(s). "
        "Existing ids and values were preserved."
    )
    return 0


class Watcher:
    def __init__(self, settings: Gio.Settings, verbose: bool) -> None:
        self.settings = settings
        self.verbose = verbose
        self.loop = GLib.MainLoop()
        self.bus: Gio.DBusConnection | None = None
        self.proxy: Gio.DBusProxy | None = None
        self.debounce_id = 0
        self.confirm_id = 0
        self.retry_id = 0
        self.retry_delay = 1
        self.exit_code = 0

    def run(self) -> int:
        self.bus = Gio.bus_get_sync(Gio.BusType.SESSION, None)
        self.bus.connect("closed", self._on_bus_closed)
        self.proxy = make_proxy(self.bus)
        self.proxy.connect("g-signal", self._on_g_signal)

        GLibUnix.signal_add(
            GLib.PRIORITY_DEFAULT, signal.SIGTERM, self._on_terminate
        )
        GLibUnix.signal_add(
            GLib.PRIORITY_DEFAULT, signal.SIGINT, self._on_terminate
        )

        log("watching org.gnome.Mutter.DisplayConfig MonitorsChanged")
        self.reconcile("startup")
        self.loop.run()
        return self.exit_code

    def _on_g_signal(
        self,
        _proxy: Gio.DBusProxy,
        _sender_name: str,
        signal_name: str,
        _parameters: GLib.Variant,
    ) -> None:
        if signal_name != "MonitorsChanged":
            return
        if self.verbose:
            log("MonitorsChanged received")
        if self.debounce_id:
            GLib.source_remove(self.debounce_id)
        self.debounce_id = GLib.timeout_add(
            DEBOUNCE_MS, self._on_debounce
        )

    def _on_debounce(self) -> bool:
        self.debounce_id = 0
        if self.reconcile("monitors-changed"):
            if self.confirm_id:
                GLib.source_remove(self.confirm_id)
            self.confirm_id = GLib.timeout_add_seconds(
                CONFIRM_SECONDS, self._on_confirm
            )
        return GLib.SOURCE_REMOVE

    def _on_confirm(self) -> bool:
        self.confirm_id = 0
        self.reconcile("confirm")
        return GLib.SOURCE_REMOVE

    def _schedule_retry(self) -> None:
        if self.retry_id:
            return
        delay = self.retry_delay
        self.retry_delay = min(self.retry_delay * 2, RETRY_MAX_SECONDS)
        log(f"retrying in {delay}s")
        self.retry_id = GLib.timeout_add_seconds(delay, self._on_retry)

    def _on_retry(self) -> bool:
        self.retry_id = 0
        self.reconcile("retry")
        return GLib.SOURCE_REMOVE

    def reconcile(self, reason: str) -> bool:
        try:
            state = read_display_state(self.proxy)
            _entries, changes, positions, sizes, new_positions, new_sizes = (
                plan_changes(self.settings, state, force=False)
            )
            if changes:
                perform_apply(
                    self.settings,
                    changes,
                    positions,
                    sizes,
                    new_positions,
                    new_sizes,
                    force=False,
                )
                for change in changes:
                    log(
                        f"{reason}: {change.action} "
                        f"{change.key}[{change.monitor_id}]"
                    )
            elif self.verbose:
                log(f"{reason}: no changes")
            self.retry_delay = 1
            return True
        except Exception as error:  # keep the service alive on transient errors
            log(f"{reason}: reconcile failed: {error}")
            self._schedule_retry()
            return False

    def _on_bus_closed(
        self,
        _connection: Gio.DBusConnection,
        _remote_peer_vanished: bool,
        error: GLib.Error | None,
    ) -> None:
        reason = error.message if error is not None else "connection closed"
        log(f"session bus closed ({reason}); exiting so systemd can restart")
        self.exit_code = 1
        self.loop.quit()

    def _on_terminate(self) -> bool:
        log("termination requested")
        self.exit_code = 0
        self.loop.quit()
        return GLib.SOURCE_REMOVE


def cmd_watch(args: argparse.Namespace) -> int:
    settings = load_settings(DTP_SCHEMA_DIR, DTP_SCHEMA_ID)
    return Watcher(settings, args.verbose).run()


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(
        prog=APP,
        description=(
            "Keep the Windows 11 Dash to Panel layout seeded for every "
            "connected display."
        ),
        epilog=(
            "apply only adds missing monitor ids by default, preserving "
            "manual per-display tweaks. --force rewrites the template for "
            "currently detected ids and backs up the old maps under "
            "~/.local/state/win11-taskbar-sync/. Stale ids are never deleted."
        ),
    )
    subparsers = parser.add_subparsers(dest="command", required=True)

    status_parser = subparsers.add_parser(
        "status", help="show displays, ids, seeded/missing state, and flags"
    )
    status_parser.set_defaults(func=cmd_status)

    apply_parser = subparsers.add_parser(
        "apply", help="seed missing display ids"
    )
    apply_parser.add_argument(
        "--dry-run",
        action="store_true",
        help="show the planned changes and write nothing",
    )
    apply_parser.add_argument(
        "--force",
        action="store_true",
        help=(
            "rewrite the Windows 11 template for currently detected ids "
            "(stale ids are retained)"
        ),
    )
    apply_parser.set_defaults(func=cmd_apply)

    watch_parser = subparsers.add_parser(
        "watch", help="apply once, then react to MonitorsChanged"
    )
    watch_parser.add_argument(
        "-v",
        "--verbose",
        action="store_true",
        help="log signals and no-op reconciles",
    )
    watch_parser.set_defaults(func=cmd_watch)

    return parser


def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    try:
        return args.func(args)
    except ToolError as error:
        log(f"error: {error}")
        return 2
    except GLib.Error as error:
        log(f"D-Bus error: {error.message}")
        return 2
    except KeyboardInterrupt:
        return 130


if __name__ == "__main__":
    sys.exit(main())
PY
chmod +x ~/.local/bin/win11-taskbar-sync

cat > ~/.config/systemd/user/win11-taskbar-sync.service <<'EOF'
[Unit]
Description=Windows 11 per-display taskbar layout sync
PartOf=graphical-session.target
After=graphical-session.target
# Mutter may not own the DisplayConfig name yet when the session starts.
StartLimitIntervalSec=0

[Service]
Type=simple
Environment=PYTHONUNBUFFERED=1
ExecStart=%h/.local/bin/win11-taskbar-sync watch
Restart=on-failure
RestartSec=3

[Install]
WantedBy=graphical-session.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now win11-taskbar-sync.service
systemctl --user status win11-taskbar-sync.service --no-pager
journalctl --user -u win11-taskbar-sync -n 20 --no-pager
```

Usage:

```bash
win11-taskbar-sync status          # displays, derived ids, seeded/missing, flags
win11-taskbar-sync apply --dry-run # show the planned dconf changes
win11-taskbar-sync apply           # seed missing ids only
win11-taskbar-sync apply --force   # reset currently detected ids (backs up first)
win11-taskbar-sync watch -v        # foreground debug; the service runs this
```

`apply` is merge-only and preserves per-display tweaks. `--force` rewrites only currently detected ids and saves the old JSON maps under `~/.local/state/win11-taskbar-sync/`; ids for displays that are not connected are never deleted. The service debounces Mutter's signal (0.8 s), runs a confirmation reconcile 2 s later, and exits nonzero if the session bus disappears so systemd restarts it. `enable --now` starts it immediately; no logout is needed. On logout `graphical-session.target` stops it; on the next login it starts and reconciles automatically.

After a hotplug, `journalctl --user -u win11-taskbar-sync -f` shows the reconcile and `win11-taskbar-sync status` shows the derived ids. If the guide was copied together with the repository's `win11-taskbar-sync/` folder (a sibling of `setup/`), that folder contains the same files.
