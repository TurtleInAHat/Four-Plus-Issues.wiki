# Progression and Metallurgy

Four+ expands the material ladder. Mining progression is deliberately different from vanilla: the next metal opens access to the following tier. Tools and weapons may also have a [forging grade](Forging-and-Reinforcement).

## Main progression

| Stage | Milestone | What to aim for next |
|---|---|---|
| Primitive | Pebbles, sticks, logs, flint, scissors, twine | Stone pickaxe |
| Stone | Stone pickaxe | Raw copper and copper nuggets |
| Copper | Copper pickaxe | Tin |
| Tin and bronze | Raw tin, tin ingot, bronze ingot | Bronze pickaxe; iron ore |
| Iron | Raw iron and iron pickaxe | Steel |
| Steel | Steel ingot and steel pickaxe | Diamonds |
| Diamond Steel | Diamonds, iron, Diamond Steel ingots | Diamond Pickaxe crafted from Diamond Steel |
| Nether | Diamond and Diamond Reinforced advancements | Gas mask, Nether resources, Wither preparation |
| End | Activate a beacon | End portal and Dragon |

> **Image needed:** A progression lineup of stone, copper, bronze, iron, steel and Diamond Steel pickaxes. Suggested file: images/metal-progression.png.


## Primitive alloy recipes

These are the crafting recipes present in the documented development baseline. The advanced industry path may offer alternative processing recipes. A 3×3 recipe using four of each ingredient yields one ingot.

**Bronze Ingot ×1**

```text
ABA
B·B
ABA
```
`A` = Copper Ingot; `B` = Tin Ingot. `·` = empty.

**Steel Ingot ×1**

```text
ABA
B·B
ABA
```
`A` = Iron Ingot; `B` = Coal. `·` = empty.

**Diamond Steel Ingot ×1**

```text
ABA
B·B
ABA
```
`A` = Iron Ingot; `B` = Diamond. `·` = empty.

The item named **Diamond Pickaxe** retains its vanilla registry ID but its recipe uses three Diamond Steel ingots rather than three diamonds.

**Diamond Pickaxe ×1**

```text
aaa
·b·
·b·
```
`a` = Diamond Steel Ingot; `b` = Stick. `·` = empty.


## Later metallurgy

Meteoric metal, Prismasteel, Infernium and Spectral Steel are advanced material milestones. The advancement web groups them into long-term metallurgy and industry goals. Their exact acquisition routes depend on the ore, processing and encounter systems; look up the item in JEI instead of assuming every alloy is made in the crafting grid.

> **Image needed:** An in-game alloying recipe and examples of later metal ingots. Suggested file: images/alloying-recipes.png.


## Portal requirements

A normal Nether portal is gated by **Diamonds!** (`minecraft:story/mine_diamond`) and **Diamond Reinforced** (`four:progression/diamond_steel_tools`). The End portal requires **Bring Home the Beacon** (`minecraft:nether/create_beacon`). See [Dimensions and Exploration](Dimensions-and-Exploration).

---
[Wiki Home](Home) · [Getting Started](Getting-Started) · [Report an issue](https://github.com/TurtleInAHat/Four-Plus-Issues/issues)
