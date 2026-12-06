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

### Species Utility Perks
* **Gronckle (and Gronckle Hybrids):** `3x4x3` paced tunnel boring and mobile ore/block/gear smelting[cite: 2].
* **Hideous Zippleback (and Zippleback Hybrids):** Unignited gas mist accelerates nearby crop and sapling growth without damaging builds[cite: 1, 2].