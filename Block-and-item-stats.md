Hardness is how long a block takes to mine (vanilla planks are 2, stone 1.5, iron blocks 5). Blast resistance is how well it survives explosions (planks 3, stone 6, obsidian 1200). **Fortified** blocks can't be broken outright by zombies, only worn down (see [Wear and repair](Block-and-item-stats#wear-and-repair)); bosses break them outright.

## Blocks

| Block | Hardness | Blast res. | Fortified | Light | What it does |
| --- | ---: | ---: | --- | ---: | --- |
| <img src="images/reinforced_planks.png" width="24" height="24" alt=""> **Reinforced Planks** | 4 | 9 | Yes | 0 | A full building block for walls zombies can only wear down (120 points, then it becomes oak planks). Crafted 4 at a time. |
| <img src="images/barricade_front.png" width="24" height="24" alt=""> **Barricade** | 3.5 | 8 | Yes | 0 | A thin plank-and-strap panel set across a door or window. Solid, so zombies can't squeeze past or climb over it. It faces the player who places it. |
| <img src="images/reinforced_door.png" width="24" height="24" alt=""> **Reinforced Door** | 5 | 6 | Yes | 0 | An oak-and-alloy door that opens by hand, with metal sounds. Zombies can only wear it down (180 points), so it holds a doorway for about 3 minutes against one zombie. Needs a pickaxe to drop. |
| <img src="images/bunker_core_side.png" width="24" height="24" alt=""> **Bunker Core** | 5 | 1200 | Yes | 4 | Claims an 80×80-block base for you or your party. Nothing spawns inside, Field Chargers work, and you respawn here first. Can't be pushed by pistons. One per party. Stacks to 1. |
| <img src="images/field_charger_front.png" width="24" height="24" alt=""> **Field Charger** | 3.5 | 6 | No | 7 while charging | 4 charge slots and 1 Energy Cell slot, with an internal buffer of 960. Charges 5 energy per second per slot: a Small pack in 6 s, Standard in 12 s, Heavy in 24 s. Only works inside a claim. Needs a pickaxe to drop. |
| <img src="images/rapid_charger_front.png" width="24" height="24" alt=""> **Rapid Charger** | 3.5 | 6 | No | 9 while charging | The Field Charger at 3× speed: 15 energy per second per slot, so a Small pack in 2 s, Standard in 4 s, Heavy in 8 s. Same 4 slots, cell slot and claim rule. It uses cell energy no faster per pack charged. |
| <img src="images/power_relay_front.png" width="24" height="24" alt=""> **Power Relay** | Unbreakable | – | – | 3, or 10 charging | Fixed street charger that powers itself. 40 energy per second per slot, so packs fill in under 3 s. Hums every 2 s, which zombies hear from 48 blocks. Six key relays per district must be linked with a Grid Coupler. |
| <img src="images/weaponsmith_bench_top.png" width="24" height="24" alt=""> **Weaponsmith Bench** | 2.5 | 6 | No | 0 | Fits and removes blaster attachments: Optic, Dampener, Heat Sink, Cell Regulator, Overcharger. |
| <img src="images/substation_core_side.png" width="24" height="24" alt=""> **Substation Core** | Unbreakable | – | – | Rises with power | One per district. Socket 4 Grid Couplers, load 4 full Energy Cells, hold it for 5 minutes, then win the siege to reclaim the district. |

Other fortified blocks: iron blocks, iron bars, iron doors and trapdoors, copper doors and trapdoors, obsidian and crying obsidian.

## Wear and repair

Each zombie hitting a fortified block adds about 1 wear point a second, and several zombies add up. Cracks show how worn a block is. With Jade installed, looking at a worn block shows "Worn 40%". When a block's points run out, it gives way:

| Block | Points | One zombie | About 10 zombies on one spot | Gives way to | Repair with |
| --- | ---: | --- | --- | --- | --- |
| Barricade | 60 | 1 min | about 6 s | Breaks, drops 2 oak planks | Plank + 2 Nails |
| Reinforced Planks | 120 | 2 min | about 12 s | Oak planks | Plank + 2 Nails |
| Copper doors and trapdoors | 120 | 2 min | about 12 s | Breaks, drops 2 Scrap Metal | Scrap Metal |
| Reinforced Door, iron door and trapdoor | 180 | 3 min | about 18 s | Breaks, drops nothing | Scrap Metal |
| Iron bars | 180 | 3 min | about 18 s | Cobblestone | Scrap Metal |
| Iron block | 240 | 4 min | about 24 s | Cobblestone | Scrap Metal |
| Obsidian, crying obsidian | 480 | 8 min | about 48 s | Cobblestone | Scrap Metal |

