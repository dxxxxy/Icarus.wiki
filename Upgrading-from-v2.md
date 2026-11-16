Icarus 2 was a single Forge 1.8.9 library (`studio.dreamys:Icarus:2.x`). Icarus 3 has one artifact per version and loader. For 1.8.9 that's `studio.dreamys:icarus-forge-1.8.9:3.1.0`.

| v2 | v3 |
|---|---|
| `Icarus.init(modid, window)` with a `Window` | `Icarus.create(modid, Themes.SKEET)`. The theme creates and places the window. |
| `@IPage('v')` | `@IPage(icon = "rage")`, a built-in icon, or `@IPage(icon = "/assets/yourmodid/icon.png")`, your own image. See [Icons](Pages-and-Settings#icons). |
| `@IGroup(x = 47.5, y = 10)` | `@IGroup(column = 0, order = 0)`. The theme lays groups out. |
| `org.lwjgl.input.Keyboard.KEY_6` | `Keys.KEY_6` (same codes) |
| `NotificationManager.send(new Notification(...))` | `mod.toasts().send(...)` |
| `CallbackManager.register(...)` / events | `mod.onChange(group, "Field", callback)` |
| `Icarus.provideComponent(Custom.class, Checkbox.class)` | `mod.replaceWidget(SettingTypes.CHECKBOX, factory)` |
| `Icarus.provideTextFont(...)` and the other font methods | A custom [theme](Themes#writing-a-theme) |
| `Config.save()` | `mod.getConfigStore().save()` |
| Reflections dependency | Not needed |

Fields keep the same names and types, and v2's `double` slider fields still work. `int`, `float` and `long` sliders are new.

On first start, v2's `<game>/<modid>/config.json` and `keybind.json` are migrated into `config/<modid>/`, and the old files are renamed to `*.migrated`. Players keep their settings and keys.
