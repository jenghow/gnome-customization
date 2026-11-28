# Automatic per-display Windows 11 taskbar sync — proposal

**Status:** Implemented on 2026-11-26 — see section 10. The watcher and its systemd user service are installed and enabled; setup guide step 7g documents installation and use. Live apply and synthetic id-derivation tests passed. Physical hotplug/dock/lid/suspend tests remain.

**Date:** 2026-11-26

**Target environment:** CachyOS, GNOME Shell 51 (Wayland), Dash to Panel 74, ArcMenu, as configured by [`../Windows11-GNOME51-Setup.md`](../Windows11-GNOME51-Setup.md). Laptop with internal eDP panel plus external displays over USB-C alt mode or HDMI, optionally through a dock.

---

## 1. Goal

When a display is connected, disconnected, docked, undocked, or the lid is opened/closed, every active Dash to Panel taskbar should automatically get the Windows 11 layout already used by the manual setup: Start centered immediately left of the app icons, tray on the right, 48 px bottom panel. The user should never have to re-run the step 7b discovery block or log out.

---

## 2. Key finding: the problem is per-display identity, not display count

Counting displays is not sufficient. Dash to Panel stores its layout **per monitor id**, and a display whose id it has never seen silently falls back to its built-in default layout (Start/Activities far left). Nothing is persisted for that id, so the taskbar remains wrong until something writes it.

Findings from the installed Dash to Panel 74 source (`~/.local/share/gnome-shell/extensions/dash-to-panel@jderose9.github.com/`):

- Per-monitor key derivation uses `<vendor>-<serial>` from the **first physical monitor behind each logical monitor** (`panelSettings.js:237-255`). If vendor/serial are missing it falls back to the logical index; if two logical monitors resolve to the same id, it falls back to the connector name.
- A missing key only falls back **in memory** to `Pos.defaults` (`panelSettings.js:99-107`, `:204-208`); it is never written back. This is why a new display shows the far-left default.
- Dash to Panel already listens for Mutter's monitor-change event and rebuilds its panels (`panelManager.js:278-288`).
- External changes to `panel-element-positions` and `panel-sizes` apply live, without logout or shell restart (`panelManager.js:256-260`, `panel.js:642-649`).
- Disconnected ids are **not pruned**. The existing `AUO-0x00000000` entry survives while the internal panel is off, which is what preserves the laptop layout when undocking.

Findings for ArcMenu (`~/.local/share/gnome-shell/extensions/arcmenu@arcmenu.com/`):

- **No per-hotplug work is needed.** When Dash to Panel rebuilds panels it emits `panels-created` (`panelManager.js:110`), and ArcMenu already listens and reattaches a Start button to every panel (`extension.js:140`).
- Its only display-related setting is the global `multi-monitor` boolean, which does not depend on the number of displays and does not change on hotplug. It is a one-time profile setting from setup step 7b.

Mutter exposes `MonitorsChanged` on `org.gnome.Mutter.DisplayConfig` at `/org/gnome/Mutter/DisplayConfig`. This is the correct trigger: it fires after Mutter has applied a display configuration, unlike udev events which fire earlier.

Observations on the current machine (read-only):

| Display | Connector | Dash to Panel id | State |
|---|---|---|---|
| Internal AUO | eDP-1 | `AUO-0x00000000` | connected, output currently off |
| HP E22 G5 | DP-3 | `HPN-CNK51604G2` | active, primary |
| HP E22 G5 | DP-4 | `HPN-CNK3020ZR1` | active |

All three ids are already seeded in dconf, with two logical monitors producing two taskbars. A correct sync tool run today should therefore be a **no-op**, which is a useful first validation.

`panel-element-positions-monitors-sync=true` does not solve this: it only mirrors edits made in the preferences UI across monitors that are already known (`prefs.js:278-288`). It does not seed a new monitor id.

The systemd user session has `graphical-session.target` active and the session bus available, so a user-level watcher needs no extra privileges or packages.

---

## 3. Recommended approach

One small external watcher plus a systemd user service:

```text
MonitorsChanged -> short debounce -> GetCurrentState
                -> derive target ids -> merge missing ids into dconf
                -> Dash to Panel applies live
```

### Why an external watcher

- No logout/login required to update it. GNOME Shell 51.1 refuses edited extension code without a logout, which makes an in-shell implementation painful to iterate on.
- Survives Dash to Panel and ArcMenu EGO updates.
- Uses a stable public D-Bus API instead of extension internals.
- Easy to test in the foreground (`watch -v`), easy to log through the journal, easy to stop/disable.
- Does not fight either extension: it only supplies the per-monitor values Dash to Panel already knows how to consume.

### Why not alternatives

- **Custom GNOME Shell extension:** fastest reaction time, but requires logout-to-update, adds shell-version churn, and gains little over the D-Bus watcher.
- **Patch Dash to Panel:** EGO updates overwrite it, and upstream behavior changes can break it. An upstream feature request (“copy layout to unseeded monitors automatically”) is optional but not a local solution.
- **Polling timer only:** works but reacts slower and wastes wakeups. A signal plus optional low-frequency reconcile is better.
- **udev trigger:** fires before Mutter finishes configuring the display; the D-Bus signal reflects the final state.

