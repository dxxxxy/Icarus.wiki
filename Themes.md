| `Themes.SKEET` | `Themes.FATALITY` |
|---|---|
| ![skeet](https://raw.githubusercontent.com/DxxxxY/Icarus/main/.github/skeet.gif) | ![fatality](https://raw.githubusercontent.com/DxxxxY/Icarus/main/.github/fatality.gif) |
| Dark grey, icon tabs on the left, a multi-colour strip, two columns, config tab | Indigo and pink, text tabs in the header, three columns, a config group on every page |

Both themes recreate the skeet (gamesense) and fatality CS:GO menus. They were measured frame by frame from review footage, including:

- hinted text;
- colour pickers;
- list boxes with search;
- keybind mode menus;
- fatality's tab glitch and header pulse.

The menu fades in and out. It shrinks to fit when the screen is too small, and it's kept on screen after a resize.

## Fonts

The themes draw text with system fonts. For the menus to look like the GIFs, the fonts they were measured with have to be installed before the game starts:

| Theme | Fonts | Fallbacks |
|---|---|---|
| skeet | Verdana | DejaVu Sans, Tahoma |
| fatality | Segoe UI Semibold, Segoe UI | Tahoma, DejaVu Sans, Arial |
| fatality (numbers) | Bahnschrift | DIN, Segoe UI, Arial |

Windows 10 and 11 ship all of them. On Linux and macOS, install them, or Icarus uses the first fallback it finds and the menus won't match exactly. The built-in tab and weapon icons are images bundled with Icarus, and mods can use their own (see [Icons](Pages-and-Settings#icons)).

## Accent, scale and theme switching

```java
mod.setAccent(new Color(149, 184, 6).getRGB()); // or IcarusOptions.accent(...)
mod.setMenuScale(1.5);                         // on top of Minecraft's GUI scale
mod.setTheme(Themes.FATALITY);
```

Unless the mod turns it off with `IcarusOptions.themeSelector(false)`, players can switch themes from the config UI. Their choice is saved in `icarus.json`. The same place offers [Hide from recorders](Callbacks-and-HUD#hiding-from-recorders).

A wiring the [Example Mod](Example-Mod) uses:

- A `Color` setting drives the accent through `onChange`.
- A "DPI scale" dropdown drives `setMenuScale`.

The two themes offer different controls, for example skeet's list search and fatality's −/+ sliders. A mod that supports both can ship one page set per theme and pick it with `IcarusOptions.pagesPackage`.

## Writing a theme

A theme does all the layout and drawing; the menu only handles input and state. To write one:

1. Implement `Theme`, or extend `BaseTheme`, which has the shared "label, then control" row layout.
2. Register it:

```java
Themes.register(new MyTheme());
Icarus.create("yourmodid", Themes.byId("mytheme"));
```

`Theme` has a `layoutX` and a `paintX` method for every widget and popup, plus methods for the window, groups, the watermark and toasts. Draw with `Canvas`, and keep fonts and images in the shared `FontAtlas`, so the whole menu stays one draw call. `BaseTheme.image(icon)` turns a tab's or sub-tab's `Icon` into an image: either the mod's own PNG, or one of your theme's built-in icons from `/assets/icarus/<theme id>/<name>.png`. `SkeetStyleTheme` and `FatalityStyleTheme` are complete examples.

## Replacing a widget

To change one control without writing a whole theme, give a setting type its own widget:

```java
mod.replaceWidget(SettingTypes.CHECKBOX, (menu, setting) -> new MyCheckbox(menu, setting));
```

`MyCheckbox` extends `studio.dreamys.icarus.ui.widget.Widget`. It implements `layout` and `paint`, and overrides whichever input methods it needs: `mousePressed`, `mouseDragged`, `keyPressed`, `charTyped` and `scroll`. It reads and writes the value through `getSetting()`.

Next: [Example Mod](Example-Mod).
