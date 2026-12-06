# Dragons, Abilities & Utilities

Complete player guide to every dragon species in **DragonHybrids**, including gene dominance weights, breath attacks, inheritable special moves, hybrid combinations, and species-specific utility perks.

---

## 1. Species Breath Attacks, Special Moves & Gene Weights

Every dragon species has a default **Gene Dominance Weight**, a **Ranged Breath Attack**, and an inheritable **Special Ability**:

| Species | Gene Weight | Ranged Breath Attack | Inheritable Special Ability |
| :--- | :---: | :--- | :--- |
| **Night Fury** | `1.50` | Plasma Blast | Lightning Strike |
| **Skrill** | `1.38` | Lightning Stream | Lightning Shield (electric shield & spark aura) |
| **Monstrous Nightmare** | `1.26` | Continuous Flame Stream | Self-Immolation (fire coat, flame particles & light) |
| **Whispering Death** | `1.18` | Concentric Fire Rings | Subterranean / Species Special |
| **Hideous Zippleback** | `1.10` | Flammable Gas Cloud | Gas Ignition (spark & gas detonation) |
| **Deadly Nadder** | `1.00` | Magnesium Flame Beam | Spike Barrage (tail spike volley) |
| **Gronckle** | `0.92` | Lava / Magma Projectile | Boulder / Species Special |
| **Speed Stinger** | `0.82` | Melee-Focused | Paralytic Tail Sting |
| **Terrible Terror** | `0.68` | Focused Firebolt | Flame / Species Special |
| **Hobgobbler** | `0.58` | Short-Range Fire | Flame / Species Special |

---

## 2. How Hybrids Combine Abilities

* **Independent Trait Inheritance:** When a hybrid hatches or spawns, its **Body Build**, **Ranged Breath**, and **Special Ability** are rolled independently using each parent's gene dominance weight. A hybrid can use any parent's breath attack regardless of which parent's body it inherited.
* **Cross-Body Special Moves & Visual Sync:**
  * **Self-Immolation (Fire Coat):** Non-Nightmare hybrids that inherit Self-Immolation ignite with full flame coat visuals, ember particles, and dynamic light, extinguishing automatically in water or rain.
  * **Lightning Shield:** Non-Skrill hybrids that inherit Lightning Shield display synced electric spark auras and active shield states for all nearby players.
  * **Spike Barrage:** Non-Nadder hybrids that inherit Spike Barrage launch tail-spike volleys adapted to their own tail position and orientation.
* **Inherited Species Utilities:** Hybrids also inherit the utility perks of their parent species (for example, a Night Fury + Gronckle hybrid can use both Cave Echo Sonar and Mobile Smeltery / Tunnel Bore).

---

## 3. Universal Dragon Utilities

### Cave Lantern & Underground Scouting Alerts (All Dragons)
* **How to Activate:** Press your **Cave Lantern keybind** (`K` by default) while riding a dragon or standing within 24 blocks of your nearest tamed dragon.
* **Dynamic Light & Close Cave Follow:** Your dragon opens its jaws with its signature breath sound on activation, emits dynamic light ahead of you with subtle fire crackles, follows closely through tight tunnels (within 3.5 blocks), and avoids cave-wall suffocation.
* **Underground Scouting Alerts:** While underground in Cave Lantern Mode, your dragon scans nearby caves and alerts you in chat with sound cues when it detects:
  * **Hostile Mobs** within 12 blocks (red warning + growl)
  * **Exposed High-Tier Ores** — Diamond, Emerald, Ancient Debris, or blocks on your personal `/dragonhybrids watchlist` — within 8 blocks (aqua alert + chime)
  * **Nearby Lava** within 8 blocks (gold warning + hiss)

### Shoulder Perching (Small Dragons Only)
* **Eligible Dragons:** **Terrible Terror**, **Hobgobbler**, and small hybrids.
* **How to Perch:** Set your tamed small dragon to **Following** (not sitting) and **right-click** it with an **empty main hand** (without crouching).
* **Two-Shoulder Capacity & Dismounting:** You can carry up to **2** small dragons at once (**right shoulder first, left shoulder second**). Both stay perched while you move, keep Cave Lantern dynamic light active if enabled, and hop down when you **Shift + right-click air** with an empty hand.

