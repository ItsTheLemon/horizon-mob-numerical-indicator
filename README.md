# Mob Numerical Indicator for Horizon

Health and armor of mobs as clear numbers above their heads.

This is an unofficial port of the Fabric mod **[Mob Numerical Indicator](https://modrinth.com/mod/mob-numerical-indicator)** by **Armaninyow** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-mob-numerical-indicator/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/mob-numerical-indicator> |
| Source code | <https://github.com/armaninyow/Mob-Numerical-Indicator> |

![A zombie in armor up close](screenshots/close.jpg)

> **Multiplayer:** It shows the health of other creatures, which some servers don't allow. Check the rules of a server before you use it there.

## What it does

- **Health and armor as numbers** over every mob, with the matching icons. Air and effects show when they apply.
- **Pick when they show**: always, or only for aggressive, damaged, invisible or looked-at mobs.
- **Size, height, distance and text shadow** can be set.

## How to use it

Open **Options > Mods > Mob Numerical Indicator > Config**.

## Screenshots

All taken in game with this port.

| ![Several mobs at once](screenshots/mobs.jpg) |
| --- |
| Several mobs at once |
| ![The settings screen](screenshots/config.jpg) |
| The settings screen |

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `mobnumericalindicator-2.2.0.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-mob-numerical-indicator/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-mob-numerical-indicator`

## Credits and licence

- **Mob Numerical Indicator** by Armaninyow, CC0-1.0. 
- **YetAnotherConfigLib** by isXander ([LGPL-3.0](https://github.com/isXander/YetAnotherConfigLib)), ported along with it.
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **CC0-1.0**, the original's licence: [LICENSE](LICENSE). Bundled libraries keep their own: [LICENSE-yacl](LICENSE-yacl). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