- **Repairing:** right-click a worn block while holding its repair material. Each use takes 45 wear off and uses one set of materials (for wood, one plank and 2 Nails; for metal and obsidian, one Scrap Metal). After a repair the material in your hand needs 1 second before it repairs again. A full repair of a Reinforced Door costs 4 Scrap Metal, the same as a new door.
- **Wear stays on the block.** Break a worn block and its item keeps the wear ("Worn 40%" in the tooltip, and it won't stack with unworn ones). Place it again and the wear comes back, on both halves of a door. A block pushed or pulled by a piston keeps its wear too. Breaking and re-placing is no free repair.
- **Mechanics** repair worn blocks in their Bunker Core's claim, nearest to the core first, using materials from the Supply Lockers: one set (45 wear) every 30 seconds, so they slow a wall's fall during a horde but can't hold it forever.
- At dawn after a horde night, your Bunker Core tells you if any block in its claim is below half condition, and where the worst one is.
- Zombies never wear or break anything in a safe zone. Strongboxes, Power Relays and Substation Cores stay unbreakable.

## Items

| Item | Stack | Stats and use |
| --- | ---: | --- |
| <img src="images/grid_coupler.png" width="24" height="24" alt=""> **Grid Coupler** | 16 | Repairs a Substation Core: 4 per district, used up. Links key Power Relays without being used up. In the finale each one patches 200 HP of the Grid Uplink. Needed: 16 for the districts plus 8 for the Uplink. |
| <img src="images/energy_cell.png" width="24" height="24" alt=""> **Energy Cell** | 16 | Holds 240 energy, enough for 8 Small or 2 Heavy packs. Fuels the Field Charger and powers substations (4 each). 16 go into the Grid Uplink, and each one buys 45 s of Surge in the finale. |
| <img src="images/cell_pack_small.png" width="24" height="24" alt=""> **Cell Packs** | 1 | Small 30, Standard 60, Heavy 120 energy. They never wear out. Reload with R. |
| <img src="images/battery.png" width="24" height="24" alt=""> **Battery** | 16 | Everyday salvage. Goes into Energy Cells, Volt Blasters, Grid Couplers, Field Chargers and Cell Regulators. |
| <img src="images/weapon_parts.png" width="24" height="24" alt=""> **Weapon Parts** | 64 | Found only. Goes into Grid Couplers (1 each), the Pulse Carbine and the Heat Sink, Cell Regulator and Overcharger. |
| <img src="images/focusing_lens.png" width="24" height="24" alt=""> **Focusing Lens** | 16 | Found only. The Pulse Carbine needs 1, the Overcharger 2 and the Uplink Frame 4. |
| <img src="images/resonance_crystal.png" width="24" height="24" alt=""> **Resonance Crystal** | 16 | Epic and fireproof. Powers Plasma Blades (it wears down with hits) and the Uplink Frame (3). One guaranteed from each story boss. |
| <img src="images/capacitor_bank.png" width="24" height="24" alt=""> **Capacitor Bank** | 4 | 8 Energy Cells around a Grid Coupler. The Grid Uplink needs 2. |
| <img src="images/uplink_frame.png" width="24" height="24" alt=""> **Uplink Frame** | 1 | 4 Focusing Lenses, 3 Resonance Crystals and 2 Grid Couplers. Fireproof. |
| <img src="images/grid_uplink.png" width="24" height="24" alt=""> **Grid Uplink** | 1 | The finale device: the frame, 2 Capacitor Banks and 4 Grid Couplers. Seat it in the Wreck hull's socket to start the Black Start. Fireproof. |
| <img src="images/field_radio.png" width="24" height="24" alt=""> **Field Radio** | 1 | Right-click for the grid report, objective and way home. Sneak-use for just the objective and home. |

---

← [Co-op and server admin](Co-op-and-server-admin) · [All recipes](All-recipes) →
