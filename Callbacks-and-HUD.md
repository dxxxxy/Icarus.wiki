## Callbacks

```java
mod.onChange(Combat.KillAura.class, "Enabled", (Boolean enabled) -> System.out.println("KillAura: " + enabled));
mod.onChange(Misc.Settings.class, "Menu_color", (Color c) -> mod.setAccent(c.getRGB()));
```

A callback runs with the new value whenever the setting changes. That includes:

- the player changing it in the menu;
- a keybind;
- `Setting.set` from code;
- a config being loaded or reset.

A callback doesn't run when you assign the field directly.

`mod.addKeyListener(key -> ...)` sees every key pressed in game (a [`Keys`](Keybinds#key-codes) code).

## Toasts

```java
mod.toasts().send("KillAura", "Enabled");
mod.toasts().send(new Toast("KillAura", "Enabled", 100)); // stays for 100 ticks
mod.toasts().setOffsetY(20); // move the stack down, e.g. below a watermark
```

Toasts are drawn in the theme's style. They slide in at the top right, stack, and stay on top of the open menu.

## Watermark

```java
Watermark watermark = new Watermark("yourmod | v1.0", Position.TOP_LEFT);
mod.addHud(watermark);
watermark.setText("yourmod | 60 fps");
watermark.setEnabled(false);
```

A single line of text in a box drawn in the theme's style. `Position` has nine anchors, from `TOP_LEFT` to `BOTTOM_RIGHT`.

## Custom HUD elements

```java
Font font = new Font(Icarus.getAtlas(), FontFamilies.first("Verdana", "Tahoma"), java.awt.Font.PLAIN, 9);

mod.addHud(new HudElement() {
    @Override
    public void render(Canvas canvas, HudContext hud) {
        double x = hud.getWidth() - 60;
        canvas.rect(x, 40, 50, 12, 0x80000000);
        canvas.text(font, "hello", x + 4, 42, hud.getAccent());
    }

    @Override
    public void tick() { } // start of every client tick (optional)
});
```

`Canvas` draws rectangles, gradients, outlines, images and text in scaled GUI units. Everything shares the menu's texture atlas, so a HUD costs one draw call. `HudContext` gives the theme, the accent colour, the screen size and the partial tick. `mod.removeHud(element)` removes an element again.

## Hiding from recorders

Players can keep the menu, the toasts and the HUD out of recordings and streams. A "Hide from recorders" checkbox sits next to the theme selector, on the config page or in the pinned config group. Their choice is saved in `icarus.json`.

```java
mod.setHiddenFromRecorders(true);
mod.isHiddenFromRecorders();
Icarus.canHideFromRecorders(); // false where it isn't supported
```

While it's on, everything the mod draws is shown in separate windows laid over the game: the menu, the toasts, the watermark and every other HUD element. OBS, Discord, Snipping Tool and other capture can't see those windows, and to the player it looks the same as before. Display capture leaves them out, and window capture and OBS Game Capture only see the game's own window, which no longer contains them. Mouse and keyboard input work as usual.

Your own HUD elements follow the setting too. Anything drawn with `mod.addHud(...)` is hidden with the rest, so ESP boxes, indicators and the like can be kept off recordings:

```java
mod.addHud((canvas, hud) -> canvas.rect(x, y, w, h, 0x80FF0000));
```

Each mod has its own setting. Turn the checkbox off with `IcarusOptions.recorderToggle(false)`; `setHiddenFromRecorders` still works from code.

Limits:

- **Windows 10 2004 or later only.** Elsewhere the checkbox isn't shown and everything is drawn in game.
- **Not on 1.7.10.** Minecraft 1.7.10 doesn't ship JNA, which this needs.
- **Hidden things are drawn above Minecraft's own screens.** In game the HUD is under the chat, the inventory and Minecraft's toasts; while hidden, it's on top of them.
- **Minecraft's own screen background is still recorded.** The dimming, and the blur on 1.21+, show that a screen is open.
- **It costs CPU while something changes.** Hidden layers are drawn on the CPU, typically a few milliseconds per frame while the menu animates. Nothing is redrawn while it's still, and dragging the menu only moves its window.

## Menu text

```java
mod.setTitle("FATALITY");                  // header text in themes that show one (the mod id by default)
mod.setFooter("left", "center", "right");  // footer text (empty by default)
```

Next: [Themes](Themes).
