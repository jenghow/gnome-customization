[← Setup index](../Windows11-GNOME51-Setup.md) · Step 8a — Build the scaled CJK fonts

## 8. CJK fonts — regional fallback and +15% size (optional)

**LLM: run this section only when `<CJK_LANGUAGES>` is not `none`.** Use the languages and priority order collected in preflight P2. If the user does not need CJK UI text, skip to step 9.

SF Pro Text has no CJK glyphs. Without a config, fontconfig's automatic fallback can pick a wrong-region CJK font. This step pins the preferred Windows UI font for each selected language and makes CJK glyphs 15% larger than Latin. The enlargement is done by scaling the font files: fontconfig/Pango apply one size per text run, and per-family `size`/`matrix` edits are silently ignored by GTK apps, so a setting cannot do it.

The fallback requires the matching Microsoft fonts — Microsoft YaHei UI (zh-Hans), JhengHei UI (zh-Hant), Yu Gothic UI (ja), Malgun Gothic (ko) — installed by the ISO font route in step 1. Missing fonts are skipped. The Apple font package does not include them; with `<FONT_ROUTE>=aur`, use the ISO route or skip this section.

### 8a. Build the scaled CJK fonts

Builds user-local `Microsoft YaHei UI Scaled`, `Microsoft JhengHei UI Scaled`, and `Malgun Gothic Scaled` families (Regular/Bold/Light, or Semilight for Malgun) into `~/.local/share/fonts/microsoft/scaled`; the originals stay untouched. `SCALE = 1.15` at the top of the script is the tuning knob. The `JOBS` list covers zh-Hans (YaHei), zh-Hant (JhengHei), and ko (Malgun); Yu Gothic (ja) is not scaled. Keep only the jobs for the user's selected languages, or leave the list intact — unreferenced families are harmless. To scale Yu Gothic, add its `Yu Gothic UI` faces to `JOBS` (pick the `Yu Gothic UI` face, not the plain `Yu Gothic` one).

```bash
mkdir -p ~/.local/share/win11-fontscale
cat > ~/.local/share/win11-fontscale/build_scaled_cjk.py <<'PY'
#!/usr/bin/env python3
"""Build +15% scaled derivatives of the Windows CJK UI fonts.

Technique: scale_upem() multiplies every outline/metric (and unitsPerEm) by
factor f; resetting head.unitsPerEm back to the original value leaves the
font with f-times larger design data at the same nominal point size.
Family/style names are renamed so the originals stay untouched.
Missing source fonts are skipped.
"""
import os

from fontTools.ttLib import TTFont
from fontTools.ttLib.scaleUpem import scale_upem
from fontTools.misc.fixedTools import otRound

SRC = os.path.expanduser('~/.local/share/fonts/microsoft')
OUT = os.path.join(SRC, 'scaled')
SCALE = 1.15
SUFFIX = ' Scaled'
PS_SUFFIX = 'Scaled'

# (source file, face index, sanity substring of family name, output file)
JOBS = [
    ('msyh.ttc',   1, 'YaHei UI',   'MicrosoftYaHeiUIScaled-Regular.ttf'),
    ('msyhbd.ttc', 1, 'YaHei UI',   'MicrosoftYaHeiUIScaled-Bold.ttf'),
    ('msyhl.ttc',  1, 'YaHei UI',   'MicrosoftYaHeiUIScaled-Light.ttf'),
    ('msjh.ttc',   1, 'JhengHei UI', 'MicrosoftJhengHeiUIScaled-Regular.ttf'),
    ('msjhbd.ttc', 1, 'JhengHei UI', 'MicrosoftJhengHeiUIScaled-Bold.ttf'),
    ('msjhl.ttc',  1, 'JhengHei UI', 'MicrosoftJhengHeiUIScaled-Light.ttf'),
    ('malgun.ttf',   0, 'Malgun Gothic', 'MalgunGothicScaled-Regular.ttf'),
    ('malgunbd.ttf', 0, 'Malgun Gothic', 'MalgunGothicScaled-Bold.ttf'),
    ('malgunsl.ttf', 0, 'Malgun Gothic', 'MalgunGothicScaled-Semilight.ttf'),
]

DROP_TABLES = ('DSIG', 'hdmx', 'LTSH', 'VDMX')


def rename(font):
    nt = font['name']
    updates = []
    for rec in nt.names:
        if rec.nameID not in (1, 3, 4, 6, 16, 18, 21):
            continue
        try:
            s = rec.toUnicode()
        except Exception:
            continue
        if not s:
            continue
        suffix = PS_SUFFIX if rec.nameID == 6 else SUFFIX
        updates.append((s + suffix, rec.nameID, rec.platformID,
                        rec.platEncID, rec.langID))
    for args in updates:
        nt.setName(*args)
    return len(updates)


def main():
    os.makedirs(OUT, exist_ok=True)
    for src, idx, want, outname in JOBS:
        path = os.path.join(SRC, src)
        if not os.path.exists(path):
            print(f'skip {src}: not installed')
            continue
        try:
            font = TTFont(path, fontNumber=idx)
        except Exception as e:
            print(f'skip {src}[{idx}]: {e}')
            continue
        fam = font['name'].getDebugName(1) or ''
        if want not in fam:
            print(f'skip {src}[{idx}]: unexpected family {fam!r}')
            font.close()
            continue
        upem = font['head'].unitsPerEm
        target = otRound(upem * SCALE)
        factor = target / upem
        scale_upem(font, target)
        font['head'].unitsPerEm = upem          # enlarge at same point size

        dropped = [t for t in DROP_TABLES if t in font]
        for t in dropped:
            del font[t]
        n_names = rename(font)

        out = os.path.join(OUT, outname)
        font.save(out)
        font.close()
        print(f'{src}[{idx}] {fam!r} upem={upem} scale={factor:.6f} '
              f'dropped={dropped} renamed={n_names} -> {outname} '
              f'({os.path.getsize(out)//1024} KiB)')


if __name__ == '__main__':
    main()
PY
python3 -I ~/.local/share/win11-fontscale/build_scaled_cjk.py
fc-cache -f ~/.local/share/fonts/microsoft/scaled/
```
