[← Setup index](../Windows11-GNOME51-Setup.md) · Step 2 — GTK theme

## 2. GTK theme — Fluent, blue, round, light + dark

```bash
rm -rf /tmp/fluent-gtk-build
git clone --depth=1 https://github.com/vinceliuice/Fluent-gtk-theme.git /tmp/fluent-gtk-build
cd /tmp/fluent-gtk-build
./install.sh -d ~/.themes --tweaks round
ls -d ~/.themes/Fluent-round-{Light,Dark} ~/.themes/Fluent-round-{Light,Dark}-compact
```

GTK3 apps (Chromium, older GTK apps) only search `~/.local/share/themes` — symlink the variants there or they fall back to light Adwaita:

```bash
mkdir -p ~/.local/share/themes
for t in Fluent-round Fluent-round-compact \
         Fluent-round-Dark Fluent-round-Dark-compact \
         Fluent-round-Light Fluent-round-Light-compact; do
  ln -sfn "$HOME/.themes/$t" "$HOME/.local/share/themes/$t"
done
```

GTK4/libadwaita is wired by `win11-theme` (step 4): it links `~/.config/gtk-4.0/assets` and generates `gtk.css`, which imports the active variant followed by the titlebar overrides from step 10. GTK4 always loads that file at user-CSS priority and never auto-loads `gtk-dark.css`, so the wrapper must import the variant matching the current mode.

### 2a. Focus border inside the GTK themes

Fluent does not ship the Windows 11 3px focus border. The `focus-border` extension (step 9) deliberately skips GTK windows, so the border must be added to Fluent's GTK CSS for **every Fluent-round variant** — Light, Dark, and their compact builds. Patching only Dark is why GTK apps lose the border in `mixed`/`light` mode, where `gtk-theme=Fluent-round-Light`.

The border color is configurable (default `#0969C8`; change it with `win11-theme border '#RRGGBB'` in step 4). A small helper, `~/.local/bin/win11-focus-border`, owns the managed CSS block in every sheet:

- reads `${XDG_CONFIG_HOME:-$HOME/.config}/win11/border-color` (one `#RGB` or `#RRGGBB` line; default `#0969C8` when absent),
- validates/normalizes a new color (`#RGB` expands to `#RRGGBB`, uppercase) and writes it atomically,
- removes the old managed block and appends a fresh one with the current color (atomic per-file rewrite, file mode preserved).

It is idempotent and self-healing: re-run it after any Fluent reinstall (`install.sh` overwrites the theme files and removes the patch), or simply run `win11-theme dark|light|mixed` (step 4), which also re-applies the persisted color. `win11-theme border COLOR` (step 4) delegates to `win11-focus-border --color COLOR`. The helper is also called by step 4, so create it here first.

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/win11-focus-border <<'WIN11_FOCUS_BORDER_EOF'
#!/usr/bin/env bash
# Manage the Win11 focus-border color for both the GTK theme CSS and the
# focus-border shell extension.
# Config: ${XDG_CONFIG_HOME:-$HOME/.config}/win11/border-color (#RGB / #RRGGBB)
# Usage:
#   win11-focus-border                    apply config (or default) to theme CSS
#   win11-focus-border --color '#7B2FF7'  validate, persist, apply
#   win11-focus-border --show             print resolved color
set -euo pipefail

DEFAULT_COLOR='#0969C8'
CONFIG_DIR="${XDG_CONFIG_HOME:-$HOME/.config}/win11"
CONFIG_FILE="$CONFIG_DIR/border-color"

usage() {
  cat >&2 <<'EOF'
Usage: win11-focus-border [--show | --color '#RRGGBB']
  (no arguments)      apply the configured color (default #0969C8) to all Fluent theme sheets
  --color '#RRGGBB'   validate, save to ~/.config/win11/border-color, and apply
  --show              print the resolved color
EOF
}

normalize_color() {
  local c="$1"
  c="${c#\#}"
  if [[ ! "$c" =~ ^([0-9a-fA-F]{3}|[0-9a-fA-F]{6})$ ]]; then
    return 1
  fi
  c="${c^^}"
  if [ "${#c}" -eq 3 ]; then
    c="${c:0:1}${c:0:1}${c:1:1}${c:1:1}${c:2:1}${c:2:1}"
  fi
  printf '#%s\n' "$c"
}

resolve_color() {
  local raw color
  if [ -e "$CONFIG_FILE" ]; then
    if [ -r "$CONFIG_FILE" ]; then
      raw="$(<"$CONFIG_FILE")"
      raw="${raw//[[:space:]]/}"
      if color="$(normalize_color "$raw")"; then
        printf '%s\n' "$color"
        return 0
      fi
      echo "win11-focus-border: invalid color in $CONFIG_FILE; using $DEFAULT_COLOR" >&2
    else
      echo "win11-focus-border: cannot read $CONFIG_FILE; using $DEFAULT_COLOR" >&2
    fi
  fi
  printf '%s\n' "$DEFAULT_COLOR"
}

write_config() {
  local color="$1" tmp
  mkdir -p "$CONFIG_DIR"
  tmp="$(mktemp "$CONFIG_DIR/.border-color.XXXXXX")"
  printf '%s\n' "$color" > "$tmp"
  chmod 644 "$tmp"
  mv -f "$tmp" "$CONFIG_FILE"
}

# Print a theme sheet with any managed focus-border block removed.
strip_managed_block() {
  awk '
    />>> win11 focus border/ { in_block = 1; next }
    /<<< win11 focus border <<</ { in_block = 0; next }
    !in_block { print }
  ' "$1"
}

append_gtk3_block() {
  cat >> "$1" <<CSS_EOF
/* >>> win11 focus border (managed by win11-focus-border) >>> */
decoration {
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1), 0 16px 18px rgba(0, 0, 0, 0.15), 0 11px 23px rgba(0, 0, 0, 0.13), 0 0 0 3px $2, 0 15px 30px transparent;
  margin: 8px;
}

.maximized decoration, .fullscreen decoration, .tiled decoration,
.tiled-top decoration, .tiled-right decoration,
.tiled-bottom decoration, .tiled-left decoration {
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1), 0 16px 18px rgba(0, 0, 0, 0.15), 0 11px 23px rgba(0, 0, 0, 0.13), 0 0 0 1px rgba(255, 255, 255, 0.12), 0 15px 30px transparent;
  margin: 8px;
}
/* <<< win11 focus border <<< */
CSS_EOF
}