---

## 4. Proposed tool

### 4.1 Files

```text
~/.local/bin/win11-taskbar-sync
~/.config/systemd/user/win11-taskbar-sync.service
```

No state file is needed; dconf itself is the state. Optional backups for `--force` can go under `~/.local/state/win11-taskbar-sync/`.

### 4.2 CLI

```bash
win11-taskbar-sync status               # monitors, ids, seeded/missing, flags
win11-taskbar-sync apply --dry-run      # show planned dconf diff, write nothing
win11-taskbar-sync apply                # seed missing ids only
win11-taskbar-sync apply --force        # rewrite template for every id
win11-taskbar-sync watch [-v]           # initial apply + MonitorsChanged loop
```

### 4.3 Detection and id derivation

Read `GetCurrentState` with a typed GDBus unpack rather than the regex currently in setup step 7b. The typed read handles serials containing characters outside `[A-Za-z0-9-]` and lets the tool mirror Dash to Panel's duplicate handling exactly.

Build the target id set from the union of:

1. **Dash to Panel's exact key for every active logical monitor** — take the first physical monitor behind the logical monitor, use `${vendor}-${serial}` when both exist, otherwise the logical index; on duplicate ids fall back to connector, then index. This guarantees the panels that currently exist get the layout.
2. **Every physical monitor's `${vendor}-${serial}`** — pre-seeds displays that are connected but off (like eDP-1 today), displays in mirror mode, and any display that may become active after unmirroring or undocking. This preserves the superset behavior of the existing step 7b block, but with duplicate handling.

If a monitor has no stable vendor/serial pair, log a warning rather than guessing.

### 4.4 What gets written

Merge-only, preserving every existing id and value:

- `panel-element-positions[<id>]` = the existing 9-element Windows 11 template (Start + app icons in one centered group, tray on the right).
- `panel-sizes[<id>]` = 48.

Leave these alone:

- `panel-lengths`, `panel-positions`, `panel-anchors` — their defaults already match the Windows 11 look.
- `isolate-monitors`, `primary-monitor` — user policy, not display topology.
- ArcMenu `multi-monitor`, Dash to Panel `multi-monitors`, `show-favorites-all-monitors`, `panel-element-positions-monitors-sync` — one-time profile flags, not hotplug-dependent. `status` can warn if they have drifted; an optional future `--ensure-flags` could self-heal them.

Never delete ids. Keeping stale entries is a feature: it is what makes docked and undocked layouts survive.

Writes should use `Gio.Settings` with the extension's compiled schema directory (`.../dash-to-panel@jderose9.github.com/schemas`) so values are type-safe and arbitrary monitor serials do not need GVariant quoting. Fallback: `gsettings` with `GSETTINGS_SCHEMA_DIR`.

### 4.5 Watch behavior

1. Connect to the session bus and subscribe to `MonitorsChanged` **before** the first read, so no hotplug is missed.
2. Perform an initial reconcile. This may run before Dash to Panel loads — that is fine, because Dash to Panel reads the values when it enables; if it is already loaded, the change applies live.
3. On signal, debounce roughly 0.5–2 seconds because Mutter can emit several signals during one modeset. Optionally schedule a confirmation reconcile a couple of seconds later.
4. Re-read state and apply idempotently. If nothing is missing, write nothing.
5. On `GetCurrentState` failure, retry with backoff and keep the service alive. On session-bus disconnect, exit nonzero so systemd restarts it.

### 4.6 Service unit (sketch, not installed)

```ini
[Unit]
Description=Windows 11 per-display taskbar layout sync
PartOf=graphical-session.target
After=graphical-session.target

[Service]
Type=simple
ExecStart=%h/.local/bin/win11-taskbar-sync watch
Restart=on-failure
RestartSec=3

[Install]
WantedBy=graphical-session.target
```

Enable with:

```bash
systemctl --user daemon-reload
systemctl --user enable --now win11-taskbar-sync.service
journalctl --user -u win11-taskbar-sync -f
```

On logout, `graphical-session.target` stops and the service stops with it. On the next login it starts and reconciles automatically. The unit inherits the session bus address from the user manager, which was verified present in this environment.

---

## 5. Edge cases covered

- **Dock/undock, HDMI, USB-C alt mode:** a new id is seeded within roughly 0.5–2 seconds; no logout. A brief flash of the default far-left taskbar before the write lands is possible and unavoidable with an external watcher.
- **Lid close/open:** the internal id stays seeded while its output is off, so the laptop layout is correct when it becomes active again.
- **Mirror mode:** one logical monitor, but both physical ids are seeded, so unmirroring is already correct.
- **Two identical monitors with missing or duplicate serials:** replicate Dash to Panel's connector/index fallback instead of writing one key twice.
- **Resolution, rotation, or scale change:** id is unchanged; the reconcile is an idempotent no-op.
- **Manual per-display customization:** preserved by the default ensure-only behavior. `apply --force` is the explicit reset.
- **Old ids for displays no longer connected:** retained by design, not pruned.
- **Dash to Panel or ArcMenu updated/reloaded:** dconf values persist; no script action needed.
- **Suspend/resume:** Mutter normally emits `MonitorsChanged` on re-enumeration. A logind resume hook or low-frequency reconcile can be added later as a safety net if testing shows missed events.

