# Dragons, Abilities & Utilities

## 1. Species Breath Attacks, Special Moves & Gene Weights
Every dragon species in **DragonHybrids** has a unique default **Gene Dominance Weight**, a **Ranged Breath Attack** (`OmniAttackHandler`), and an inheritable **Special Ability** (`FaunaAbility`)[cite: 1, 3]:

| Species (`bookofdragons:*`) | Gene Weight | Ranged Breath (`attack_id`) | Inheritable Special Ability |
| :--- | :---: | :--- | :--- |
| **Night Fury** (`nightfury`) | `1.50` | `bookofdragons:fury_bolt` (Plasma blast)[cite: 3] | `LightningStrikeAbility` (Lightning strike)[cite: 3] |
| **Skrill** (`skrill`) | `1.38` | `bookofdragons:lightning_beam` (Lightning stream)[cite: 3] | `LightningShieldAbility` (Electric shield + spark aura)[cite: 1, 3] |
| **Monstrous Nightmare** (`monstrousnightmare`) | `1.26` | `bookofdragons:standard_flame` (Continuous flame stream)[cite: 3] | `SelfImmolationAbility` (Fire coat + flame particles & light)[cite: 1, 3] |
| **Whispering Death** (`whisperingdeath`) | `1.18` | `bookofdragons:whispering_fire` (Concentric fire rings)[cite: 3] | Species secondary ability (`FaunaAbility`)[cite: 3] |
| **Hideous Zippleback** (`hideouszippleback`) | `1.10` | `bookofdragons:gas_breath` (Flammable gas cloud)[cite: 3] | `GasIgniteAbility` (Spark/gas detonation)[cite: 3] |
| **Deadly Nadder** (`deadlynadder`) | `1.00` | `bookofdragons:precise_beam` (Magnesium flame beam)[cite: 3] | `SpikeBarrageAbility` (Tail spike volley)[cite: 1, 3] |
| **Gronckle** (`gronckle`) | `0.92` | `bookofdragons:magmaball` (Lava/magma projectile)[cite: 3] | Species secondary ability (`FaunaAbility`)[cite: 3] |
| **Speed Stinger** (`speedstinger`) | `0.82` | `bookofdragons:melee_only` (Melee-focused)[cite: 3] | `StingAbility` (Paralytic tail sting)[cite: 3] |
| **Terrible Terror** (`terribleterror`) | `0.68` | `bookofdragons:terror_flame` (Focused firebolt)[cite: 3] | Species secondary ability (`FaunaAbility`)[cite: 3] |
| **Hobgobbler** (`hobgobbler`) | `0.58` | `bookofdragons:flaming_drool` (Short-range fire)[cite: 3] | Species secondary ability (`FaunaAbility`)[cite: 3] |

---

## 2. How Hybrids Combine Abilities
* **Cross-Body Compatibility:** A hybrid can fire any parent's `attack_id` (such as a Night Fury body firing `standard_flame` or `magmaball`, with automatic stream fuel initialization and attack-ID lock via `OmniAttackHandlerMixin`)[cite: 1, 3].
* **Cross-Body Special Moves & Visual Sync:**
  * **`SelfImmolationAbility`:** Ignites non-Nightmare hybrids with `NIGHTMARE_JACKET_FLAME` particles, emissive fire coat rendering, and dynamic light, automatically extinguishing in water/rain or when toggled off[cite: 1, 3].
  * **`LightningShieldAbility`:** Syncs electric spark particles and shield state across clients on non-Skrill hybrids (`DragonBaseTickMixin`)[cite: 1, 3].
  * **`SpikeBarrageAbility`:** Adapts tail-spike launch origin and orientation to any hybrid's rear tail tip (`SpikeBarrageAbilityMixin`)[cite: 1, 3].

---

## 3. Dragon Utilities & Cave Companion Mode

### Cave Lantern & Hazard/Ore Alerts (All Dragons)
* **Toggle Cave Lantern Mode:** Press your Cave Lantern keybind (`CaveLanternKeyHandler`) to toggle Cave Lantern Mode on your ridden or nearest tamed dragon within 24 blocks[cite: 1, 2].
* **Dynamic Mouth Light & Close Follow:** Emits dynamic light (`LightScribe`) ahead of the dragon with subtle fire crackle audio and flame particles while keeping the dragon following closely in caves (`<= 3.5` blocks, teleporting if `> 16` blocks) and preventing cave-wall suffocation[cite: 2].
* **Underground Scouting Alerts:** While underground in Cave Lantern Mode, your dragon scans nearby caves and alerts you in chat with audio cues when it spots:
  * **Hostile Mobs** within 12 blocks (red warning + growl)[cite: 2]
  * **Exposed High-Tier Ores** (Diamond, Emerald, Ancient Debris) within 8 blocks (aqua alert + chime)[cite: 2]
  * **Nearby Lava** within 8 blocks (gold warning + hiss)[cite: 2]

