---
hide:
  - navigation
---

# Getting Started
Welcome to DragonLib 3! This page explains how to add DragonLib to your project.

## Requirements
This lists contains the current versions of the library. Alternatively, you can search for a version on the CurseForge or Modrinth websites.

| Minecraft Version | Mod Loaders | Version |
| - | - | - |
| `1.20.1` | Forge/Neoforge, Fabric | `beta-3.0.15` |

## Setup

First, create a new multiloader project using Architectury.
Follow the instructions in the [Architectury Documentation](https://docs.architectury.dev/plugin/get_started).
Ensure that the **Architectury API** is available, as DragonLib uses it.

Add this to the `build.gradle` of your root project.
```gradle
repositories {
    // ...
    maven { url = "https://maven.mrjulsen.net" } // DragonLib
    maven { url = "https://raw.githubusercontent.com/Fuzss/modresources/main/maven/" } // Forge Config API Port
}
```

Add this to the `build.gradle` files of your sub-projects.
```gradle
dependencies {
    // ...
    modImplementation("de.mrjulsen.mcdragonlib:dragonlib-<MODLOADER>:<MINECRAFT_VERSION>-<DRAGONLIB_VERSION>")
}
```
Replace `MODLOADER` with `forge`/`neoforge` or `fabric`. In the `common` project, `fabric` is usually used. There is no dedicated `common` version of the library!

Now edit your `mods.toml` and `fabric.mod.json` file and add DragonLib as dependency.

`mods.toml`
```toml
[[dependencies.examplemod]]
modId = "dragonlib"
mandatory = true
versionRange = "[<DRAGONLIB_VERSION>,)"
ordering = "BEFORE"
side = "BOTH"
```

`fabric.mod.json`
```json
{
    // ...
    "depends": {
        // ...
        "dragonlib": ">=<DRAGONLIB_VERSION>",
    }
}
```