---

## 4. Species-Specific Utility Perks & How to Use Them

### Night Fury — Cave Echo & Sonar Pulse
* **How It Works:**
  * **Connected-Cave Sonar Mapping:** Emits an echolocation pulse that sweeps through connected cave tunnels and passages, visualizing openings and branches in dark caverns with a purple/cyan sonar wave and particle markers—without revealing targets behind solid walls unless there is an open passage.
  * **Threat & Drop Highlighting:** Highlights nearby hostile mobs and dropped items with a **10-second Glowing outline** within a 28-block cave radius.
  * **Cave Courage:** Prevents your Night Fury or Night Fury hybrid from panicking or fleeing from nearby hostile mobs while underground.
* **How to Activate:**
  * **Automatic:** Triggers periodically while following you inside dark caves (never triggers while riding).
  * **Manual:** Put a **Rattle-Staff** in your **off-hand**, keep your **main hand empty**, hold **Shift**, and **right-click** your tamed Night Fury or Night Fury hybrid.

---

### Monstrous Nightmare — Mobile Food Smoker, Kiln Booster & Sponge Dryer
* **How It Works:**
  * **Food Smoking Queue:** Cooks raw foods using smoking/smelting recipes and spits out finished cooked food on a steady cycle with flame and smoke particles.
  * **Furnace, Smoker & Blast Furnace Speedup:** Standing near active Furnaces, Smokers, or Blast Furnaces accelerates their cooking progress automatically with ember particles.
  * **Wet Sponge Drying:** Automatically dries nearby placed Wet Sponges into dry Sponges with steam and flame particles without igniting nearby wood.
* **How to Activate:**
  * **Smoke Food:** **Right-click** your tamed Monstrous Nightmare or Nightmare hybrid while holding raw food to queue **1 item**, or **Shift + right-click** to queue the **entire held stack**.
  * **Furnace Speedup & Sponge Drying:** Automatic whenever your tamed Nightmare or Nightmare hybrid is near furnaces or wet sponges.

---

### Gronckle — Mobile Smeltery & 3×4×3 Tunnel Bore
* **How It Works:**
  * **Mobile Smeltery:** Smelts ores, raw ores, raw ore blocks, stone/sand/clay, and metal gear on a paced 1.5-second cycle (up to 64 items queued at once):
    * **Ores & Raw Ores:** Yield **1–3 ingots** per smelted ore.
    * **Raw Ore Blocks:** Yield **9–27 ingots** per block.
    * **Tools & Armor (Two-Click Safety):** Right-clicking with smeltable tools or armor prompts a confirmation warning first; right-clicking a second time melts the item down and returns its exact ingot value (for example, **3 ingots** for a Pickaxe or **8 ingots** for a Chestplate).
  * **3×4×3 Tunnel Bore:** Carves a **3-wide × 4-tall × 3-deep** tunnel ahead of you while riding or walking, breaking stone, deepslate, dirt, gravel, sandstone, and nether/end stone progressively while **leaving all ores, chests, and block entities untouched**.
* **How to Activate:**
  * **Smelt Items:** **Right-click** your tamed Gronckle or Gronckle hybrid with a smeltable item (or **Shift + right-click** to feed the full stack).
  * **Cycle Orders & Tunnel Bore:** Hold a **Rattle-Staff** and **Shift + right-click** your tamed Gronckle or Gronckle hybrid to cycle **Stay → Follow → Roam → Bore (3×4 Tunnel)** (or run `/dragonhybrids bore` nearby).

---

### Deadly Nadder — Long-Range Scent Tracker & Scent Swabs
* **How It Works:**
  * **Massive Search Range:** Scans up to **512 blocks** for entities, players, dragons, and dropped items, and **256 blocks horizontally × 128 blocks vertically** for blocks and ores.
  * **Smart Target Resolution:** Matches specific players, specific dragons or dragon species, specific vanilla or modded mob species, placed blocks, dropped items, smelting inputs, and mob loot tables.
  * **30-Second Scent Ribbon:** Draws a 3D particle trail from both the Nadder and you toward the target—color-coded by target type (**Cyan-Blue** for items/blocks, **Emerald Green** for mobs, **Violet** for dragons, **Orange-Red** for players) and shifting to **Bright Gold** as you get close—while applying **Glowing** to matched entities.
