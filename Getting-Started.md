## Dependency

```groovy
repositories {
    maven { url "https://repo.dreamys.studio/" }
}

dependencies {
    // studio.dreamys:icarus-<loader>-<minecraft version>:<icarus version>
    implementation "studio.dreamys:icarus-fabric-1.21.1:3.1.1"
}
```

| Minecraft | Artifacts |
|---|---|
| 1.7.10, 1.8.9, 1.12.2 | `icarus-forge-<version>` |
| 1.16.5, 1.20.1 | `icarus-fabric-<version>`, `icarus-forge-<version>` |
| 1.21.1, 26.3 | `icarus-fabric-<version>`, `icarus-neoforge-<version>` |

Each jar only allows the one Minecraft version it was built for. The same jars are attached to each [GitHub release](https://github.com/DxxxxY/Icarus/releases).

How the jar ships with your mod depends on the loader:

- **Forge 1.7.10, 1.8.9 and 1.12.2:** the jar is a plain library. Shade it into your mod.
- **Fabric, Forge 1.16.5 and later, and NeoForge:** the jar is a small mod with the id `icarus`.
  - Ship it inside your mod (Jar-in-Jar), or have players install it next to your mod.
  - It doesn't need Fabric API.

## Creating the instance

Call `Icarus.create` once from your mod. It must run on the client thread, after the game window exists:

```java
IcarusMod mod = Icarus.create("yourmodid", Themes.SKEET);
```

This call does three things:

- scans your mod's own jar (or its classes, in a dev run) for `@IPage` classes, so there's nothing to register;
- loads `config/yourmodid/`;
- builds the menu.

Keep the returned `IcarusMod` if you need callbacks, toasts or runtime changes later. Several mods can use Icarus in the same game, and each gets its own menu and configs.

Where to call it on each loader:

| Loader | Where |
|---|---|
| Forge 1.7.10 / 1.8.9 / 1.12.2 | `FMLPreInitializationEvent` |
| Forge 1.16.5+ / NeoForge | `FMLClientSetupEvent`, inside `event.enqueueWork(...)` |
| Fabric | A mixin at the end of `Minecraft`'s constructor. Fabric's client entrypoint runs before the window exists. |

Fabric example:

```java
@Mixin(Minecraft.class) // MinecraftClient in Yarn mappings
public class MinecraftMixin {
    @Inject(method = "<init>", at = @At("TAIL"))
    private void yourmod$initIcarus(CallbackInfo ci) {
        YourMod.icarus = Icarus.create("yourmodid", Themes.SKEET);
    }
}
```

NeoForge example:

```java
@Mod(value = "yourmodid", dist = Dist.CLIENT)
public class YourMod {
    public YourMod(IEventBus modBus) {
        modBus.addListener((FMLClientSetupEvent e) -> e.enqueueWork(() -> icarus = Icarus.create("yourmodid", Themes.SKEET)));
    }
}
```

## Options

```java
IcarusMod mod = Icarus.create("yourmodid", Themes.FATALITY, IcarusOptions.builder()
        .menuKey(Keys.KEY_INSERT)        // Right Shift by default
        .accent(new Color(212, 6, 90))   // the theme's own accent by default
        .menuScale(1.25)                 // menu size on top of Minecraft's GUI scale
        .configUi(false)                 // a single auto-saved config, see Configs
        .themeSelector(false)            // players may switch themes by default
        .recorderToggle(false)           // players may hide the menu from recorders by default
        .pagesPackage("com.example.mod.menu")); // only scan this package for @IPage
```

`pagesPackage` is useful when a mod ships one page set per theme, as the [Example Mod](Example-Mod) does.

Next: [Pages and Settings](Pages-and-Settings).