### Shoulder Perching (Small Dragons Only)
* **Eligible Species:** **Terrible Terror**, **Hobgobbler**, and small dragons (`width <= 0.85`)[cite: 2].
* **How to Perch:** Right-click a tamed small dragon with an **empty main hand** (without crouching) while it is **Following** (not sitting)[cite: 2].
* **Two-Shoulder Limit & Dismount:** You can carry up to **2** small dragons at once (**1 on the left shoulder, 1 on the right shoulder**)[cite: 2]. Both sit on your shoulders, keep Cave Lantern dynamic light active if enabled, and dismount when you **Shift + Right-Click air** with an empty hand[cite: 2].

# DragonHybrids — Species Abilities & Utilities Reference

Detailed guide to how **Night Fury**, **Monstrous Nightmare**, **Gronckle**, **Deadly Nadder**, and **Hideous Zippleback** (and their hybrids) work in **DragonHybrids** (`dragonhybrids`, NeoForge 1.21.1), including activation controls, mechanics, and tuning details[cite: 1, 2, 3, 4].

---

## 1. Night Fury — Cave Echo & Sonar Pulse (`NightFuryUtilityHandler`)

### How It Works
* **Cave & Night Detection:** Scans caves and low-light areas (such as dark caves or at night) around a tamed **Night Fury** or Night Fury hybrid (`NightfuryEntity` or hybrids carrying Night Fury genetics)[cite: 1, 2, 4].
* **Target & Drop Highlighting:** Pulses particles and applies a brief **Glowing** outline to nearby threats/hostiles (such as zombies, skeletons, creepers) and dropped items (`ItemEntity`) within scan range (e.g., 28-block radius, 10-second glow duration)[cite: 2, 4].
* **Cave Sonar / Reverse-Blindness & Echo Pulse:** Broadcasts `NightFuryEchoPulsePayload` (`HybridNetwork`) when the echo pulse triggers so nearby players see the cave/passage sonar effect and pulse feedback without frame hitches or pauses[cite: 1, 2].
* **Anti-Flee Behavior:** Clears active panic/flee navigation or avoid-entity goals near hostile mobs (`Enemy`) during `tickServer` so your Night Fury or Night Fury hybrid does not flee instead of scanning/standing its ground[cite: 4].

### How to Activate
* **Automatic Pulse:** Triggers periodically (for example, every ~80 ticks / ~4 seconds) when following/active in caves or low light near mobs or item drops[cite: 4].
* **Manual Pulse:** Equip a **Rattle-Staff** in your **off-hand**, keep your **main hand empty**, hold **Shift**, and **right-click** your tamed Night Fury or Night Fury hybrid (with cooldown protection)[cite: 1, 2, 4].

---

## 2. Monstrous Nightmare Smoking & Gronckle Cooking / Bore

### Monstrous Nightmare (`NightmareUtilityHandler`)
* **Food Smoking Queue:** Right-click a tamed **Monstrous Nightmare** (`MonstrousnightmareEntity`) or Nightmare hybrid while holding a food item to resolve a smoking recipe (or smelting fallback) and queue items (1 per click, or the full held stack when holding **Shift**), then periodically spit out cooked food with smoke/flame particles and sounds[cite: 2].
* **Furnace / Blast Furnace / Smoker Speedup:** Periodically advances active cooking progress (`cookingProgress`) on nearby cooking block entities (`AbstractFurnaceBlockEntity`) while keeping it safely below completion so normal recipe/XP completion fires cleanly with ember particles[cite: 2].
* **Sponge Drying:** Converts nearby wet sponges (`Blocks.WET_SPONGE`) into dry sponges (`Blocks.SPONGE`) with cloud/flame particles and extinguish sound without igniting surrounding wood[cite: 2].

### Gronckle (`GronckleUtilityHandler`)
* **Mobile Smeltery:** Feed smeltable items (ores/raw ores, blocks, or valid items) to queue smelting—each ore/raw ore can return **1–3 ingots** (and raw ore blocks **9–27 ingots**), spitting out results on a paced cycle (with confirmation prompts on tool/gear items like pickaxes)[cite: 2].
* **3×4 Tunnel Bore:** Carves a **3-wide × 4-tall** tunnel ahead while riding or walking, skipping valuable ores and protected blocks[cite: 2].

