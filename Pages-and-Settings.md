The menu is built from your classes:

- A class marked `@IPage` is a tab.
- Each nested `@IGroup` class is a group box.
- Each static field in a group is a setting, shown as one row.

The field's value is the setting's default, and Icarus keeps the field updated, so your mod just reads it.

```java
@IPage(icon = "rage", order = 0)
public class Combat {
    @IGroup(column = 0)
    public static class KillAura {
        @IKeybind(Keys.KEY_R)
        public static boolean Enabled = true;

        @IAttach
        public static Color Enabled_color = new Color(29, 122, 215);

        @IShowIf("Enabled")
        @DropdownOptions({"Single", "Switch", "Multi"})
        public static String Mode = "Single";

        @DropdownOptions({"Head", "Chest", "Legs"})
        public static String[] Hitboxes = {"Head"};

        @SliderOptions(min = 0, max = 100, onlyInt = true, units = "%")
        public static int Hit_chance = 50;

        @FieldOptions(maxLength = 32)
        public static String Name = "Hello";

        public static Runnable Reset = () -> System.out.println("Reset pressed");

        @IKeybind(Keys.KEY_LSHIFT)
        public static Label Activation_type;

        public static final ListModel Scripts = new ListModel("a.lua", "b.lua");
    }
}
```

## Pages, sub-pages and groups

| Annotation | On | Meaning |
|---|---|---|
| `@IPage(icon, order)` | top-level class | A tab. |
| `@ISubPage(order, icon)` | class inside a page | A second row of tabs. A page has either sub-pages or groups, not both. |
| `@IGroup(column, order, pinBottom, height)` | class inside a page or sub-page | A group box. |

`@IPage` attributes:

- `order` sorts the tabs.
- `icon` is the tab's icon. Skeet shows it; fatality shows text tabs, so it ignores icons. See [Icons](#icons).

`@ISubPage`'s `icon` is the sub-tab's icon in the weapon rows of both themes.

### Icons

Every icon is an image. An `icon` is either a built-in icon of the theme, by name, or a PNG in your own mod, by absolute path:

```java
@IPage(icon = "rage")                               // built in
@IPage(icon = "/assets/yourmodid/icons/radar.png")  // from your mod's resources

@ISubPage(icon = "pistol")
@ISubPage(icon = "/assets/yourmodid/icons/deagle.png")
```

Built-in icons:

| Theme | Where | Names |
|---|---|---|
| skeet | tabs | `rage`, `antiaim`, `legit`, `visuals`, `misc`, `skins`, `players`, `config` |
| skeet | sub-tabs | `pistol`, `smg`, `rifle`, `shotgun`, `machine_gun`, `sniper` |
| fatality | sub-tabs | `auto`, `scout`, `awp`, `heavy_pistol`, `pistol`, `rifle` |

A page with the `config` icon also hosts skeet's config UI.

Your own PNGs are read from your mod's jar, whether Icarus is shaded into it or shipped beside it with Jar-in-Jar. Draw them white on a transparent background, since the theme tints them for idle, hovered and active. They're drawn at their pixel size at the theme's reference scale:

- skeet tabs: about 40x40 pixels;
- skeet sub-tabs: centred in a 90x44 cell;
- fatality sub-tabs: the image is the whole slot, so include the padding; the built-in ones are 27 pixels high.

A path that doesn't exist logs a warning and shows no icon. A sub-tab without an icon shows its label in skeet and an empty slot in fatality.

The theme places the groups. The `@IGroup` attributes are only hints:

- `column` is the preferred column. Leave it out to let the theme balance the columns.
- `order` sorts groups within a column.
- `pinBottom` keeps the group at the bottom of its column.
- `height` fixes the group's height. Otherwise groups stretch to fill the column.

Groups whose content doesn't fit scroll.

## Settings

| Field type | Widget |
|---|---|
| `boolean` | checkbox |
| `String` + `@DropdownOptions` | dropdown |
| `String[]` + `@DropdownOptions` | multi-select dropdown |
| `String` | text field (`@FieldOptions(maxLength)`, 64 by default; Ctrl+V or Cmd+V pastes) |
| `double`, `float`, `int`, `long` + `@SliderOptions` | slider |
| `java.awt.Color` | colour picker (with alpha, plus copy and paste from the right-click menu) |
| `ListModel` | list box (`new ListModel(items...)`; `.searchable(true)` adds a search box; `.height(h)`) |
| `Runnable` | button (runs when clicked; not saved) |
| `Label` | a text-only row, e.g. to hold a keybind |

`@SliderOptions`:

- `min` and `max` are required.
- `onlyInt` rounds the value to whole numbers.
- `units` is shown after the value.
- `step` is the step of the −/+ buttons and of keyboard and scroll nudging.
- `minText` and `maxText` are shown instead of the value at either end (e.g. "Off", "∞").

## Row modifiers

| Annotation | Effect |
|---|---|
| `@ILabel("Auto-accept matchmaking")` | Text to show instead of the name. Without it, the field or class name is shown with `_` as spaces. Works on pages, sub-pages, groups and settings. Saved configs keep using the Java name, so relabelling never loses values. |
| `@IShowIf("Field")` / `@IShowIf(value = "Field", not = true)` | Only shows the row while a checkbox in the same group is ticked (or unticked). Hidden rows take no space. |
| `@IAttach` | Puts a colour on the row above instead of a row of its own (a swatch next to a checkbox). |
| `@IDisabled` | Greys the row out; it can't be changed from the menu. |
| `@IWarning` | Draws the label in the theme's warning colour. |
| `@IKeybind(key, mode)` | Makes a checkbox, button or label bindable. See [Keybinds](Keybinds). |

## Reading and changing values

Read the field directly. It always holds the current value:

```java
if (Combat.KillAura.Enabled) attack(Combat.KillAura.Hit_chance);
String script = Combat.KillAura.Scripts.getSelected();
```

To change a value from code, go through its `Setting`. That way the menu updates, `onChange` callbacks fire and the config is marked unsaved:

```java
Setting<Boolean> enabled = (Setting<Boolean>) mod.getModel().find(Combat.KillAura.class, "Enabled");
enabled.set(false);
```

If you assign the field directly, the menu shows the new value, but callbacks don't fire and the change isn't saved until something else is.

A `ListModel`'s items can be changed at runtime with `setItems`, `add`, `remove` and `select`. Only the selection is saved.

Next: [Keybinds](Keybinds).
