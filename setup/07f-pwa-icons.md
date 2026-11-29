[← Setup index](../Windows11-GNOME51-Setup.md) · Step 7f — Browser PWA icons

### 7f. Browser PWA icons — Chrome/Edge under Wayland

**LLM: run this section only when `<INSTALL_PWA_FIX>` is `yes`; it rewrites browser-generated desktop entries.**

Chromium-based browsers write the **X11** WM class into the desktop entries they generate for installed web apps (`StartupWMClass=crx_<app-id>`), but under Wayland the window's `app_id` is the desktop file stem — `chrome-<app-id>-<Profile>` or `msedge-<app-id>-<Profile>`, optionally behind a Flatpak prefix (`com.google.Chrome.flextop.`, `com.microsoft.Edge.flextop.`). GNOME Shell matches the app_id against `StartupWMClass` first and does not fall back to the desktop file ID, so the PWA window groups under the browser and Dash to Panel shows the browser icon instead of the PWA's.

Install a fixer that rewrites `StartupWMClass` to the Wayland app_id and repairs a dead absolute `Icon=` path from the browser's hicolor PNG:

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/pwa-icon-fix <<'PY'
#!/usr/bin/env python3
"""Fix GNOME Wayland app matching for Chrome/Edge PWA desktop entries.

Chrome and Edge write the X11 WM_CLASS into StartupWMClass (crx_<app-id>,
sometimes crx__<app-id>), but on Wayland the window's app_id is the desktop
file stem: chrome-<app-id>-<Profile> or msedge-<app-id>-<Profile>, optionally
behind a Flatpak prefix (com.google.Chrome.flextop. /
com.microsoft.Edge.flextop.). GNOME Shell matches the Wayland app_id against
StartupWMClass first and never falls back to the desktop file ID, so the PWA
window groups under the browser and Dash to Panel shows the browser icon.

This script rewrites StartupWMClass to the Wayland app_id. It also repairs an
Icon= absolute path that no longer exists when the browser's hicolor PNG is
present. Only entries whose current value starts with crx_ are touched unless
--force is given.

Usage: pwa-icon-fix [--dry-run] [--quiet] [--force] [--dir DIR]

Close/reopen an affected PWA window afterwards: GNOME caches the window->app
association at window creation.
"""
from __future__ import annotations

import argparse
import os
import re
import shutil
import subprocess
import sys
import tempfile
from pathlib import Path

FLATPAK_PREFIXES = ('com.google.Chrome.flextop.', 'com.microsoft.Edge.flextop.')
APP_PREFIXES = ('chrome-', 'msedge-')
HICOLOR_SIZES = ('512x512', '256x256', '128x128', '64x64', '48x48', '32x32')
GROUP_RE = re.compile(r'^\s*\[(.+?)\]\s*$')
EXEC_RE = re.compile(r'^\s*Exec\s*=')
BAD_WMCLASS_RE = re.compile(r'^crx_', re.IGNORECASE)


def expected_app_id(stem: str) -> str | None:
    """Return the Wayland app_id for a PWA desktop file stem, or None."""
    if stem.startswith(APP_PREFIXES):
        return stem
    for prefix in FLATPAK_PREFIXES:
        if stem.startswith(prefix):
            rest = stem[len(prefix):]
            if rest.startswith(APP_PREFIXES):
                return rest
    return None


def hicolor_icon(app_id: str) -> Path | None:
    data_home = Path(os.environ.get('XDG_DATA_HOME') or Path.home() / '.local' / 'share')
    for size in HICOLOR_SIZES:
        candidate = data_home / 'icons' / 'hicolor' / size / 'apps' / f'{app_id}.png'
        if candidate.is_file():
            return candidate
    return None


def group_bounds(lines: list[str], name: str = 'Desktop Entry') -> tuple[int, int] | None:
    start = None
    for i, line in enumerate(lines):
        m = GROUP_RE.match(line)
        if not m:
            continue
        if start is not None:
            return start, i
        if m.group(1).strip() == name:
            start = i
    if start is None:
        return None
    return start, len(lines)


def get_value(lines: list[str], start: int, end: int, key: str) -> str | None:
    pattern = re.compile(r'^\s*' + re.escape(key) + r'\s*=\s*(.*?)\s*$')
    for line in lines[start + 1:end]:
        m = pattern.match(line)
        if m:
            return m.group(1)
    return None


def set_value(lines: list[str], start: int, end: int, key: str, value: str) -> str | None:
    """Set key=value in the group; return the old value or None if inserted."""
    pattern = re.compile(
        r'^(?P<lead>\s*' + re.escape(key) + r'\s*=\s*)(?P<value>.*?)'
        r'(?P<nl>\r?\n)?$')
    for i in range(start + 1, end):
        m = pattern.match(lines[i])
        if m:
            old = m.group('value')
            nl = m.group('nl') or '\n'
            lines[i] = f'{key}={value}{nl}'
            return old
    insert_at = start + 1
    for i in range(start + 1, end):
        if EXEC_RE.match(lines[i]):
            insert_at = i + 1
    lines.insert(insert_at, f'{key}={value}\n')
    return None


def write_atomic(path: Path, lines: list[str]) -> None:
    st = path.stat()
    fd, tmp = tempfile.mkstemp(prefix=path.name + '.', dir=path.parent)
    try:
        with os.fdopen(fd, 'w', encoding='utf-8', errors='surrogateescape',
                       newline='') as f:
            f.writelines(lines)
        os.chmod(tmp, st.st_mode)
        os.replace(tmp, path)
    except BaseException:
        try:
            os.unlink(tmp)
        except OSError:
            pass
        raise


