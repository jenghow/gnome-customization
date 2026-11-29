[← Setup index](../Windows11-GNOME51-Setup.md) · Step 6 — Extensions

## 6. Extensions

Install and enable the EGO extensions through the shell's own D-Bus API — this installs from EGO **and** forces the running shell to rescan:

```bash
for uuid in \
  arcmenu@arcmenu.com \
  dash-to-panel@jderose9.github.com \
  notification-banner-reloaded@marcinjakubowski.github.com \
  no-overview@fthx \
  appindicatorsupport@rgcjonas.gmail.com \
  tilingshell@ferrarodomenico.com; do
  gdbus call --session --dest org.gnome.Shell --object-path /org/gnome/Shell \
    --method org.gnome.Shell.Extensions.InstallRemoteExtension "$uuid"
  gdbus call --session --dest org.gnome.Shell --object-path /org/gnome/Shell \
    --method org.gnome.Shell.Extensions.EnableExtension "$uuid"
done
```

Blur My Shell was installed as a system package in step 1 and is enabled through the list in step 7.

**Notification Banner Reloaded** declares support only for Shell 45–49; on Shell 51 it is `OUT_OF_DATE` and silently inert. Append the newer versions and force the shell to re-read the metadata:

```bash
EXT="$HOME/.local/share/gnome-shell/extensions/notification-banner-reloaded@marcinjakubowski.github.com"
python3 -I - "$EXT" <<'PY'
import json, pathlib, sys
p = pathlib.Path(sys.argv[1], 'metadata.json')
m = json.loads(p.read_text())
for v in ('50', '51'):
    if v not in m['shell-version']:
        m['shell-version'].append(v)
p.write_text(json.dumps(m, indent=4) + '\n')
PY

# Toggling version validation reloads every extension and re-reads metadata.json
gsettings set org.gnome.shell disable-extension-version-validation true
sleep 5
gsettings set org.gnome.shell disable-extension-version-validation false
```

EGO updates can overwrite the metadata bump — re-apply it after updating the extension.