### How to Activate
* **Gronckle Bore:** Toggle via **B** (when wired), **right-click with a pickaxe**, or **Shift + right-click with an empty main hand and Rattle-Staff in off-hand** (cycling modes)[cite: 2, 4].
* **Gronckle Smelting:** **Right-click** with a smeltable item (or **Shift + right-click** to queue a stack)[cite: 2].
* **Nightmare Smoking:** **Right-click** a tamed Nightmare or Nightmare hybrid while holding a food item (or **Shift + right-click** to queue the held stack)[cite: 2].

---

## 3. Deadly Nadder — Scent & Tracking Search (`DeadlynadderUtilityHandler`)

### How It Works
* **Eligible Dragons:** Any tamed `DeadlynadderEntity` or hybrid with Nadder genetics (`motherSpecies`, `fatherSpecies`, `abilitySpecies`, or `breathSpecies`) owned by the interacting player[cite: 1].
* **Search & Tracking Modes (`TrackMode`):**
  * **Sample Item / Block / Smelting / Mob Loot Search:** When **Shift + right-clicking** with a **Rattle-Staff in your off-hand** and an **item or block in your main hand**, searches within range for matching dropped `ItemEntity` stacks, placed blocks (`block.asItem()` or block drops), smelting sources (`RecipeType.SMELTING`), or mob loot tables[cite: 1].
  * **Empty Main-Hand Mode Cycling:** When **Shift + right-clicking** with a **Rattle-Staff in your off-hand** and an **empty main hand**, cycles through:
    1. **Item / Block / Loot** (defaults to Leather if no sample is selected)[cite: 1]
    2. **Other Dragons** (closest other `DragonBase` in range)[cite: 1]
    3. **Players** (closest other non-spectator `Player` in range)[cite: 1]
* **Particle Scent Trail & Feedback:** Draws a `DustParticleOptions` trail (shifting from cool blue when far to bright gold as you get closer) plus `ParticleTypes.GLOW` sparkles, applies **Glowing** to matched entities, turns the Nadder toward the target, plays chime/audio cues, and shows an action-bar status message[cite: 1].
* **Unlinking / Clearing Scent:** Wipe a scented **Scent Swab** item by holding it in your **main hand** with an **empty off-hand** and **Shift + right-clicking air**, or clear a Nadder's tracked scent/trail when configured with a blank Scent Swab interaction[cite: 1].

### How to Activate
1. Put a **Rattle-Staff** in your **off-hand**[cite: 1].
2. Hold **Shift** and **right-click** your tamed Deadly Nadder or Nadder hybrid—either with a **target item/block in your main hand** to search for that item/source, or with an **empty main hand** to cycle between Item/Loot, Other Dragons, and Players (enforces a 20-tick cooldown)[cite: 1].

---

## 4. Hideous Zippleback — Bonemeal Mist Cycle (`ZipplebackUtilityHandler`)

### How It Works
* **Bond-Scaled Radius:** Scales the mist radius between `MIN_RADIUS` (`4`) and `MAX_RADIUS` (`11`) based on resolved bond strength (`resolveBondStrength`, clamped `0.0`–`1.0`)[cite: 1].
* **Infinite Loop With 20-Second Wait & Single Grow Step:** Once toggled ON, stays active continuously until toggled OFF (or the dragon dies/is removed/leaves the level), waiting **400 ticks (20 seconds)** between steps, running **1 bonemeal growth step** on eligible `BonemealableBlock` plants in range, and returning to the 20-second wait[cite: 1].
* **Visual & Audio Cues:** Spawns `HAPPY_VILLAGER` and `CAMPFIRE_COSY_SMOKE` mist particles across the radius and plays dragon fireball/bone meal sounds with an action-bar readout of radius and plants grown[cite: 1].

### How to Activate
1. Make sure your tamed **Hideous Zippleback** (or Zippleback hybrid) is **ordered to sit** (`isOrderedToSit()`)[cite: 1].
2. Equip a **Rattle-Staff** in your **off-hand**[cite: 1].
3. Keep your **main hand empty**, hold **Shift**, and **right-click** the sitting Zippleback to toggle the mist cycle ON or OFF (with a 30-tick cooldown)[cite: 1].