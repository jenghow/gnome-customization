[← Setup index](../Windows11-GNOME51-Setup.md) · Step 1 — AUR packages and fonts

## 1. AUR packages and fonts

Install the repository packages from step 0 and the step 0a UI font first, then the remaining AUR packages. **LLM: ask the user to run the AUR command themselves; `paru` may prompt for their password.**

```bash
paru -S --needed win2xcur gtk-engine-murrine \
  gnome-shell-extension-blur-my-shell
fc-cache -f
```

- `win2xcur` converts the Windows cursors in step 5b; `gtk-engine-murrine` is only needed for GTK2 apps; `gnome-shell-extension-blur-my-shell` provides the mica blur. The SF Pro UI font comes from step 0a.
- Use the exact family name `fc-match` prints as `<UI_FONT_FAMILY>` in every font setting (steps 7a and 8b).

**Alternative — extract the full font set from a Windows 11 ISO** (use when `<FONT_ROUTE>` is `iso`; installs the complete Microsoft family, including the CJK UI fonts used in step 8; the SF Pro UI font from step 0a is still required):

```bash
ISO='<WINDOWS_ISO_PATH>'
WORK=~/msfonts-work
mkdir -p "$WORK"
7z x "$ISO" sources/install.wim -o"$WORK" -y
7z x "$WORK/sources/install.wim" Windows/Fonts -o"$WORK/extracted" -y
install -d ~/.local/share/fonts/microsoft
cp -n "$WORK/extracted/Windows/Fonts/"*.ttf "$WORK/extracted/Windows/Fonts/"*.ttc \
  ~/.local/share/fonts/microsoft/
fc-cache -f ~/.local/share/fonts/microsoft/
fc-match 'Microsoft YaHei UI'    # extracted CJK family is available
```

Extracting `install.wim` takes several minutes; the fonts land user-local with no sudo. Before running the block, verify the ISO is readable with `test -r '<WINDOWS_ISO_PATH>'`. If the ISO contains `sources/install.esd` instead of `sources/install.wim`, substitute that filename in both `7z` commands.
