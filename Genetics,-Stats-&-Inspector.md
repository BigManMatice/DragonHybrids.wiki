# Genetics, Stats & Inspector

Complete reference for **DragonHybrids** diploid/polygenic genetics (`DragonGeneticsData`), multi-generation stat stacking, inbreeding, bloodline grades, growth stages, and the **Dragon Genetic Lens** GUI[cite: 1].

---

## 1. Diploid Alleles (`A` vs `a`) & Polygenic Stat Blocks
Every dragon carries **paired diploid alleles** (`0`–`100`) across **6 heritable traits**[cite: 1]:
- **Dominant Allele (`A` — Gold Pill):** The primary active gene copy (`0`–`100`) carrying the largest weight in the dragon's live stat multiplier[cite: 1].
- **Recessive Allele (`a` — Lavender Pill):** The secondary carrier gene copy (`0`–`100`). Even if `a` is numerically higher than `A`, it contributes less to the parent's current stats—but can pass to offspring as their dominant `A` allele[cite: 1].
- **10-Block Meters (`■ = 10%`):** Each block equals `10%` of that trait's maximum genetic potential[cite: 1]. Baseline or early-generation dragons typically sit around `5–6 / 10` blocks (`~45–60` alleles) and fill higher through selective breeding and mutations[cite: 1].

| Stat Block | Live Stat Affected | Max Genetic Bonus (at 10/10 Blocks) |
| :--- | :--- | :--- |
| **VITALITY** | Max Health (`HP`) | Up to **+125% Max Health**[cite: 1] |
| **BITE** | Melee Attack Damage (`DMG`) | Up to **+135% Melee Damage**[cite: 1] |
| **BREATH** | Ranged Breath & Special Ability Power | Up to **2.10× Breath & Ability Damage** (+ higher fuel capacity)[cite: 1] |
| **ARMOR** | Natural Scale Armor & Toughness | Up to **+16.0 Armor** & **+6.0 Toughness** (before equipping Dragon Armor)[cite: 1] |
| **MOBILITY** | Ground & Flight Movement Speed | Up to **+45% Speed**[cite: 1] |
| **STAMINA** | Breath Fuel & Stamina Efficiency | Up to **+60% Stamina Efficiency**[cite: 1] |

---

## 2. Stacking, Mutations, Inbreeding & Bloodline Grades
- **Selective Stacking & Mutations:** Breeding strong parents passes down high alleles with a selective-breeding surplus boost, plus a **20% chance per trait** for a positive mutation (**`+3` to `+9` gene points**) across successive generations[cite: 1].
- **Inbreeding (`OUTBRED` vs `INBRED`):**
  - **`OUTBRED`:** Unrelated parents (`0%` inbreeding) with no inbreeding penalty[cite: 1].
  - **`INBRED XX%`:** Related pairings (such as siblings or direct parent-child pairs) raise the **Inbreeding Coefficient**, applying stat penalties[cite: 1].
- **Bloodline Grades (`F` → `APEX`):** Overall genetic score (`0%–100%` across all 6 traits, minus inbreeding penalties) sets the bloodline badge (`F`, `D`, `C`, `B`, `A`, `S`, `S+`, `APEX`)[cite: 1].
- **Hybrid Vigor & Apex Variants:**
  - **Hybrid Vigor (`hybridStatBonus`, default `+8%`):** Multiplicative bonus on blended Max Health, Attack Damage, and Armor for cross-species hybrids[cite: 1].
  - **Apex Variants:** Feature Titan scale (`+22%`), boosted combat attributes (`+25%` HP, `+30%` Damage, `+20%` Armor), golden-prismatic visuals, **Elemental Overcharge** on hits, and **Alpha Pack Rally** for nearby dragons[cite: 1].

---

## 3. Growth Stages (Stage I – Stage V)
Dragons grow through **5 stages** (`0` to `72,000 Growth XP`) via aging, riding, combat, hand-feeding (`+350 XP` standard food / `+900 XP` favorite food), and DragonBond progression[cite: 1]:

| Stage | Growth Tier | Growth XP | Base Max HP | Ability / Breath Mult | Armor / Toughness | Scale Mult |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| **Stage I** | Hatchling (*Tiny Tooth*) | `0 – 14,399` | **20 HP** | `1.00×` | `+0` ARM / `+0` TGH | `0.65×`[cite: 1] |
| **Stage II** | Juvenile (*Short Wing*) | `14,400 – 32,399` | **95 HP** | `1.65×` | `+4` ARM / `+1` TGH | `0.85×`[cite: 1] |
| **Stage III** | Sub-Adult (*Broad Wing*) | `32,400 – 50,399` | **210 HP** | `2.50×` | `+9` ARM / `+3` TGH | `1.05×`[cite: 1] |
| **Stage IV** | Adult (*Elder Wing*) | `50,400 – 66,239` | **350 HP** | `3.60×` | `+15` ARM / `+6` TGH | `1.28×`[cite: 1] |
| **Stage V** | Ancient (*Titan Wing*) | `66,240 – 72,000` | **500 HP** | `5.00×` | `+22` ARM / `+10` TGH | `1.55×`[cite: 1] |

*(Polygenic stat blocks, hybrid vigor, and Apex bonuses multiply on top of the dragon's current Growth Stage stats[cite: 1].)*

---

## 4. Dragon Genetic Lens & Inspector UI
- **Crafting:** `2 Gold Ingots + 1 Amethyst Shard + 1 Stick` (or from the **Dragon Hybrids** creative tab)[cite: 1].
- **Opening the GUI:** **Right-click any dragon** with the **Dragon Genetic Lens**, or run `/dragonhybrids inspect` while looking at or standing near a dragon[cite: 1].
- **What You See:** The header shows name, gender, portmanteau species, generation & bloodline grade, Stage I–V pips, bond level, outbred/inbred badge, and scale; the left panel shows the 6 polygenic stat blocks (`A` and `a` alleles + 10-block meters); the right panel shows dominant traits, morphology (`BODY` & `TAIL`), recessive carriers, and parents with hover tooltips[cite: 1].