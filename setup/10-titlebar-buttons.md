[← Setup index](../Windows11-GNOME51-Setup.md) · Step 10 — Titlebar buttons

## 10. Windows 11 titlebar — buttons and height

Button order is already right (`:minimize,maximize,close`); this step changes shape, colour and caption-bar height. Fluent's `round` tweak draws 26px circular buttons in a 44px headerbar; Windows 11 uses a 32px caption bar with flat, full-height 46×32 controls flush to the right edge, a subtle overlay hover, and `#C42B1C` for close. Step 10a switches the height; step 10 covers the button styling.

Coverage: GTK3 CSD and GTK4/libadwaita CSD only. Server-side-decorated windows (most Qt/xterm) are unthemeable because Mutter 51 no longer reads metacity themes. Chrome, Electron/VS Code, and Firefox draw their own titlebars and ignore GTK CSS.

Create the override files:

```bash
mkdir -p ~/.config/win11
```

`~/.config/win11/titlebuttons-gtk4.css`:

```css
/* Windows 11 titlebar buttons — GTK4 / libadwaita.
 * Imported by ~/.config/gtk-4.0/gtk.css AFTER the Fluent theme CSS, in the
 * same user provider. GTK CSS has no !important, so these selectors mirror
 * Fluent's windowcontrols selectors and use .image-button/state classes to
 * match specificity. alpha(currentColor, …) adapts to dark and light. */

headerbar windowcontrols:not(.empty) {
  border-spacing: 0;
  margin: 0;
}
headerbar windowcontrols:not(.empty).start:dir(ltr),
headerbar windowcontrols:not(.empty).end:dir(ltr),
headerbar windowcontrols:not(.empty).start:dir(rtl),
headerbar windowcontrols:not(.empty).end:dir(rtl) {
  margin: 0;
}

headerbar windowcontrols > button:not(.suggested-action):not(.destructive-action) {
  min-width: 46px;
  min-height: 44px;
  margin: 0;
  padding: 0;
  border: none;
  border-radius: 0;
  box-shadow: none;
  background-color: transparent;
  background-image: none;
}

/* libadwaita paints a circular tint behind each glyph by default */
headerbar windowcontrols > button:not(.suggested-action):not(.destructive-action) > image {
  background-color: transparent;
  border-radius: 0;
  padding: 0;
  margin: 0;
}

headerbar windowcontrols > button.image-button:hover:not(.suggested-action):not(.destructive-action) {
  background-color: alpha(currentColor, 0.06);
}

headerbar windowcontrols > button.image-button:active:not(.suggested-action):not(.destructive-action) {
  background-color: alpha(currentColor, 0.10);
}

/* Windows 11 close: #C42B1C hover / #B22A1E pressed, white glyph */
headerbar windowcontrols > button.image-button.close:hover:not(.suggested-action):not(.destructive-action),
headerbar windowcontrols > button.image-button.close:backdrop:hover:not(.suggested-action):not(.destructive-action) {
  background-color: #C42B1C;
  color: #ffffff;
}

headerbar windowcontrols > button.image-button.close:active:not(.suggested-action):not(.destructive-action) {
  background-color: #B22A1E;
  color: #ffffff;
}

/* Follow the 8px CSD window corner on the close button */
headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action) {
  border-top-right-radius: 8px;
}
headerbar windowcontrols > button.image-button.close:dir(rtl):not(.suggested-action):not(.destructive-action) {
  border-top-right-radius: 0;
  border-top-left-radius: 8px;
}

/* Maximized / tiled / fullscreen windows have square corners */
.maximized headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action),
.fullscreen headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action),
.tiled headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action),
.tiled-top headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action),
.tiled-right headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action),
.tiled-bottom headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action),
.tiled-left headerbar windowcontrols > button.image-button.close:not(.suggested-action):not(.destructive-action) {
  border-top-right-radius: 0;
  border-top-left-radius: 0;
}

/* Dialogs and file choosers use a 32px default-decoration headerbar */
headerbar.default-decoration windowcontrols > button:not(.suggested-action):not(.destructive-action) {
  min-height: 32px;
  min-width: 46px;
}
headerbar.default-decoration windowcontrols > button:not(.suggested-action):not(.destructive-action) > image {
  padding: 0;
}
```

