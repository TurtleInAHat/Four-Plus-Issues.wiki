# Configuration and Game Rules

## Client settings

Press **O** in-game to open Four+ Settings. The key can be changed through Minecraft Controls. The mod's Config button also provides access where available. Personal settings are saved in `config/four-client.properties` for the Minecraft instance.

| Property | Default | Description |
|---|---|---|
| `teleportTransitions` | `true` | Custom teleport visuals |
| `autoSkipForging` | `false` | Automatically skip the forging minigame |
| `horrorIntensity` | `100` | Intensity of client horror presentation |
| `showTips` | `true` | Gameplay tips |
| `weatherDensity` | `50` | Custom weather particle density percentage |
| `adaptiveParticles` | `true` | Adaptive particle limits |
| `sanityShaders` | `true` | Condition-related visual shaders |
| `machineSounds` | `true` | Custom looping machine sounds |
| `smokeParticles` | `true` | Custom furnace and campfire smoke particles |

> **Image needed:** Four+ Settings screen with Performance button and horror slider. Suggested file: images/four-settings.png.

> **Image needed:** Performance screen showing the Smoke particles toggle. Suggested file: images/performance-settings.png.


## Server settings

Settings are saved in `config/four-server.properties` in the server or integrated instance working directory. Close the game or server before editing and restart afterward. These are server-authoritative, so players cannot use local settings to bypass server gameplay rules.

| Property | Default | Description |
|---|---|---|
| `caveIns` | `true` | Allows cave-in system when its world rule is also enabled |
| `smokeSuffocation` | `true` | Enables smoke exposure and suffocation in enclosed rooms |
| `postDragonDifficulty` | `true` | Enables post-Dragon difficulty progression |

The file contains additional advanced condition-related options; their exact values can be inspected directly without requiring spoilers in this guide. Turning off `smokeSuffocation` does not remove Nether atmosphere hazards. Turning off `smokeParticles` only changes the local custom visualization.

## World-specific rules

Operators can view supported rules with `/four features` and use `/gamerule four:<rule> true` or `false`. The world rules are stored separately from personal configuration.

| Rule | Default | Purpose |
|---|---|---|
| `four:speedrunner_mode` | false | Bypass Nether/End advancement portal gates |
| `four:always_show_minimap` | false | Relax map requirement |
| `four:blood_moons` | true | Natural Blood Moons |
| `four:blue_moons` | true | Natural Blue Moons |
| `four:eclipses` | true | Natural eclipses |
| `four:foggy_days` | true | Natural Foggy Days |
| `four:twilight_veils` | true | Natural Twilight Veils |
| `four:slime_rains` | true | Natural Slime Rain |
| `four:undead_armies` | true | Natural Undead Army |
| `four:extreme_weather` | true | Natural blizzards/sandstorms |
| `four:zombie_block_breaking` | true | Extra zombie block destruction |
| `four:food_spoilage` | true | Food spoilage |
| `four:environmental_crop_effects` | true | Custom crop environment simulation |
| `four:terrain_erosion` | true | Soil and rock weathering |
| `four:iron_weathering` | true | Passive iron rusting |
| `four:cave_ins` | true | Cave ceiling collapses |

Other advanced world rules appear in command completion and `/four features`. Some are omitted from this public guide to avoid spoilers. Rules that govern natural event activation do not necessarily block manual operator event commands.

---
[Wiki Home](Home) · [Getting Started](Getting-Started) · [Report an issue](https://github.com/TurtleInAHat/Four-Plus-Issues/issues)
