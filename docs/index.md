---
hide:
  - navigation
---
# Home
![DragonLib Logo](assets/mod_logo.png)

**Welcome to the DragonLib Developer Documentation!**

DragonLib is a multiloader Minecraft library created by MrJulsen and built on top of [Architectury API](https://github.com/architectury/architectury-api). It offers many useful tools, abstraction layers, and its own systems to simplify modding in Minecraft between different modloaders and versions.

Some of these features are (but not limited to):

- Custom GUI
- Custom Networking
- Simple Modeling tools (to edit block/item models at runtime)
- OBJ Model support
- Property and Event System
- Many useful utilities
- All features of Architectury API

_... and more ..._

!!! note
    Since DragonLib is based on the Architectury API, you'll need some of its features too (e.g. registries, mod events). Read the [Architectury documentation](https://docs.architectury.dev/start) for more information!

## How to use
DragonLib can be easily integrated into your project via gradle. Further information can be found in [Getting started](./getting_started.md).

!!! note
    Users of your mod will need to install DragonLib as a library. It is **not** recommended to integrate DragonLib into your mod via jar-in-jar, as this prevents library patches from being deployed without updating your mod.

## Download
The latest versions of DragonLib can always be found on CurseForge or Modrinth. You can use the version numbers of the files there for the dependencies in your project. For maven releases (which you'll need for your project), read [Getting started](./getting_started.md).

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/dragonlib){ .md-button } [Modrinth](https://modrinth.com/mod/dragonlib){ .md-button }

## Community
The entire library is open source and available on GitHub. Feel free to take a look at the code. If you'd like to help and contribute to the project by fixing bugs or adding new features, you're welcome to do so by submitting pull requests on GitHub!

If you'd like to talk with the community, there's a dedicated channel for modders on my Discord server (in addition to the channels for my other mods).

[GitHub](https://github.com/MisterJulsen/MC-Dragonlib2){ .md-button } [Discord](https://discord.mrjulsen.net){ .md-button }

## Why is the mod called DragonLib?
Because dragons are cool 🐉

## Credits
DragonLib uses the following projects:

- [Architectury API](https://github.com/architectury/architectury-api)
- [Forge Config API Port](https://github.com/Fuzss/forgeconfigapiport) (Fabric only)

## License
You can find the current license on GitHub.