`~/.config/win11/titlebuttons-gtk3.css`:

```css
/* Windows 11 titlebar buttons — GTK3 CSD headerbars.
 * Loaded from ~/.config/gtk-3.0/gtk.css; as the only rule set in the GTK3
 * user provider, provider priority beats Fluent's circular 26px buttons. */

headerbar {
  padding-right: 0;
}

headerbar button.titlebutton,
.titlebar button.titlebutton {
  min-width: 46px;
  min-height: 44px;
  margin: 0;
  padding: 0;
  border: none;
  border-radius: 0;
  box-shadow: none;
  background-color: transparent;
  background-image: none;
}

headerbar button.titlebutton:hover,
.titlebar button.titlebutton:hover {
  background-color: alpha(currentColor, 0.06);
}

headerbar button.titlebutton:active,
.titlebar button.titlebutton:active {
  background-color: alpha(currentColor, 0.10);
}

/* Windows 11 close: #C42B1C hover / #B22A1E pressed, white glyph */
headerbar button.titlebutton.close:hover,
headerbar button.titlebutton.close:backdrop:hover,
.titlebar button.titlebutton.close:hover {
  background-color: #C42B1C;
  color: #ffffff;
}

headerbar button.titlebutton.close:active,
.titlebar button.titlebutton.close:active {
  background-color: #B22A1E;
  color: #ffffff;
}

/* Follow the 8px CSD window corner on the close button */
headerbar button.titlebutton.close {
  border-top-right-radius: 8px;
}
headerbar button.titlebutton.close:dir(rtl) {
  border-top-right-radius: 0;
  border-top-left-radius: 8px;
}

/* Maximized / tiled / fullscreen windows have square corners */
.maximized headerbar button.titlebutton.close,
.fullscreen headerbar button.titlebutton.close,
.tiled headerbar button.titlebutton.close,
.tiled-top headerbar button.titlebutton.close,
.tiled-right headerbar button.titlebutton.close,
.tiled-bottom headerbar button.titlebutton.close,
.tiled-left headerbar button.titlebutton.close {
  border-top-right-radius: 0;
  border-top-left-radius: 0;
}

/* Dialogs and file choosers use a 32px default-decoration headerbar */
headerbar.default-decoration button.titlebutton {
  min-height: 32px;
}
```

Wire them up:

```bash
# GTK3 user CSS import
printf '@import url("file://%s/.config/win11/titlebuttons-gtk3.css");\n' "$HOME" \
  > ~/.config/gtk-3.0/gtk.css

# GTK4: regenerate the wrapper so it imports the overrides after the theme
win11-theme <THEME_MODE>    # dark | light | mixed
```

The generated GTK4 wrapper should look like this when `<THEME_MODE>` is `dark` (light and mixed import `Fluent-round-Light`):

```css
/* Generated by win11-theme — edit files under ~/.config/win11 instead */
@import url("file:///home/<you>/.themes/Fluent-round-Dark/gtk-4.0/gtk.css");
@import url("file:///home/<you>/.config/win11/titlebuttons-gtk4.css");
@import url("file:///home/<you>/.config/win11/titlebar-size-gtk4.css");  /* after step 10a */
```

Verify both sheets parse (no errors printed):

```bash
python3 -I - <<'PY'
import gi, os
gi.require_version('Gtk', '4.0')
from gi.repository import Gtk
for path in ('~/.config/gtk-3.0/gtk.css', '~/.config/gtk-4.0/gtk.css'):
    p, errs = Gtk.CssProvider(), []
    p.connect('parsing-error', lambda pr, sec, e, errs=errs: errs.append(e.message))
    p.load_from_path(os.path.expanduser(path))
    print(path, 'OK' if not errs else errs)
PY
```

Restart GTK apps afterwards (they cache CSS at startup). No per-mode CSS is needed — `alpha(currentColor, …)` adapts to the headerbar foreground. With Fluent's default 44px headerbar the buttons are 44px tall; step 10a switches the bar and these buttons to the Windows 11 32px caption bar (46×32), which is the setup this guide uses. `default-decoration` dialogs stay 32px either way.
