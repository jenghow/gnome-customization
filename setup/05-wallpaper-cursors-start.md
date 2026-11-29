[← Setup index](../Windows11-GNOME51-Setup.md) · Step 5 — Wallpaper, cursors, Start logo

## 5. Wallpaper, cursors, Start logo

### 5a. Bloom wallpaper

```bash
mkdir -p ~/Pictures/Wallpapers/Win11
curl -fL -o ~/Pictures/Wallpapers/Win11/bloom-light.jpg \
  'https://raw.githubusercontent.com/bartekl1/windows-ui-assets/main/Wallpapers/Windows%2011/Desktop/Windows/img0.jpg'
curl -fL -o ~/Pictures/Wallpapers/Win11/bloom-dark.jpg \
  'https://raw.githubusercontent.com/bartekl1/windows-ui-assets/main/Wallpapers/Windows%2011/Desktop/Windows/img19.jpg'
```

`img0.jpg` is the light Bloom, `img19.jpg` the dark one.

### 5b. Windows 11 cursors

```bash
rm -rf /tmp/win11-assets /tmp/win11-cursors
git clone --depth=1 --filter=blob:none --sparse \
  https://github.com/bartekl1/windows-ui-assets /tmp/win11-assets
cd /tmp/win11-assets
git sparse-checkout set 'Cursors/Windows 11'

mkdir -p /tmp/win11-cursors/out
win2xcur '/tmp/win11-assets/Cursors/Windows 11/'*.cur \
         '/tmp/win11-assets/Cursors/Windows 11/'*.ani -o /tmp/win11-cursors/out/

mkdir -p ~/.local/share/icons/Win11/cursors
cp /tmp/win11-cursors/out/* ~/.local/share/icons/Win11/cursors/
```

Create the Xcursor name links (run inside the cursor directory):

```bash
cd ~/.local/share/icons/Win11/cursors

for n in left_ptr default arrow top_left_arrow; do ln -sf aero_arrow "$n"; done
for n in wait watch; do ln -sf aero_busy "$n"; done
ln -sf aero_working progress
ln -sf lappstrt left_ptr_watch
for n in help question_arrow; do ln -sf aero_helpsel "$n"; done
for n in hand1 hand2 pointer pointing_hand; do ln -sf aero_link "$n"; done
for n in move fleur all-scroll size_all; do ln -sf aero_move "$n"; done
for n in crosshair cross tcross; do ln -sf cross_r "$n"; done
for n in text xterm vertical-text; do ln -sf beam_r "$n"; done
for n in not-allowed crossed_circle forbidden no-drop; do ln -sf aero_unavail "$n"; done
for n in up_arrow center_ptr; do ln -sf aero_up "$n"; done
for n in pencil draft; do ln -sf aero_pen "$n"; done
ln -sf aero_person person
ln -sf aero_pin pin
for n in size_ns ns-resize sb_v_double_arrow v_double_arrow row-resize top_side bottom_side; do ln -sf aero_ns "$n"; done
for n in size_we ew-resize sb_h_double_arrow h_double_arrow col-resize left_side right_side; do ln -sf aero_ew "$n"; done
for n in size_nwse nwse-resize fd_double_arrow top_left_corner bottom_right_corner; do ln -sf aero_nwse "$n"; done
for n in size_nesw nesw-resize bd_double_arrow top_right_corner bottom_left_corner; do ln -sf aero_nesw "$n"; done
for n in copy dnd-copy alias dnd-link link; do ln -sf aero_link "$n"; done
```

Do **not** create or overwrite `~/.local/share/icons/Win11/index.theme` — the icon theme owns it. Xcursor resolves `~/.local/share/icons/Win11/cursors/<name>` by name; no separate index file is needed.

### 5c. Start button logo

Download the official Windows 11 Start button logo (400×400 SVG, blue gradient tiles with transparent gaps):

```bash
mkdir -p ~/.local/share/icons
curl -fL -o ~/.local/share/icons/win11-start-button.svg \
  'https://commons.wikimedia.org/wiki/Special:FilePath/Windows_11_start_button_icon.svg'
```

The file is the blue four-pane logo from Wikimedia Commons (marked public domain there as a PD-textlogo; the Windows trademark still applies). ArcMenu uses this path in step 7b.
