Settings and keybinds are saved in `config/<modid>/`:

```
config/<modid>/
  icarus.json        menu state: theme, window position, open tab, active config
  configs/<name>.json  one file per named config
```

Only setting and keybind values are saved, keyed by the Java class and field names. A config written by an older version of your mod still loads after you add, remove or relabel settings.

## Config UI (default)

The menu has a config UI, placed by the theme:

- **Skeet:** a "Config" tab.
  - Lists the configs, with a name field.
  - Buttons: load, save, delete, reset, import from clipboard and export to clipboard.
  - It's merged into your own page if a page uses `icon = "config"`.
- **Fatality:** a "Config" group at the bottom of every page, with a slot dropdown and load and save.

While the config UI is on:

- **Saving:** changes are only written when the player presses Save, and the theme shows when there are unsaved changes.
- **Loading:** loading a config that was never saved resets everything to the defaults.

## Auto-save

```java
Icarus.create("yourmodid", theme, IcarusOptions.builder().configUi(false));
```

This removes the config UI. A single config is written after each change: at the end of a drag, when a field loses focus, after a toggle or when the menu closes. Changes made by keybinds are written within a tick.

## From code

```java
ConfigStore store = mod.getConfigStore();
store.save();                 // write the active config
store.saveAs("legit");        // write it under a new name and switch to it
store.load("rage");           // load another config
store.listProfiles();         // saved config names
store.resetToDefaults();
String json = store.exportCurrent();
store.importJson(json);
```

## Icarus v2 configs

On first start, Icarus v2's `<game>/<modid>/config.json` and `keybind.json` are migrated into the new folder, and the old files are renamed to `*.migrated`.

Next: [Callbacks and HUD](Callbacks-and-HUD).
