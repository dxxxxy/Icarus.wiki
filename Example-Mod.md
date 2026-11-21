[testmod](https://github.com/DxxxxY/Icarus/tree/main/testmod/src/main/java/studio/dreamys/test) is a complete mod that runs on every target. It has one page set per theme (`test/skeet` and `test/fatality`). Each set recreates its menu from the reference footage, with the same tabs, groups and settings as the videos, in the same order and with the same labels and defaults.

Almost every element is there. A few couldn't be recreated because the footage never shows them:

- fatality's LEGIT tab is never opened;
- skeet's Anti-aim tab couldn't be checked against the footage;
- the bottom of skeet's Effects group is never scrolled into view.

[TestModCommon](https://github.com/DxxxxY/Icarus/blob/main/testmod/src/main/java/studio/dreamys/test/TestModCommon.java) shows the wiring:

- `pagesPackage` picks the page set.
- On skeet:
  - Delete is the menu key;
  - "Menu color" drives the accent;
  - "DPI scale" drives `setMenuScale`.
- A watermark is drawn, with the toasts below it.
- K, J and L send test toasts in game.

Each loader's entrypoint only calls `TestModCommon.init`. For example, [Forge 1.8.9](https://github.com/DxxxxY/Icarus/blob/main/platforms/forge-1.8.9/src/main/java/studio/dreamys/test/TestMod.java) and the [Fabric 1.21.1 mixin](https://github.com/DxxxxY/Icarus/blob/main/platforms/mc-1.21.1/fabric/src/testmod/java/studio/dreamys/test/mixin/MinecraftMixin.java).

## Running it

From a target's directory:

| Target | Task |
|---|---|
| Forge (all versions), NeoForge | `runClient` |
| Fabric 1.16.5 – 1.21.1 | `testmodRunClient` |
| Fabric 26.3 | `runTestmodClient` |

| Environment variable | Effect |
|---|---|
| `ICARUS_TEST_THEME=fatality` | Use the fatality theme and pages (skeet by default). |
| `ICARUS_TEST_OPEN=1` | Open the menu on the title screen, with a test toast, so a version can be checked without a world. |
| `ICARUS_TEST_HIDE=1` | Turn on "Hide from recorders". The setting is saved in the testmod's `icarus.json`. |

## Snapshots

```
./gradlew :testmod:snapshot -Pargs="<theme> <scale> <tab> <out.png>"
```

This renders a theme's menu to a PNG without starting Minecraft. The themes were compared against the footage this way.