append_gtk4_block() {
  cat >> "$1" <<CSS_EOF
/* >>> win11 focus border (managed by win11-focus-border) >>> */
window.csd {
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1), 0 16px 18px rgba(0, 0, 0, 0.15), 0 11px 23px rgba(0, 0, 0, 0.13), 0 0 0 3px $2, 0 0 0 50px transparent;
}
/* <<< win11 focus border <<< */
CSS_EOF
}

LEGACY_FILES=0
patch_sheet() {
  local css="$1" color="$2" dir tmp last2
  dir="$(dirname "$css")"
  tmp="$(mktemp "$dir/.win11-focus-border.XXXXXX")"
  if ! strip_managed_block "$css" > "$tmp"; then
    rm -f "$tmp"
    return 1
  fi
  if grep -qF 'Active-window accent border:' "$tmp"; then
    LEGACY_FILES=$((LEGACY_FILES + 1))
  fi
  if [ -s "$tmp" ]; then
    last2="$(tail -c 2 "$tmp" | od -An -tx1 | tr -d ' \n')"
    case "$last2" in
      *0a0a) ;;                         # already ends with a blank line
      *0a) printf '\n' >> "$tmp" ;;     # one trailing newline: add the blank line
      *) printf '\n\n' >> "$tmp" ;;     # no trailing newline: terminate + blank line
    esac
  fi
  case "$css" in
    */gtk-3.0/*) append_gtk3_block "$tmp" "$color" ;;
    */gtk-4.0/*) append_gtk4_block "$tmp" "$color" ;;
  esac
  if ! chmod --reference="$css" "$tmp"; then
    rm -f "$tmp"
    return 1
  fi
  if ! mv -f "$tmp" "$css"; then
    rm -f "$tmp"
    return 1
  fi
}

apply_color() {
  local color="$1" css
  local -a sheets=()
  shopt -s nullglob
  sheets=("$HOME"/.themes/Fluent-round*/gtk-{3.0,4.0}/gtk{,-dark}.css)
  LEGACY_FILES=0
  for css in "${sheets[@]}"; do
    [ -f "$css" ] || continue
    patch_sheet "$css" "$color"
  done
  if [ "${#sheets[@]}" -eq 0 ]; then
    echo "win11-focus-border: no Fluent-round theme sheets found under $HOME/.themes; run step 2 and re-run this helper." >&2
  fi
  if [ "$LEGACY_FILES" -gt 0 ]; then
    echo "win11-focus-border: found an old unmarked focus-border block in $LEGACY_FILES theme sheet(s); reinstall Fluent themes (step 2) to remove it." >&2
  fi
}

case "${1:-}" in
  '')
    [ "$#" -eq 0 ] || { usage; exit 1; }
    COLOR="$(resolve_color)"
    apply_color "$COLOR"
    ;;
  --show)
    [ "$#" -eq 1 ] || { usage; exit 1; }
    resolve_color
    ;;
  --color)
    [ "$#" -eq 2 ] || { usage; exit 1; }
    if ! COLOR="$(normalize_color "$2")"; then
      echo "win11-focus-border: invalid color '$2' (use #RGB or #RRGGBB)" >&2
      exit 1
    fi
    write_config "$COLOR"
    apply_color "$COLOR"
    printf '%s\n' "$COLOR"
    ;;
  *)
    usage
    exit 1
    ;;
esac
WIN11_FOCUS_BORDER_EOF
chmod +x ~/.local/bin/win11-focus-border
win11-focus-border          # first run: patch all Fluent-round sheets with the configured (or default) color
win11-focus-border --show   # prints the resolved color
```

The CSS rules are unchanged apart from the `0 0 0 3px <color>` literal, and they stay inside the theme provider so Fluent's `:backdrop`, `.maximized`, and `.tiled` cascade is preserved. The managed markers are stable and color-agnostic. If an older unmarked block (`Active-window accent border: ... (added manually)`) is found, the helper warns without deleting it — reinstall the themes from step 2 and re-run the helper.

Verify every GTK3/GTK4 Light and Dark sheet has exactly one managed block:

```bash
win11-focus-border --show
grep -cF '>>> win11 focus border' \
  ~/.themes/Fluent-round-{Light,Dark}/gtk-{3.0,4.0}/gtk{,-dark}.css
```

Each line should print `1`. To confirm the CSS matches the resolved color:

```bash
BORDER_COLOR="$(win11-focus-border --show)"
grep -cF "0 0 0 3px $BORDER_COLOR" \
  ~/.themes/Fluent-round-{Light,Dark}/gtk-{3.0,4.0}/gtk{,-dark}.css
```

Each line should print `1`. This is a theme edit: re-run `win11-focus-border` (or `win11-theme dark|light|mixed`) after step 2 rewrites the themes. Restart running GTK apps so they reload the CSS; the shell and non-GTK windows are handled by the step 9 extension, whose color updates are live.
