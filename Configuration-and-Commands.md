## 2. Commands Reference

### Player Commands (No OP Required)

#### `/watchlist` (Alias: `/dragonhybrids watchlist`)
Manages your personal underground ore watchlist stored per player (persists across death)[cite: 5]. While underground in **Cave Lantern Mode**, your dragon alerts you whenever it spots exposed blocks matching your watchlist (defaulting to Diamond, Emerald, and Ancient Debris when your list is empty)[cite: 2, 5].

| Subcommand | Description |
| :--- | :--- |
| `/watchlist add <ore_block>` | Adds an ore or block ID to your personal watchlist (tab-completes vanilla and modded ores)[cite: 5]. |
| `/watchlist remove <ore_block>` | Removes a block ID from your watchlist (tab-completes only blocks currently on your list)[cite: 5]. |
| `/watchlist list` | Displays all block IDs currently on your personal watchlist[cite: 5]. |
| `/watchlist clear` | Clears your personal watchlist back to default high-tier ores[cite: 5]. |

#### `/teammates`
Manages your personal, persistent teammate list stored in world `SavedData`[cite: 1]. Any player on your list is completely protected from your tamed dragons—preventing target lock-on, melee bites, breath attacks, and projectile/ability friendly fire until removed[cite: 1].

| Subcommand | Description |
| :--- | :--- |
| `/teammates add <player>` | Adds an online player to your teammate list and immediately clears aggro from any of your nearby dragons targeting them[cite: 1]. |
| `/teammates remove <player>` | Removes a player from your teammate list (tab-completes both online and offline saved teammates)[cite: 1]. |
| `/teammates list` | Lists all players currently on your teammate list[cite: 1]. |
| `/teammates clear` | Clears your entire teammate list[cite: 1]. |

---

### Admin & Debug Commands (Permission Level `2` / OP)

#### `/dragonhybrids dump`
Inspects the nearest `DragonBase` entity within **24 blocks**, printing its UUID, base species, hybrid portmanteau name, gender, bond level, breeding state, lineage/generation, body gene weight, inherited breath `attack_id`, inherited special move, scale, RGB tint, and active visual aura.

#### `/dragonhybrids spawn`
Spawns a hybrid dragon with tab-completed `bookofdragons` species IDs[cite: 2, 4]:
- **Default weighted roll (Gen 1):**
  ```mcfunction
  /dragonhybrids spawn bookofdragons:nightfury bookofdragons:deadlynadder