def fix_entry(path: Path, force: bool, dry_run: bool) -> tuple[list[str], list[str]]:
    app_id = expected_app_id(path.name[:-len('.desktop')])
    if app_id is None:
        return [], []

    with open(path, encoding='utf-8', errors='surrogateescape', newline='') as f:
        lines = f.read().splitlines(keepends=True)

    bounds = group_bounds(lines)
    if bounds is None:
        return [], [f'{path.name}: no [Desktop Entry] group, skipped']
    start, end = bounds
    changes: list[str] = []
    warnings: list[str] = []

    current = get_value(lines, start, end, 'StartupWMClass')
    if current != app_id:
        if current is None:
            changes.append(f'StartupWMClass (missing) -> {app_id}')
            set_value(lines, start, end, 'StartupWMClass', app_id)
        elif force or BAD_WMCLASS_RE.match(current):
            changes.append(f'StartupWMClass {current} -> {app_id}')
            set_value(lines, start, end, 'StartupWMClass', app_id)
        else:
            warnings.append(
                f'{path.name}: StartupWMClass={current} != {app_id}; '
                f'left alone (use --force to override)')

    icon = get_value(lines, start, end, 'Icon')
    if icon and '/' in icon:
        icon_path = Path(os.path.expanduser(icon))
        if not icon_path.is_file():
            fallback = hicolor_icon(app_id)
            if fallback is not None:
                changes.append(f'Icon {icon} -> {fallback}')
                set_value(lines, start, end, 'Icon', str(fallback))
            else:
                warnings.append(
                    f'{path.name}: Icon {icon} is missing and no hicolor '
                    f'{app_id}.png was found')

    if changes and not dry_run:
        write_atomic(path, lines)
    return changes, warnings


def main() -> int:
    parser = argparse.ArgumentParser(
        description='Fix StartupWMClass/Icon in Chrome and Edge PWA desktop '
                    'entries so GNOME Wayland matches the PWA app.')
    parser.add_argument('--dry-run', action='store_true',
                        help='report changes without writing files')
    parser.add_argument('--quiet', action='store_true',
                        help='only print entries that were fixed')
    parser.add_argument('--force', action='store_true',
                        help='also replace a StartupWMClass that is not crx_*')
    parser.add_argument('--dir', type=Path, default=None,
                        help='applications directory (default: XDG data dir)')
    args = parser.parse_args()

    data_home = Path(os.environ.get('XDG_DATA_HOME') or Path.home() / '.local' / 'share')
    app_dir = args.dir or data_home / 'applications'
    if not app_dir.is_dir():
        print(f'not a directory: {app_dir}', file=sys.stderr)
        return 1

    fixed = 0
    ok = 0
    failed = 0
    changed_any = False
    for path in sorted(app_dir.glob('*.desktop')):
        if expected_app_id(path.name[:-len('.desktop')]) is None:
            continue
        try:
            changes, warnings = fix_entry(path, args.force, args.dry_run)
        except OSError as e:
            print(f'{path.name}: {e}', file=sys.stderr)
            failed += 1
            continue
        for warning in warnings:
            print(warning, file=sys.stderr)
        if changes:
            fixed += 1
            changed_any = True
            prefix = 'would fix' if args.dry_run else 'fixed'
            print(f'{prefix} {path.name}: ' + '; '.join(changes))
        else:
            ok += 1

    if changed_any and not args.dry_run:
        udb = shutil.which('update-desktop-database')
        if udb:
            subprocess.run([udb, str(app_dir)],
                           stdout=subprocess.DEVNULL,
                           stderr=subprocess.DEVNULL, check=False)

    if not args.quiet and not args.dry_run:
        print(f'{fixed} fixed, {ok} already correct')
        if fixed:
            print('Close and reopen the affected PWA windows to refresh the '
                  'window->app association.')
    return 1 if failed else 0


if __name__ == '__main__':
    sys.exit(main())
PY
chmod +x ~/.local/bin/pwa-icon-fix

pwa-icon-fix --dry-run   # preview
pwa-icon-fix             # apply
```

Then install a systemd user path unit so the fix re-applies whenever a browser rewrites a PWA entry — Chrome and Edge regenerate these files on PWA updates and reinstalls, reverting the fix:

```bash
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/pwa-icon-fix.service <<'EOF'
[Unit]
Description=Fix browser PWA desktop entries for Wayland app matching

[Service]
Type=oneshot
ExecStart=%h/.local/bin/pwa-icon-fix --quiet
EOF
cat > ~/.config/systemd/user/pwa-icon-fix.path <<'EOF'
[Unit]
Description=Watch browser PWA desktop entries for rewrites

[Path]
PathModified=%h/.local/share/applications
Unit=pwa-icon-fix.service

[Install]
WantedBy=default.target
EOF
systemctl --user daemon-reload
systemctl --user enable --now pwa-icon-fix.path
systemctl --user status pwa-icon-fix.path --no-pager
```

- The script only touches recognized PWA entries (`chrome-*`, `msedge-*`, and the Flatpak prefixes above). A `StartupWMClass` value that does not start with `crx_` is reported and left alone unless `--force` is passed.
- Flags: `--dry-run` previews, `--quiet` prints only fixes (used by the unit), `--force` overrides a custom class, `--dir DIR` targets another applications directory.
- GNOME caches the window→app association until the window is recreated: close and reopen the PWA (restart the browser if the window existed before the fix) after `pwa-icon-fix` reports a change. No logout is needed.
- Check `systemctl --user status pwa-icon-fix.service` if an icon reverts; the path unit runs the fixer within seconds of a desktop-entry change.
