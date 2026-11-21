Icarus is a GUI and config library for Minecraft mods. You write your settings as annotated static fields. Icarus then builds the menu, saves configs and handles keybinds, with a skeet or fatality look. The same mod code runs on every supported Minecraft version and loader.

This wiki covers Icarus 3. For a short overview, the supported versions and the Maven coordinates, see the [README](https://github.com/DxxxxY/Icarus#readme).

## Pages

1. [Getting Started](Getting-Started): add the dependency and call `Icarus.create` from your mod.
2. [Pages and Settings](Pages-and-Settings): the annotations that build the menu, and how to read and change values.
3. [Keybinds](Keybinds): bindable settings, keybind modes and `Keys`.
4. [Configs](Configs): where settings are saved, the config UI, and auto-save.
5. [Callbacks and HUD](Callbacks-and-HUD): `onChange`, key listeners, toasts, the watermark, custom HUD elements, and hiding all of it from recorders.
6. [Themes](Themes): the two built-in themes, their fonts, the accent and scale, and writing your own theme or widgets.
7. [Example Mod](Example-Mod): the testmod and its dev-client switches.
8. [Building](Building): building Icarus, the project layout, and releases.
9. [Upgrading from v2](Upgrading-from-v2): moving a mod from Icarus 2.

## A whole mod in one page

```java
@IPage(icon = "rage")
public class Combat {
    @IGroup(column = 0)
    public static class KillAura {
        @IKeybind(Keys.KEY_R)
        public static boolean Enabled = false;

        @SliderOptions(min = 1, max = 6, units = "m")
        public static double Range = 3.5;
    }
}
```

```java
IcarusMod mod = Icarus.create("yourmodid", Themes.SKEET); // once the game window exists
// ...anywhere in your mod:
if (Combat.KillAura.Enabled) attack(Combat.KillAura.Range);
```

Right Shift opens the menu. Pressing R toggles KillAura. Settings are saved to `config/yourmodid/`.
