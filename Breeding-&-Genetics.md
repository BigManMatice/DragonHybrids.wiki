# Breeding & Genetics

## 1. Cross-Species Pairing & Egg Hatching
* **Cross-Species Unlock (`BreedingMixin`):** Unlocks cross-species courtship, egg laying, and force-breeding between compatible dragon species when `enableCrossBreeding` is `true`.
* **Egg-to-Hatch Transfer (`DragonEggMixin`):** Stamps mother species, father species, resolved body species, and generation onto the laid `DragonEgg` and transfers the full hybrid profile onto the hatchling when it spawns.
* **Multi-Generation Lineages (`Gen 2+`):** When `allowHybridOffspringToBreed` is enabled, existing hybrids can breed to produce `Gen 2` and higher lineages (`HybridHelper.computeNextGeneration`), tracking lineage data across world reloads (`HybridSyncEvents`)[cite: 1, 3].

---

## 2. Independent Trait Rolls & Gene Dominance
When a hybrid spawns or hatches, three core traits are rolled **independently** using each parent's configured gene dominance weight and `geneDominanceExponent`[cite: 1, 3]:

1. **Body Build (`resolvedSpecies`):** Determines the base skeleton/rig, hitbox, and movement profile (also factored by `motherSpeciesBias`)[cite: 1, 3].
2. **Fire / Ranged Breath (`breathSpecies`):** Determines which `bookofdragons` breath attack `OmniAttackHandler` uses—even if the body belongs to the other parent[cite: 1, 3].
3. **Special Move (`abilitySpecies`):** Determines which secondary `FaunaAbility` the hybrid activates—including synced fire-coat and lightning-shield visuals across clients[cite: 1, 3].

---

## 3. Stats, Visuals & Apex Variants
* **Blended Stats & Scale:** Averages parent attributes with a configurable multiplicative hybrid vigor bonus (`hybridStatBonus`, default `+8%`) and blends physical scale with `hybridScaleVariance`[cite: 1].
* **Visual Hybrid Cues:**
  * **Blended Coat Tint & Shimmer:** Blends parent colors (`enableTintBlending`) and applies subtle two-parent iridescence[cite: 1, 3].
  * **Anatomical Tail Grafting & Horn/Crest Cues:** Attaches secondary-parent tail geometry (`enableTailGrafting`) and hybrid head horn/crest cues[cite: 1, 3].
  * **Portmanteau Species Names:** Displays blended species names (for example, *Nightfury + Deadlynadder* → **Nightnadder**) in entity tooltips, Dragon Bonds (`J`), and the Book of Dragons while keeping un-renamed floating nameplates clean until nicknamed[cite: 1, 3].
* **Apex Hybrids:** Apex hybrids feature increased Titan scale (`+22%`), boosted combat attributes (`+25%` HP, `+30%` Damage, `+20%` Armor), golden-prismatic visual cues, Elemental Overcharge on hits, and Alpha Pack Rally for nearby dragons[cite: 1, 3].