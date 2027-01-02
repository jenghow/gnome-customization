[← Setup index](../Windows11-GNOME51-Setup.md) · Step 8b — Fallback and sizing config

### 8b. Fallback and sizing config

**Emoji must use Apple Color Emoji.** Keep the final rule block in the XML below (`lang=und-zsye` → `Apple Color Emoji`): without it, fontconfig's stock `/etc/fonts/conf.d/45-generic.conf` ranks `Noto Color Emoji` first for the generic `emoji` family and GNOME/GTK apps render Noto's emoji instead of the Apple set that matches the Windows 11 look. Step 0a already installs the same rule as a `~/.config/fontconfig/conf.d/` drop-in for hosts that skip this optional step; the copy in `fonts.conf` is what the Flatpak per-app copies below carry into sandboxes. Do not drop it when rewriting the file.

Write `~/.config/fontconfig/fonts.conf`. The `<test name="family">` must match `<UI_FONT_FAMILY>` exactly. Build the baseline family list in `<CJK_LANGUAGES>` order (highest priority first) using this mapping, and keep only the selected languages:

| Language tag | Scaled family (preferred) | Original fallback |
|---|---|---|
| `zh-cn` | `Microsoft YaHei UI Scaled` | `Microsoft YaHei UI` |
| `zh-tw`, `zh-hk` | `Microsoft JhengHei UI Scaled` | `Microsoft JhengHei UI` |
| `ja` | — (not scaled by 8a) | `Yu Gothic UI` |
| `ko` | `Malgun Gothic Scaled` | `Malgun Gothic` |

The XML below is a valid example with all four languages in tag order; **replace the baseline list with the user's priority order and delete the per-language blocks for languages they did not select**. For `zh-hk`, duplicate the `zh-tw` block and change the tag.

The three browser/app fallback blocks handle apps that never request `<UI_FONT_FAMILY>` — browsers ask fontconfig for generic families (`sans-serif`, `system-ui`, `Segoe UI`, …) and pass the page or app language, usually `en`. Without them, fontconfig serves Han text from MS Gothic (Japanese) for characters shared with JIS and from the unscaled Microsoft YaHei for simplified-only characters, so one Chinese line renders at two sizes (visible on Facebook). The `serif` and `monospace` blocks add their own strong Latin guard, and the final CJK block adds `Noto Sans` plus the scaled CJK stack to every other pattern; the guard families keep Latin text on its normal font. **Copy the same ordered CJK family list into that block, keep only the selected languages, and keep the three blocks in this order** — each family-specific guard must precede `Noto Sans`. Language-tagged runs still win through the per-language blocks above. `noto-fonts` (Noto Sans/Serif/Mono) is a CachyOS default. The last block in the file, after the CJK fallback block, is the Apple emoji preference from step 0a — keep it unchanged.

```xml
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
<fontconfig>
  <!-- Baseline for un-tagged CJK text. Order = most preferred first.
       Example order only: rebuild this list in <CJK_LANGUAGES> order.
       The * Scaled families are tried first; originals remain as fallback. -->
  <match target="pattern">
    <test name="family"><string><UI_FONT_FAMILY></string></test>
    <edit name="family" mode="append" binding="strong">
      <string>Yu Gothic UI</string>                   <!-- ja -->
      <string>Malgun Gothic Scaled</string>           <!-- ko, +15% -->
      <string>Malgun Gothic</string>
      <string>Microsoft YaHei UI Scaled</string>      <!-- zh-cn, +15% -->
      <string>Microsoft YaHei UI</string>
      <string>Microsoft JhengHei UI Scaled</string>   <!-- zh-tw / zh-hk, +15% -->
      <string>Microsoft JhengHei UI</string>
    </edit>
  </match>

  <!-- Per-language overrides for apps that tag text language.
       Keep only the blocks for <CJK_LANGUAGES>. -->
  <match target="pattern">
    <test name="lang"><string>zh-cn</string></test>
    <edit name="family" mode="prepend" binding="strong"><string>Microsoft YaHei UI Scaled</string></edit>
  </match>
  <match target="pattern">
    <test name="lang"><string>zh-tw</string></test>
    <edit name="family" mode="prepend" binding="strong"><string>Microsoft JhengHei UI Scaled</string></edit>
  </match>
  <match target="pattern">
    <test name="lang"><string>ja</string></test>
    <edit name="family" mode="prepend" binding="strong"><string>Yu Gothic UI</string></edit>
  </match>
  <match target="pattern">
    <test name="lang"><string>ko</string></test>
    <edit name="family" mode="prepend" binding="strong"><string>Malgun Gothic Scaled</string></edit>
  </match>

  <!-- Browser/app fallback for patterns that never request the UI font.
       Pages ask fontconfig for generic families with the page/app
       language, so the rule above does not fire. Strong Latin guards
       keep Latin unchanged; the final block appends the scaled stack
       so every Han character uses a Scaled family. Keep this order:
       a family-specific guard must precede Noto Sans. -->
  <match target="pattern">
    <test name="family"><string>serif</string></test>
    <edit name="family" mode="append" binding="strong">
      <string>Noto Serif</string>
    </edit>
  </match>
  <match target="pattern">
    <test name="family"><string>monospace</string></test>
    <edit name="family" mode="append" binding="strong">
      <string>Noto Sans Mono</string>
    </edit>
  </match>
  <match target="pattern">
    <edit name="family" mode="append" binding="strong">
      <string>Noto Sans</string>
      <string>Yu Gothic UI</string>                   <!-- ja -->
      <string>Malgun Gothic Scaled</string>           <!-- ko, +15% -->
      <string>Malgun Gothic</string>
      <string>Microsoft YaHei UI Scaled</string>      <!-- zh-cn, +15% -->
      <string>Microsoft YaHei UI</string>
      <string>Microsoft JhengHei UI Scaled</string>   <!-- zh-tw / zh-hk, +15% -->
      <string>Microsoft JhengHei UI</string>
    </edit>
  </match>

  <!-- Emoji must use Apple Color Emoji (macos-sequoia-fonts), not the stock
       Noto Color Emoji that 45-generic.conf ranks first for the generic
       "emoji" family. Same rule as step 0a's drop-in; kept here so Flatpak
       copies of this file carry it into the sandbox. Emoji patterns carry
       lang=und-zsye. -->
  <match target="pattern">
    <test name="lang"><string>und-zsye</string></test>
    <edit name="family" mode="prepend" binding="strong">
      <string>Apple Color Emoji</string>
    </edit>
  </match>
</fontconfig>
```

