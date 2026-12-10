# Breeding & Crossbreeding

How dragon breeding, cross-species pairing, multi-generation lineages, species gene dominance, independent trait inheritance, and visual cues work in **DragonHybrids** (NeoForge 1.21.1) alongside *Book of Dragons* and *Auroran's Dragonbond Util*[cite: 1, 7, 9].

---

## 1. Pairing & Egg Hatching
- **Same-Species & Cross-Species Unlock (`BreedingMixin`):** Unlocks courtship, egg laying, and force-breeding between opposite-gender dragons of different species when `enableCrossBreeding` is `true`[cite: 1].
- **How to Breed:**
  1. Open the **Dragonbond Journal** (`J`), enable breeding on two opposite-gender dragons (`♂` + `♀`), and make sure their bond level meets *Dragonbond*'s breeding threshold[cite: 1, 7].
  2. Set both dragons to **Wander** near each other[cite: 1, 7].
  3. Feed each parent its body species' favorite food to bring them into season and lay a fertilized egg[cite: 1, 7].
- **Egg-to-Hatch Transfer (`DragonEggMixin`):** Stamps mother species, father species, resolved body species, generation, and genetic tags onto the laid `DragonEgg`, transferring them onto the hatchling when it spawns[cite: 1].
- **Multi-Generation Lineages (`Gen 1`, `Gen 2+`):** When `allowHybridOffspringToBreed` is `true`, existing hybrids and selective-bred purebreds can breed to produce `Gen 2` and higher offspring (`HybridHelper.computeNextGeneration`), staying synced across world reloads[cite: 1].

---

## 2. Independent Trait Rolls & Recessive Carriers
When a hybrid spawns or hatches, core traits roll **independently** using each parent's configured gene dominance weight, `geneDominanceExponent` (default `1.25`), and `motherSpeciesBias` (default `1.05`)[cite: 1]:
1. **Body Build (`resolvedSpecies`):** Determines the primary body rig, movement profile, and favorite food[cite: 1].
2. **Ranged Breath (`breathSpecies`):** Determines which `bookofdragons` breath attack `OmniAttackHandler` uses—even if the body belongs to the other parent[cite: 1].
3. **Special Ability (`abilitySpecies`):** Determines which secondary `FaunaAbility` the hybrid activates, including synced `Self-Immolation` and `Lightning Shield` visuals across clients[cite: 1].
   - **Gas Breath** pairs with **Gas Ignite** (`GasIgniteAbility`)[cite: 1].
   - **Spike Barrage** (`SpikeBarrageAbility`) adapts to tail geometry and animation[cite: 1].
4. **Hidden Recessive Carriers:** Unexpressed parent species, breath attacks, or special abilities are stored as recessive carrier alleles and can resurface in `Gen 2+` offspring[cite: 1].
5. **Dual Utility Inheritance:** Hybrids can inherit practical utility perks from both parent species (for example, combining *Night Fury* cave sonar with *Gronckle* mobile smelting/boring)[cite: 1].

---

## 3. Per-Species Gene Dominance Weights
Default gene weights (`0.05`–`20.0`) in `config/dragonhybrids-common.toml` control how strongly each species competes during inheritance rolls[cite: 1]:

| Dragon Species | Class | Default Gene Weight | Ranged Breath Attack | Inheritable Special Ability |
| :--- | :--- | :---: | :--- | :--- |
| **Night Fury** | Strike | **`1.50`** | Plasma Blast | Lightning Strike[cite: 1] |
| **Skrill** | Strike | **`1.38`** | Lightning Stream | Lightning Shield[cite: 1] |
| **Monstrous Nightmare** | Stoker | **`1.26`** | Continuous Flame Stream | Self-Immolation (Fire Coat)[cite: 1] |
| **Whispering Death** | Boulder | **`1.18`** | Concentric Fire Rings | Subterranean / Species Special[cite: 1] |
| **Hideous Zippleback** | Mystery | **`1.10`** | Flammable Gas Cloud | Gas Ignition[cite: 1] |
| **Deadly Nadder** | Tracker | **`1.00`** | Magnesium Flame Beam | Spike Barrage[cite: 1] |
| **Gronckle** | Boulder | **`0.92`** | Lava / Magma Projectile | Boulder / Species Special[cite: 1] |
| **Speed Stinger** | Sharp | **`0.82`** | Melee-Focused | Paralytic Tail Sting[cite: 1] |
| **Terrible Terror** | Stoker | **`0.68`** | Focused Firebolt | Flame / Species Special[cite: 1] |
| **Hobgobbler** | Mystery | **`0.58`** | Short-Range Fire | Flame / Species Special[cite: 1] |

---

## 4. Portmanteau Names & Hybrid Visual Cues
- **Portmanteau Species Names:** Combines parent species into names like *Nightnadder*, *Nightmarefury*, or *Hideousnadder* across entity tooltips, Dragon Bonds (`J`), and the Book of Dragons while keeping un-renamed floating nameplates clean until nicknamed[cite: 1].
- **Coat Tint & Shimmer:** Blends parent colors (`enableTintBlending`) with subtle two-parent iridescence[cite: 1].
- **Tail Grafting & Head Cues:** Supports secondary-parent tail grafting (`enableTailGrafting`) and head horn/crest cues so hybrids stand out from purebreds[cite: 1, 11].