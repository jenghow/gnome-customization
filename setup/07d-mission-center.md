[← Setup index](../Windows11-GNOME51-Setup.md) · Step 7d — Mission Center

### 7d. Taskbar right-click menu — Mission Center

```bash
# mission-center comes from step 0 (optional entry)
# LLM: run this block only when <INSTALL_MISSION_CENTER> is yes
dconf write /org/gnome/shell/extensions/dash-to-panel/panel-context-menu-commands "['missioncenter']"
dconf write /org/gnome/shell/extensions/dash-to-panel/panel-context-menu-titles   "['Mission Center']"
```

The two arrays must stay the same length or the whole list is ignored. Commands must be on `$PATH` (undiscovered entries are silently hidden) and are split on spaces, so use a bare binary name. If `missioncenter` is missing, install `mission-center` from step 0.
