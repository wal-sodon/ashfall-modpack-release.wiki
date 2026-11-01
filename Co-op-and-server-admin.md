## Installing

1. Import the `.mrpack` into **Prism Launcher** (Add Instance → Import) or the Modrinth App.
2. Give it **6–8 GB** of memory.
3. Create a **new world**. The city generates as you explore. To keep a world from an older version, copy its folder into the new instance's `saves`.
4. Optional: pregenerate to cut stutter. Run `/chunky radius 600`, then `/chunky start`.

## Playing together

- Ashfall is built for 2–4 players. **Everyone needs the same pack version.**
- **Same network:** the host loads the world and picks Esc → **Open to LAN** (turn Allow Commands on for admin commands). Friends find it under Multiplayer.
- **Over the internet:** with **e4mc** (included), Open to LAN also prints a public address like `xxxx.e4mc.link`. Friends paste it into Direct Connect. No port forwarding needed.
- The host's game is the server, so give it 6–8 GB and don't let the host's computer sleep.
- **Parties** (`/openpac-parties`) share one Bunker Core and claim, and a party's online members join its ending vote.
- A downed player has about 45 s to be revived with a friend's right-click.
- Simple Voice Chat is included. Over e4mc voice may not connect; a dedicated server is the reliable route.

## How the game scales with players

<table>
<tr><th>What</th><th>Solo</th><th>2</th><th>3</th><th>4</th><th>Notes</th></tr>
<tr><td><b>District siege waves</b></td><td>×1.0</td><td>×1.6</td><td>×2.3</td><td>×2.8</td><td>Counts the players near the core</td></tr>
<tr><td><b>Black Start waves</b></td><td>×0.6</td><td>×0.8</td><td>×1.0</td><td>×1.15</td><td>The finale is tuned for 3</td></tr>
<tr><td><b>Black Start time to reach breakers</b></td><td>×2</td><td>×1.5</td><td>×1</td><td>×1</td><td>Gives a solo player time to run between them</td></tr>
<tr><td><b>Black Start zombie limit</b></td><td>60</td><td>120</td><td>120</td><td>120</td><td>60 per player, never more than 120</td></tr>
<tr><td><b>Street zombies</b></td><td colspan="4">30 per player on day 1, rising to 60 by day 120</td><td>Counted within 128 blocks of each player. Stay together and you share one limit; split up and each of you gets your own. Never more than 120 near one player or 150 in the world</td></tr>
<tr><td><b>Special infected</b></td><td colspan="4">Limits are per player</td><td>A group can face more spitters, brutes and others at once</td></tr>
<tr><td><b>Horde nights</b></td><td colspan="4">Every living player gets their own waves</td><td>They head for that player's Bunker Core, or for the player. At one shared base the waves converge there, but no more than 60 horde zombies gather near one spot</td></tr>
</table>

- **Everyone gets their own:** loot chests (Lootr), the safehouse starter cache, district rewards and Breach caches, Relay Logs and Epilogue pages, and a Resonant Plasma Blade for each Bind voter.
- **Shared:** the Bunker Core and claim (one per party), districts, Grid % and relay decay, supply drops (anyone can claim one), and the ending vote.
- **Sleeping:** everyone online has to be in bed to skip the night.
- **Splitting up works well with 4:** one pair repairs relays while the other explores. Each base gets its own horde waves, so leave someone home or fortify both.

## Dedicated server

- Quickest: `mrpack-install ./Ashfall-<version>.mrpack --server-dir ashfall-server` sets up a Fabric server with only the server-side mods.
- Full steps, configs, the start command and pregeneration are in the pack's `docs/install-and-server.md`.
- For a big pregen: `/chunky radius 1600`, `/chunky start`, then `/ashfall atlas processall`.

## Useful commands

Most need operator level 2 (`/op`, or Allow Commands in singleplayer and LAN). Ones marked **Everyone** work for all players.

| Command | What it does |
| --- | --- |
| `/ashfall mission` | **Everyone.** Your checklist. `/ashfall mission book` replaces the briefing book |
| `/ashfall respawn bunker\|safezone\|spawn` | **Everyone.** Change your respawn point once, within 20 s of respawning |
| `/ashfall horde status` | Today's day, the next horde night and its tier, the next Breach |
| `/ashfall grid status` | Every district's state and the Grid % |
| `/ashfall infection clear <player>` | Cure a player (`get` and `set` also exist) |
| `/thirst set <player> <0-20>` | Set a player's thirst |
| `/ashfall boss list` | Each boss lair's state and kills |
| `/ashfall safezone add <name> [radius]` | Make a safe zone around your chunk |
| `/ashfall debug stimuli` | Show the noise, light and blood around you as particles |
| `/lootzone create … ` and `/lootzone gui` | Custom loot areas with their own tables and refill timers |
| `/mobdrops gui` | Edit what mobs drop. Saved in the world's `ashfall_overrides` datapack |
| `/ashfall finale status` | The Black Start run: phase, buffer, Uplink HP, or why it's paused |
| `/ashfall ending status` | **Everyone.** The world's ending and who took part |

## Game rules

| Rule | Default | What it does |
| --- | --- | --- |
| `ashfall:thirst` | true | Thirst on or off |
| `ashfall:director_spawning` | true | All Ashfall zombie spawning |
| `ashfall:director_ambient_cap_start` | 30 | Zombies per player on day 1 |
| `ashfall:director_ambient_cap_max` | 60 | Zombies per player from day 120 (rising evenly from day 1) |
| `ashfall:objective` | true | The story layer. Off: pure sandbox with no vote, titles or objective line |

## Common problems

| Problem | Fix |
| --- | --- |
| Lag while exploring or near many zombies | It's mostly new terrain generating. Give the game 6–8 GB and pregenerate with Chunky |
| A friend can't join | Everyone needs the same pack version. A "mismatched mod" message names the culprit |
| A Field Charger doesn't charge | It only works inside a claim: your Bunker Core area, the safehouse or a reclaimed district |
| Placing a Bunker Core fails | One core per party, or per player outside a party. Break the old one first |
| The finale keeps pausing | A living player must stay within 96 blocks of the socket |
| No city in a new world | The `ashfall` Lost Cities profile wasn't selected. Check `config/lostcities-server.toml` |

---

← [The Black Start and endings](The-Black-Start-and-endings) · [Block and item stats](Block-and-item-stats) →
