Gradle needs JDK 17 or newer to run. It downloads the JDKs each target needs (8, 17, 21 and 25) through toolchains.

```
./gradlew build
```

This builds and tests every target. Jars end up in `platforms/<target>/build/libs` and `platforms/<mc-version>/<loader>/build/libs`.

## Layout

```
core/                        Minecraft-free library code (plain Java 8): API, settings, configs, menu, themes
testmod/                     the example mod, shared by every target
platforms/forge-<version>/   Forge 1.7.10, 1.8.9, 1.12.2
platforms/mc-<version>/      common/ (code shared by that version's loaders) + one project per loader
platforms/mc-26.3/           a separate included build (see below)
```

Each platform adapter implements `Platform` and `Renderer` for its Minecraft version. Those connect input, screens and the HUD, and draw Icarus's draw lists with that version's rendering API. To add a version, add one more adapter; `core` doesn't change.

Every target builds with [Unimined](https://github.com/unimined/unimined) 1.4.1, except Minecraft 26.3:

- Unimined 1.x predates unobfuscated Minecraft, so `platforms/mc-26.3` is its own build on Unimined 2.0.2.
- Its `buildSrc` holds workarounds for 2.0.2 bugs. Each one is marked for deletion once fixed upstream.
- The NeoForge 26.3 dev client doesn't start yet: FML fails with "version is null", because Unimined 2.0.2 builds the dev jar without NeoForge's patches. The jar itself builds.

The plan is to move every target to Unimined 2.x once it matures.

## CI and releases

- [build.yml](https://github.com/DxxxxY/Icarus/blob/main/.github/workflows/build.yml) builds and tests every target on each push and pull request, and uploads the jars as an artifact.
- [release.yml](https://github.com/DxxxxY/Icarus/blob/main/.github/workflows/release.yml) runs when a `vX.Y.Z` tag is pushed:
  1. builds every target with the tag's version;
  2. deploys each jar as `studio.dreamys:icarus-<loader>-<minecraft>:<version>` to the Maven repository at `repo.dreamys.studio`;
  3. creates the GitHub release with the jars attached, using `.github/release-notes/<tag>.md` as its notes.
