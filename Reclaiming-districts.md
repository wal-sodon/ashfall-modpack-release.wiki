Each of the four districts has a dead **Substation Core** in a fortified control room. Relighting all four opens the finale. The Field Radio and the Grid Map (`G`) point to the nearest one you haven't reclaimed. Districts can be done in any order.

| District | Tier | Substation | X, Z | Reclaim reward |
| --- | ---: | --- | ---: | --- |
| **River Arts** | 2 | Riverside pump house | `-864, 80` | **City pump:** clean water in reclaimed districts. Cache with an Ion Blaster Rifle |
| **South Slope** | 2 | Brewery-yard substation | `96, 800` | Heat Sink and Cell Regulator fit at the Bench. Cache with a Heat Sink, plus a Dampener or Focusing Lens |
| **Downtown** | 3 | Parking-deck substation | `64, -16` | Overcharger fits at the Bench. Cache with a Pulse Carbine or Arc Magnum |
| **Mission** | 4 | Hospital generator plant | `784, 640` | **Patient Zero's ward unseals.** Cache with antibiotics, a Heavy Cell Pack and a rare blaster |

> **Suggested order:** River Arts first, for clean water and an easier siege. Mission last: it's tier 4 and infection is worst there.

## Step 1: Repair

<img src="images/grid_coupler.png" width="24" height="24" alt=""> Right-click the core with **4 Grid Couplers**, one at a time. Each is used up. The core becomes **Repaired**.

## Step 2: Link 3 key relays

- <img src="images/power_relay_front.png" width="24" height="24" alt=""> Each district has **6 key Power Relays** around it. **Link any 3** by right-clicking them with a Grid Coupler. It isn't used up. Pick the ones nearest the core.
- **Linking works as soon as the core is repaired.** Do it by day, before loading any cells, so the noisy hold and the siege come on the same night.
- You can still link during the hold, so in co-op one player can run relays while others hold the core.
- The Field Radio names the nearest relay you haven't tuned into, and the Grid Map shows the ones you have.

## Step 3: Energize

- <img src="images/energy_cell.png" width="24" height="24" alt=""> Right-click the core with **4 fully charged Energy Cells** (240 each).
- The last cell starts a **5-minute hold**, shown on a boss bar. It only counts while a player is within 32 blocks.
- The core hums every 4 seconds, loud enough to pull zombies from 144 blocks. Extra zombies keep arriving: 2 every 15 s, up to 8 at once.
- Fortify the control-room doors *before* you load the last cell.

## Step 4: Survive the siege

With the hold done and 3 relays linked, the district is **Energized** and a **District Siege** starts at the next nightfall. The siren warns you 150 seconds ahead, and you can't sleep that night.

- Waves attack the core, coming in through the building's entrance. A new wave comes every 120 s, or sooner once 4 or fewer zombies are left.
- Every zombie within about 6 blocks of the core takes 1 HP per second off it. Left alone, it falls in about 2.5 minutes.
- Waves grow with the party: ×1.6 for 2 players, ×2.3 for 3 and ×2.8 for 4.

| Siege tier | Waves × zombies (solo) | Core HP |
| --- | --- | ---: |
| I | 4 × 8 | 1280 |
| II | 6 × 12 | 1920 |
| III | 7 × 20 | 3200 |
| IV | 6 × 22 (patients join) | 3520 |
| V | 6 × 24 | 3840 |
| VI | 7 × 26 | 4160 |