* **Scent Swab Item (Stacks to 64):**
  * **Recipe:** `1 Stick + 1 Wool (any color)` → **4× Scent Swabs**.
  * **Collect Entity Scent:** **Right-click** any player, dragon, vanilla mob, or modded mob with a Scent Swab.
  * **Collect Block Scent:** **Right-click** any block in the world with a Scent Swab without breaking it.
  * **Collect Item Scent:** Hold a blank Scent Swab in your **main hand** and any item in your **off-hand**, then **Shift + right-click air**.
  * **Wipe a Swab Clean:** Hold a used Scent Swab (with an empty off-hand) and **Shift + right-click air**.
* **How to Activate & Unlink:**
  * **Track with a Scent Swab:** **Right-click** (or **Shift + right-click**) your tamed Deadly Nadder or Nadder hybrid while holding a scented **Scent Swab** (the swab is not consumed).
  * **Direct Item/Block Search:** Put a **Rattle-Staff** in your **off-hand**, hold any item or block in your **main hand**, hold **Shift**, and **right-click** your Nadder.
  * **Cycle Quick Modes:** Put a **Rattle-Staff** in your **off-hand**, keep your **main hand empty**, hold **Shift**, and **right-click** your Nadder to cycle **Item / Block / Loot → Other Dragons → Players**.
  * **Clear / Unlink Tracked Scent:** **Shift + right-click** your Nadder while holding a **blank Scent Swab** to cancel the active trail and clear its memorized scent.

---

### Hideous Zippleback — Bond-Scaled Bonemeal Mist
* **How It Works:**
  * **Bond-Scaled Radius:** Releases a non-flammable growth mist over nearby crops, saplings, and bonemealable plants in a radius scaling from **5 blocks** up to **20 blocks** depending on your bond strength with the dragon.
  * **Paced Growth Cycle:** Once toggled ON, runs paced growth pulses (up to 12 plants per step every 1.5 seconds during an active window, followed by an 8-second rest) until toggled OFF.
* **How to Activate:**
  1. Order your tamed **Hideous Zippleback** (or Zippleback hybrid) to **Sit**.
  2. Equip a **Rattle-Staff** in your **off-hand**.
  3. Keep your **main hand empty**, hold **Shift**, and **right-click** the sitting Zippleback to toggle the mist cycle **ON** or **OFF**.

---

### Whispering Death — Deep-Earth Seismic Sonar & Burrow Burst
* **How It Works:**
  * **Subterranean X-Ray Sonar:** Scans a **40 × 28 × 40** volume through solid stone for **12 seconds**, highlighting detected targets with 3D X-ray outlines and seismic tremor lines across three modes:
    1. **Ore Veins:** Groups and highlights the top 8 closest/richest ore veins (color-coded by ore tier).
    2. **Hidden Caverns & Pockets:** Detects enclosed underground caves and lava/water pockets behind stone walls.
    3. **Dungeons, Spawners & Loot Vaults:** Locates hidden monster spawners, trial spawners, and dungeon/mineshaft/ancient city loot chests.
  * **Riding Burrow Burst:** Launches a **4-second** high-speed tunnel-digging burst in the direction you are looking while mounted, breaking dirt, standard stone, and ores (followed by a 6-second recharge).
* **How to Activate:**
  * **Cycle Sonar Modes:** Put a **Rattle-Staff** in your **off-hand**, keep your **main hand empty**, hold **Shift**, and **right-click** your tamed Whispering Death or Whispering Death hybrid.
  * **Filter Specific Ore:** Hold any ore block or raw/smelted mineral in your **main hand** while **Shift + right-clicking** with the off-hand Rattle-Staff.
  * **Start Burrow Burst:** **Mount** your Whispering Death, hold a **Rattle-Staff** in your **off-hand**, hold **Shift**, and **right-click** while looking in the direction you want to dig.