---

## 6. Validation plan (when implementation is approved)

1. `win11-taskbar-sync status` today: 3 physical monitors, 2 logical, 3 ids seeded, nothing missing.
2. `apply --dry-run`: empty diff. Real `apply`: no dconf change.
3. Run `watch -v` in the foreground; unplug/replug one HP monitor — observe the signal, an idempotent no-op, and preserved layout.
4. Connect a different display over HDMI or USB-C — verify the new id appears in dconf within ~2 seconds, Start is centered on the new taskbar, and no logout is required.
5. Test lid close/open, dock/undock, and suspend/resume.
6. Manually tweak one monitor's element positions in Dash to Panel preferences, replug — the tweak survives; `apply --force` restores the template.
7. Log out and back in with the service enabled — it restarts and reconciles with no manual step.
8. Unit-test the pure parts with synthetic display states: mirror mode, duplicate ids, missing vendor/serial, disconnected-but-still-seeded ids.

---

## 7. Documentation impact after implementation

- Add a new setup step 7f (or fold into step 7b) for the script and service. The manual “re-run this block when displays are added or rearranged” note becomes unnecessary; keep `win11-taskbar-sync status` as the diagnostic.
- Step 11 verification: add `systemctl --user status win11-taskbar-sync` and `win11-taskbar-sync status`.
- Troubleshooting:
  - “New display shows the default layout” → check service state and journal.
  - “My per-display tweak was overwritten” → explain ensure-only vs `--force`.
- Step 12 uninstall: stop/disable the service, remove the unit and script. Optionally leave seeded dconf ids in place.

---

## 8. Decisions to confirm before implementation

1. **Default overwrite policy:** seed only missing ids (recommended — preserves manual tweaks), with `--force` available.
2. **Trigger mechanism:** systemd user service (recommended) vs XDG autostart.
3. **Global flags:** leave ArcMenu/Dash to Panel flags untouched and warn in `status` (recommended) vs self-heal them on every apply.
4. **Behavior policy:** apply the Windows 11 taskbar/Start to every display (current setup), or introduce any count-dependent rule such as primary-only when docked.

---

## 9. Next step

Implementation is complete. See section 10 for the final status, the validation performed, and the hardware tests that remain.

## 10. Implementation status (2026-11-26)

Implemented as proposed, with these concrete details:

- Files:
  - `~/.local/bin/win11-taskbar-sync` (executable)
  - `~/.config/systemd/user/win11-taskbar-sync.service`
  - Source copies in this `win11-taskbar-sync/` folder
- The tool uses `Gio.Settings` with the extension's compiled schema source. `panel-element-positions` and `panel-sizes` are schema type `s` holding JSON strings, so the tool parses, merges, and calls `set_string` rather than writing a GVariant dict.
- `apply` seeds missing ids only. `apply --force` rewrites currently detected ids and backs up the old maps under `~/.local/state/win11-taskbar-sync/`; stale ids are never deleted. `--force` intentionally does not touch ids for displays that are not currently detected.
- `watch` debounces `MonitorsChanged` by 0.8 s, runs a confirmation reconcile 2 s later, retries failed `GetCurrentState` calls with backoff, and exits nonzero on session-bus loss. The unit sets `StartLimitIntervalSec=0` so an early start before Mutter exports DisplayConfig does not leave it failed.

Validation performed on 2026-11-26:

- The live topology at implementation time was a ViewSonic `DP-1` (`VSC-VVF212320761`, active and primary) plus the internal `eDP-1` (`AUO-0x00000000`, connected but inactive). `status` reported the ViewSonic id as missing and retained the disconnected HP ids.
- `apply --dry-run` planned exactly the two new map entries. `apply` added them and preserved every existing id and value, verified against a pre-apply dconf dump.
- `status` then exited 0; `apply --dry-run` and `apply --force --dry-run` reported no changes.
- Synthetic states covered duplicate vendor/serial ids (connector fallback), missing vendor/serial (logical-index fallback), mirror mode, and an all-inactive topology.
- The systemd user service is enabled and active; the journal shows a clean `watching org.gnome.Mutter.DisplayConfig MonitorsChanged`.
- Setup guide updates: step 7g now documents installation and use (step 7b points to it), step 11 verifies the service, step 12 uninstalls it, and troubleshooting covers unseeded displays and `--force`.

Not yet exercised on hardware: plug/unplug of an external display, dock/undock, lid close/open, and suspend/resume. The service is running; these can be checked with `journalctl --user -u win11-taskbar-sync -f` and `win11-taskbar-sync status`.
