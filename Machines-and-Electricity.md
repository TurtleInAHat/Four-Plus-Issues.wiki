# Machines and Electricity

The industry system adds processing machines, power storage, automation and advanced production routes. Begin with ordinary crafting and metal progression, then assemble machine components and power sources.

## Machines at a glance

| Machine | Role |
|---|---|
| Macerator | Processes compatible materials into dust |
| Compressor | Compresses supported ingredients |
| Extractor | Extracts supported materials |
| Electric Furnace | Powered smelting and cooking, including supported alloy recipes |
| Sawmill | Wood processing and selectable cutting outputs |
| Glass Cutter | Processes glass into supported variants |
| Cooler | Cooling recipes |
| Wire Mill | Metal wire processing |
| Recycler | Processes eligible items into recycled materials |
| Sculk Engine | Special soul-powered processing |
| Solar Panel | Charges supported batteries |
| Refrigerator | Slows food spoilage through storage |

Use JEI to find the actual recipes for the selected machine. Not every block that resembles a machine has the same processing inputs.

> **Image needed:** A row of Four+ machines with their front faces and power items. Suggested file: images/machine-lineup.png.


## Power and upgrades

The current machines use battery items and internal energy state. A Solar Panel charges batteries; a Battery Box provides a power-related progression milestone. Check machine energy, progress and input/output slots in the GUI. Install compatible speed upgrades to increase processing rate. Faster processing may alter the pace at which energy and ingredients are consumed.

## Automation

Use hoppers and compatible item-transfer systems where supported. The Copper Wrench can configure each machine face independently: sneak and right-click the desired side to cycle **AUTO → INPUT → OUTPUT → DISABLED → AUTO**. AUTO uses the machine's default mapping. Common defaults are input from above, output/drained battery below, and ingredient/battery input from the sides; specialized machines have their own mapping.

The Energy Meter can inspect machine information. The present side-routing implementation does not introduce a Forge Energy cable capability; do not assume every external power cable mod can supply these machines directly.

> **Image needed:** Machine GUI showing input, output, battery and progress. Suggested file: images/machine-gui.png.

> **Image needed:** A wrench configuring a machine side, plus a hopper automation example. Suggested file: images/machine-ports.png.


See [Recipe Reference](Recipe-Reference) for selected starter machines and [Configuration and Game Rules](Configuration-and-Game-Rules) for performance options.

---
[Wiki Home](Home) · [Getting Started](Getting-Started) · [Report an issue](https://github.com/TurtleInAHat/Four-Plus-Issues/issues)
