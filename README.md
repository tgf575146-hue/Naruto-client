# CART3R CLIENT — Fabric 1.21.11 starter

This is a **source project starter**, not a finished feature-complete client or prebuilt JAR.

## Included
- Fabric client entrypoint and Right Shift menu key
- Crimson/dark click GUI with Modules, Visuals and Cosmetics pages
- Toggleable client-side configuration entries
- Sky preset, theme, hit-indicator and hat selection state
- Java 21 / Minecraft 1.21.11 / Fabric API project setup

## Not implemented in this starter
- Actual sky renderer or sky texture assets
- Actual hat geometry or player rendering
- Sword/knife skins, weapon models, or weapon animations
- Real HUD rendering for the listed toggles
- Saved configuration persistence

The prior chat's sword/knife skin collection is not included. This starter focuses on non-weapon visual customization and client UI.

## Build
1. Install JDK 21 and Gradle (or generate a Gradle wrapper in your IDE).
2. Open this folder as a Gradle project.
3. Run `gradle build`.
4. The remapped mod JAR will be in `build/libs/`.

## Install
Put the built `cart3r-client-0.1.0.jar` in the `mods` folder of a Fabric 1.21.11 instance with a matching Fabric API installed. Press **Right Shift** in-game to open the menu.

Fabric's official docs: https://docs.fabricmc.net/