Verify:

```bash
fc-match '<UI_FONT_FAMILY>'                            # UI font for Latin
fc-match 'emoji'                                       # Apple Color Emoji — not Noto Color Emoji
fc-match -s '<UI_FONT_FAMILY>:charset=4e2d' | head -3  # selected zh family first, if selected
fc-match -s '<UI_FONT_FAMILY>:charset=d55c' | head -3  # Malgun Gothic Scaled first, if selected
fc-match 'sans-serif:lang=en:charset=4e2d'             # first configured CJK family, not MS Gothic (browser fallback)
fc-match 'sans-serif:lang=en:charset=41'               # Noto Sans — Latin guard keeps generic text unchanged
```

Only run the charset checks for languages in `<CJK_LANGUAGES>`; `4e2d` is 中 (Chinese) and `d55c` is 한 (Korean). The last two checks use `lang=en` because that is what browsers pass to fontconfig for ordinary pages: the first must return the first family of the configured CJK stack (a `… Scaled` family when Chinese or Korean leads; `Yu Gothic UI` when Japanese leads), never `MS Gothic` or unscaled `Microsoft YaHei`; the second must keep a Latin font (`Noto Sans` in this example). The `fc-match 'emoji'` check must print an `Apple Color Emoji` family; if it prints `Noto Color Emoji`, the emoji block was dropped from `fonts.conf` and step 0a's drop-in is missing.

#### Flatpak / Flathub apps

Flatpak sandboxes do not read `~/.config/fontconfig/fonts.conf`: fontconfig uses the app's own `$XDG_CONFIG_HOME` (`~/.var/app/<app-id>/config/fontconfig/`), and the host `~/.config` directory is invisible inside the sandbox. So the rules above (including the `<UI_FONT_FAMILY>` anchor and the Apple emoji block) apply only to non-Flatpak apps. Two separate things are needed:

1. **Shared font cache — required, sudo:** apply step 0a.1. Without it, Flatpak font matching can collapse to Apple's hidden Hiragino face (see troubleshooting). It fixes every current and future Flathub app at once.
2. **These rules inside a Flatpak app — optional:** copy the resolved config (CJK rules and the Apple emoji preference) into the app's config directory and restart it. Use a copy, not a symlink, because the host `~/.config` path does not exist in the sandbox:

```bash
# one app
mkdir -p ~/.var/app/<app-id>/config/fontconfig
cp ~/.config/fontconfig/fonts.conf ~/.var/app/<app-id>/config/fontconfig/fonts.conf

# or every installed Flatpak app
for d in ~/.var/app/*/config; do
  [ -d "$d" ] || continue
  mkdir -p "$d/fontconfig"
  cp ~/.config/fontconfig/fonts.conf "$d/fontconfig/fonts.conf"
done
```

Re-copy after editing the host file, and re-run the loop after installing a new Flatpak app — otherwise that app uses the runtime's default fontconfig. If an app already has a `fonts.conf` there (for example an older per-app workaround for the Hiragino problem), replace it with this copy; with step 0a.1 in place that workaround is unnecessary. Verify inside the sandbox (replace `<app-id>` with an installed app; skip if its runtime has no shell or `fc-match`):

```bash
flatpak run --command=sh <app-id> -c 'fc-match "emoji" && fc-match "sans-serif:lang=en:charset=4e2d"'
```

It must return an `Apple Color Emoji` family, then the first family of the configured CJK stack, matching the host checks above. Restart the app after copying.

Restart GTK/Chromium apps afterwards — they cache fonts and fontconfig state at startup. Fully restart browsers (`chrome://restart`, or quit and relaunch) so they re-read fontconfig, and log out/in for GNOME Shell. The Apple emoji rule also takes effect only after the app restarts; Firefox cannot render Apple Color Emoji on Linux and keeps Noto Color Emoji (see step 0a). No `fc-cache -f` is needed for a config-only edit (8a already cached the new files). The design is exactly +15%; pixel snapping may round the rendered ink by a pixel depending on the display, so the visible gain is largest at larger sizes. Mixed Latin/CJK lines keep the Latin font's line height. If the UI font changes, update `<UI_FONT_FAMILY>` in both the `font-name` settings and the `<test name="family">` string.
