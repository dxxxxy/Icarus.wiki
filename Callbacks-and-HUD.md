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

## Menu text

```java
mod.setTitle("FATALITY");                  // header text in themes that show one (the mod id by default)
mod.setFooter("left", "center", "right");  // footer text (empty by default)
```

Next: [Themes](Themes).
