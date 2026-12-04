# Compatibility and Troubleshooting

## Version compatibility

This wiki is based on the Four+ 2.0.0 development workspace for Minecraft 26.3 and NeoForge 26.3.0.99. A published version may use different dependency builds. Check the release page before updating.

| Integration | Purpose |
|---|---|
| Curios API | Additional wearable equipment and accessory slots |
| JEI | Recipe viewing and supported Four+ machine recipes |
| Jade | Supported machine, animal and crop inspection |
| Glint & Glamour API | Custom enchantment glints; bundled through Jar-in-Jar |

Do not install duplicate versions of the bundled glint API unless the release's dependency instructions explicitly require it. Mods that replace the same combat, crafting, enchanting, portals, mob AI or progression systems may conflict.

## Common issues

**Missing recipes:** verify the loader, Minecraft and Four+ versions. Check the in-game recipe viewer. Some recipes are deliberately changed from vanilla, and others are specific to a machine.

**Poor FPS:** use Four+ Settings → Performance. Reduce weather density, enable adaptive particles, and disable smoke particles or costly effects as needed. For server lag, use a profiler and check machines, mob counts, simulation distance and active events. Client FPS and server TPS are separate measurements.

**Smoke in a room:** ventilate it, use a gas mask or adjust the server smoke suffocation config. The client particle toggle is cosmetic only.

**Advancements not appearing:** follow the earlier milestones; check the tooltip, move relevant items in inventory and wait briefly for periodic checks. Report exact missing milestones if the problem persists.

**Portal will not activate:** check [Dimensions and Exploration](Dimensions-and-Exploration), including the Diamond Reinforced and beacon requirements.

> **Image needed:** Four+ Mods menu showing the Issues button and version information. Suggested file: images/mod-menu-issues.png.


## How to report a bug

Use the Minecraft Mods menu's **Issues** button or go to [the official tracker](https://github.com/TurtleInAHat/Four-Plus-Issues/issues). Search existing reports before creating one. Choose the most suitable category. Include the exact versions, other installed mods, reproduction steps and expected/actual results. For a crash, attach the relevant `crash-reports/` file and `logs/latest.log`. Remove personal information from logs and screenshots.

If possible, reproduce the issue in a backed-up test world with only Four+ and its required dependencies. Include screenshots or profiler measurements when relevant.

---
[Wiki Home](Home) · [Getting Started](Getting-Started) · [Report an issue](https://github.com/TurtleInAHat/Four-Plus-Issues/issues)
