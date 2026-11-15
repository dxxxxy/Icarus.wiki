`@IKeybind` makes a row bindable. A key label is drawn on the row, and players can change both the key and its mode in the menu.

```java
@IKeybind(Keys.KEY_R)                                   // checkbox: the key flips it
public static boolean Enabled = false;

@IKeybind(value = Keys.KEY_C, mode = KeybindMode.ON_HOTKEY) // ticked only while C is held
public static boolean Zoom = false;

@IKeybind(Keys.KEY_6)                                   // button: the key runs it
public static Runnable Panic = () -> disableEverything();

@IKeybind(Keys.KEY_LSHIFT)                              // label: a key the mod checks itself
public static Label Activation_type;

@IKeybind(Keys.KEY_NONE)                                // bindable, but unbound by default
public static boolean Bhop = false;
```

## Modes

| Mode | A bound checkbox is... |
|---|---|
| `TOGGLE` (default) | flipped by each press |
| `ON_HOTKEY` | ticked while the key is held |
| `OFF_HOTKEY` | unticked while the key is held |
| `ALWAYS_ON` | always ticked; the key is ignored |

Buttons run on each press, whatever the mode.

For labels (and any other non-checkbox row), the mode only decides what `isKeybindActive` returns:

```java
if (mod.isKeybindActive(Combat.KillAura.class, "Activation_type")) {
    // held, toggled on, or always on, depending on the mode the player picked
}
```

For a checkbox, `isKeybindActive` returns the checkbox's value. A setting without a key counts as active.

## In the menu

- **Rebinding:**
  - Left-click a key label, then press a key or mouse button.
  - Escape cancels the change, and Backspace or Delete clears the key.
  - The menu key can't be bound.
- **Changing the mode:** right-click a key label to pick its mode.

Keys and modes are saved with the config.

Bound keys only fire in game, while no screen is open. The menu key opens the menu, and pressing it again (or Escape) closes it. While a text field has focus, the menu key types instead.

## Key codes

Use `studio.dreamys.icarus.input.Keys` on every version:

- The codes are LWJGL 2's `Keyboard` codes, so v2 values keep working.
- Newer versions translate their GLFW (1.13–1.21) and SDL (26.x) codes to them.
- Mouse buttons are `Keys.MOUSE_1` to `MOUSE_5`.
- `Keys.getKeyName(code)` gives a key's display name.

`mod.addKeyListener(key -> ...)` sees every key pressed in game, bound or not. `mod.getKeybinds()` reads and changes bindings from code.

Next: [Configs](Configs).