The day tier rises on days 14, 28, 45, 65 and 90. The siege tier is the higher of the day tier and the grid tier, which goes up with every district you've already reclaimed. **Your first siege** counts the day tier as II at most, so taking your time doesn't make the first district harder (the district's own tier still applies, so Mission stays tier IV).

- **You win** by clearing every wave, or by reaching dawn after players spent at least 4 minutes of the siege within 96 blocks of the core.
- **If the core falls,** it drops back to Repaired. You keep the couplers and relay links, but must load 4 fresh cells and redo the hold.
- If nobody turned up, the siege moves to the next night instead of being lost.

## What reclaiming gives

- **+20% Grid** for the whole world, up to 80% with all four.
- **A safe compound:** the core's chunk and the chunks around it become a safe zone that works like a Bunker Core claim for everyone: build, break, sleep and set up Rain Collectors there.
- **A transit stop:** fast travel to and from the substation (see Bases).
- **80% fewer zombies** spawning from the dark across the district.
- **Free charging:** Field Chargers and Power Relays in the district need no cells.
- **A reward cache** at the core, one per player, plus the district's extra from the table above.
- **A trader** at the substation, with the district's own stock (see [Traders](Survivors#traders)).
- **The lights come back:** dead lamps become Grid Lamps as you explore. Lit streets draw zombies at night.
- Every later siege and horde night gets a tier harder.

## Keeping the power on

A reclaimed district has to be kept up. Its linked relays wear down, and a district needs **3 working relays** to stay lit.

- **Wear:** each linked relay loses 8% a day, starting 3 days after the district is reclaimed. Left alone, a relay lasts about 12 days.
- **Horde nights:** after each horde night, one reclaimed district takes the hit: 1–2 of its relays lose 30%.
- **Flicker:** with fewer than 3 working relays, the district flickers. Everyone is told, and you have **2 days** to fix it.
- **Blackout:** after that the district goes dark. It loses its safe compound, free power, Grid % and spawn reduction until fixed. **No new siege:** repair enough relays and it comes straight back.
- **Repair:** use a **Wire Spool** on a linked relay with **Duct Tape** in your inventory. Both are used up, and the relay is back to 100%.
- **Check a relay:** use a Grid Coupler on it to see its condition and how many relays work.
- **Spares:** once a district is reclaimed, you can link more of its 6 key relays with a Grid Coupler. Each spare is one more relay that has to fail before the lights do.
- The **Field Radio** lists worn relays (30% or less), flickering districts with days left, and blackouts.

### What happens when relays fail

![Diagram](images/districts-1.png)

### One relay over time

![Every linked relay wears at the same rate, so a district with only 3 linked relays goes dark about 18 days after it's reclaimed if nobody visits](images/districts-2.png)

*Key: Wear only, Hit by a horde night, District flickers, Blackout.*

*Every linked relay wears at the same rate, so a district with only 3 linked relays goes dark about 18 days after it's reclaimed if nobody visits. One horde hit brings that forward by about 4 days. Spare relays buy time.*

Admins tune this in `data/ashfall/ashfall/grid/decay.json`: about 4 wear per day is relaxed, 15 means daily upkeep, and `"enabled": false` turns decay off. `/ashfall grid relays <district> <0-100>` sets a district's relays for testing.

## Breaches

- Every 7 days from day 7, a **Breach** hits a random reclaimed district. The siren names it 150 s before nightfall. A Breach never lands on a horde night, the night after one, or a District Siege night: it waits for the next free night.
- It's a siege on that core. While it runs, the district loses its safe compound and free power.
- **If the core is still standing at dawn,** the Breach is held, even if you weren't there. **Every held Breach leaves a supply cache at the core** (each player gets their own roll): an Energy Cell, salvage and parts, sometimes a charged Standard pack or a Resonance Crystal.
- **If it falls,** the district goes **Broken**: dark again, no free power, no safe compound. Socket **2 Grid Couplers** to restore it at once. You keep your links, reward and Grid %.

## Relay Logs

Hold the Field Radio and use any Power Relay to tune in. You get a Relay Log book, one of 30 fragments telling what happened to Asheville. Each player collects their own, and they survive death. Three more documents are in the Kiln & Co. office, the hospital supply room and the Wreck hull. Your logs fill your epilogue at the end.

---

← [Infection, hordes and specials](Infection-hordes-and-specials) · [Bosses and crystals](Bosses-and-crystals) →
