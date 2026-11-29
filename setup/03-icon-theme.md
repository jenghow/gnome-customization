[← Setup index](../Windows11-GNOME51-Setup.md) · Step 3 — Icon theme

## 3. Icon theme

```bash
rm -rf /tmp/win11-icon-build
git clone --depth=1 https://github.com/yeyushengfan258/Win11-icon-theme.git /tmp/win11-icon-build
cd /tmp/win11-icon-build && ./install.sh
```

Installs user-local to `~/.local/share/icons` as `Win11` (light) and `Win11-dark` (dark). Both must stay: `Win11-dark` symlinks into `Win11`. The repository name is case-sensitive (`Win11-icon-theme`).
