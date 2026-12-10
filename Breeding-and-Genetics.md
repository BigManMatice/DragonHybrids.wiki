# Breeding & Genetics

Complete technical and player guide to **DragonHybrids** genetics (`DragonGeneticsData`), covering diploid alleles (`A` / `a`), polygenic stat blocks, multi-generation mutations, inbreeding depression, cross-species hybridization, gene dominance weights, Apex variants, Stage I–V growth scaling, and the **Dragon Genetic Lens** inspector GUI[cite: 1].

---

## 1. Cross-Species Pairing, Egg Hatching & Lineages
- **Same-Species & Cross-Species Genetics (`DragonGeneticsData`):** Diploid polygenic genetics apply to both purebred same-species pairings and cross-species hybrid pairings[cite: 1].
- **Cross-Species Unlock (`BreedingMixin`):** Unlocks cross-species courtship, egg laying, and force-breeding between compatible dragon species when `enableCrossBreeding` is `true` (paired via the **Dragonbond Journal** `J`, `Wander` mode, and feeding each parent's favorite food or using a **Dragon Feeder**)[cite: 1].
- **Egg-to-Hatch Transfer (`DragonEggMixin`):** Stamps mother species, father species, resolved body species, diploid alleles, recessive carrier genes, and generation onto the laid `DragonEgg` and transfers the full genetic and hybrid profile onto the hatchling when it spawns[cite: 1].
- **Multi-Generation Lineages (`Gen 1`, `Gen 2+`):** When `allowHybridOffspringToBreed` is enabled, existing hybrids and selective-bred purebreds can breed to produce `Gen 2` and higher lineages (`HybridHelper.computeNextGeneration`), syncing full genetic and visual data across world reloads (`HybridSyncEvents`)[cite: 1].

---

## 2. Diploid Alleles (`A` vs `a`) & Polygenic Stat Blocks
Every dragon carries **paired diploid alleles** scored from **`0` to `100`** across **6 heritable polygenic traits**[cite: 1]:

- **Dominant Allele (`A` — Gold Pill):** The primary expressed gene copy (`0–100`). It carries the largest weight when calculating the dragon's live stat multiplier[cite: 1].
- **Recessive Allele (`a` — Lavender Pill):** The secondary carrier gene copy (`0–100`). Even when `a` is numerically higher than `A`, it contributes less to the parent's current stats—but can be passed down to offspring as their dominant `A` gene[cite: 1].
- **10-Block Segmented Meters (`■ = 10%`):** Each trait displays 10 pixel blocks representing `0%–100%` of that trait's maximum genetic potential[cite: 1].

| Stat Block | Live Stat Affected | Maximum Genetic Bonus (at 10/10 Blocks) |
| :--- | :--- | :--- |
| **VITALITY** | Max Health (`HP`) | Up to **+125% Max Health**[cite: 1] |
| **BITE** | Melee Attack Damage (`DMG`) | Up to **+135% Melee Attack Damage**[cite: 1] |
| **BREATH** | Ranged Breath & Special Ability Power | Up to **2.10× Breath & Ability Damage** (+ higher fuel capacity)[cite: 1] |
| **ARMOR** | Natural Scale Armor & Toughness | Up to **+16.0 Armor** & **+6.0 Toughness** (before equipping Dragon Armor)[cite: 1] |
| **MOBILITY** | Ground & Flight Movement Speed | Up to **+45% Speed**[cite: 1] |
| **STAMINA** | Breath Fuel & Stamina Efficiency | Up to **+60% Stamina Efficiency**[cite: 1] |

---

## 3. Multi-Generation Stacking, Mutations & Inbreeding
- **Selective Inheritance:** Offspring inherit paired alleles drawn from both parents' `A` and `a` gene pools with a selective-breeding surplus boost when strong parents are paired[cite: 1].
- **Beneficial Mutations:** During breeding, each of the 6 traits has a **20% chance to roll a positive mutation**, adding **`+3` to `+9` gene points** directly to the offspring's allele value—allowing multi-generation bloodlines to climb from baseline wild stats (`45–60` alleles / 5–6 blocks) up to maxed `95–100` alleles (10/10 blocks)[cite: 1].
- **Inbreeding Depression (`OUTBRED` vs `INBRED`):**
  - **`OUTBRED` (Green Badge):** Unrelated parents (`0%` inbreeding). No stat penalties are applied[cite: 1].
  - **`INBRED XX%` (Red Badge):** Pairing closely related dragons (siblings sharing parents or direct parent-child pairs) raises the **Inbreeding Coefficient**, penalizing overall genetic scores and live stats[cite: 1].
- **Bloodline Grades (`F` → `APEX`):** A dragon's overall genetic score (`0%–100%` across all 6 polygenic traits, minus any inbreeding penalty) assigns its **Bloodline Grade** badge (`F`, `D`, `C`, `B`, `A`, `S`, `S+`, `APEX`)[cite: 1].

---

## 4. Independent Trait Rolls, Recessive Carriers & Gene Dominance
When a hybrid spawns or hatches, three core traits are rolled **independently** using each parent's configured gene dominance weight and `geneDominanceExponent` (default `1.25`)[cite: 1]:

1. **Body Build (`resolvedSpecies`):** Determines the base skeleton/rig, hitbox, favorite food, and movement profile (also factored by `motherSpeciesBias`, default `1.05`)[cite: 1].
2. **Fire / Ranged Breath (`breathSpecies`):** Determines which `bookofdragons` breath attack `OmniAttackHandler` uses—even if the body belongs to the other parent[cite: 1].
3. **Special Move (`abilitySpecies`):** Determines which secondary `FaunaAbility` the hybrid activates—including synced fire-coat (`Self-Immolation`) and `Lightning Shield` visuals across clients[cite: 1].
4. **Hidden Recessive Carrier Genes (`RECESSIVE (CARRIERS)` Card):** Any parent species, breath attack, or special ability that loses the dominant roll is stored in the offspring's hidden recessive carrier slots (`SPECIES`, `BREATH`, `ABILITY`) and can resurface in `Gen 2+` offspring[cite: 1].
5. **Dual Utility Inheritance:** Hybrids inherit the practical utility perks of both parent species (for example, a *Nightgronckle* can use both Night Fury **Cave Echo Sonar** and Gronckle **Mobile Smeltery / Tunnel Bore**)[cite: 1].

### Per-Species Gene Dominance Weights (`config/dragonhybrids-common.toml`)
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

## 5. Stats, Visuals & Apex Variants
- **Blended Stats & Scale:** Averages parent attributes with a configurable multiplicative hybrid vigor bonus (`hybridStatBonus`, default `+8%`) and blends physical scale with `hybridScaleVariance` (`0.06`), stacking cleanly on top of polygenic stat bonuses[cite: 1].
- **Visual Hybrid Cues:**
  - **Blended Coat Tint & Shimmer:** Blends parent colors (`enableTintBlending`) and applies subtle two-parent iridescence[cite: 1].
  - **3D Donor Tail Grafting & Horn/Crest Cues:** Attaches the secondary parent's actual compiled 3D tail geometry (`enableTailGrafting`) with synced tail animations and hybrid head horn/crest cues[cite: 1].
  - **Portmanteau Species Names:** Displays blended species names (for example, *Nightfury + Deadlynadder* → **Nightnadder**) in the Inspector GUI, entity tooltips, Dragon Bonds (`J`), and the Book of Dragons while keeping un-renamed floating nameplates clean until nicknamed[cite: 1].
- **Apex Hybrids:** Apex hybrids feature increased Titan scale (`+22%`), boosted combat attributes (`+25%` HP, `+30%` Damage, `+20%` Armor), golden-prismatic visual cues, **Elemental Overcharge** on hits, and **Alpha Pack Rally** for nearby dragons[cite: 1].

---

## 6. Growth Stages (Stage I – Stage V)
All dragons progress through **5 Growth Stages** (`0` to `72,000 Growth XP`) via passive aging, riding, combat, hand-feeding (`+350 XP` standard food / `+900 XP` favorite food), and DragonBond leveling[cite: 1]:

| Stage | Growth Tier | Growth XP | Base Max HP | Ability / Breath Mult | Armor / Toughness | Scale Mult |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **Stage I** | Hatchling (*Tiny Tooth*) | `0 – 14,399` | **20 HP** | `1.00×` | `+0` ARM / `+0` TGH | `0.65×`[cite: 1] |
| **Stage II** | Juvenile (*Short Wing*) | `14,400 – 32,399` | **95 HP** | `1.65×` | `+4` ARM / `+1` TGH | `0.85×`[cite: 1] |
| **Stage III** | Sub-Adult (*Broad Wing*) | `32,400 – 50,399` | **210 HP** | `2.50×` | `+9` ARM / `+3` TGH | `1.05×`[cite: 1] |
| **Stage IV** | Adult (*Elder Wing*) | `50,400 – 66,239` | **350 HP** | `3.60×` | `+15` ARM / `+6` TGH | `1.28×`[cite: 1] |
| **Stage V** | Ancient (*Titan Wing*) | `66,240 – 72,000` | **500 HP** | `5.00×` | `+22` ARM / `+10` TGH | `1.55×`[cite: 1] |

*(Polygenic stat blocks, hybrid vigor, and Apex bonuses multiply on top of the dragon's current Growth Stage stats[cite: 1].)*

---

## 7. Dragon Genetic Lens & Inspector UI
- **Crafting:** `2 Gold Ingots + 1 Amethyst Shard + 1 Stick` (or grab from the **Dragon Hybrids** creative tab)[cite: 1].
- **How to Inspect:** **Right-click any dragon** with the **Dragon Genetic Lens**, or look at a dragon and run `/dragonhybrids inspect`[cite: 1].
- **Inspector Screen (`DragonGeneticsScreen`):**
  - **Header Bar:** Shows the dragon's name, gender (`♀ FEMALE` / `♂ MALE`), portmanteau species, **Bloodline Grade & Generation** (`GEN 1 [C • 53%]`), **Stage I–V** pips, **Bond Level**, **Outbred/Inbred** badge, and **Physical Scale**[cite: 1].
  - **Polygenic Stat Blocks:** Displays live stat values, `A` (Dominant) and `a` (Recessive) allele pills, and 10-block meters for `VITALITY`, `BITE`, `BREATH`, `ARMOR`, `MOBILITY`, and `STAMINA`[cite: 1].
  - **Trait Cards & Hover Tooltips:** Separates **DOMINANT (EXPRESSED)** traits, **MORPHOLOGY** (`BODY` & `TAIL`), **RECESSIVE (CARRIERS)**, and **PARENTS**, with full hover tooltips on every badge, stat bar, and lineage pill[cite: 1].