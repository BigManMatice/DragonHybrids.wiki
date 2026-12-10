# Breeding & Genetics

## 1. Cross-Species Pairing & Egg Hatching
- **Cross-Species Unlock (`BreedingMixin`):** Allows opposite-gender dragons of different species to court, breed, and lay eggs when `enableCrossBreeding` is `true`[cite: 1, 5].
- **Egg-to-Hatch Transfer (`DragonEggMixin`):** Stamps mother species, father species, resolved body species, and generation onto the laid `DragonEgg` and applies the hybrid profile when the dragon hatches[cite: 1, 5].
- **Multi-Generation Lineages (`Gen 2+`):** When `allowHybridOffspringToBreed` is enabled, hybrid dragons can breed to produce `Gen 2` and higher lineages (`HybridHelper.computeNextGeneration`) and sync across world reloads[cite: 1, 5].

---

## 2. Independent Trait Rolls & Gene Dominance
When a hybrid spawns or hatches, core traits roll using each parent's configured gene dominance weight, `geneDominanceExponent`, and `motherSpeciesBias`[cite: 1, 5]:
1. **Body Build (`resolvedSpecies`):** Determines the base skeleton/rig, hitbox, and movement profile[cite: 1, 5].
2. **Fire / Ranged Breath (`breathSpecies`):** Determines which `bookofdragons` breath attack `OmniAttackHandler` uses (including stream fuel handling via `OmniAttackHandlerMixin`)[cite: 1, 3, 5].
3. **Special Move (`abilitySpecies`):** Determines which secondary `FaunaAbility` the hybrid activates, with client aura syncing (`DragonBaseTickMixin`)[cite: 1, 3, 5].
  - **Gas Breath** pairs with **Gas Ignite** (`GasIgniteAbility`)[cite: 1, 3].
  - **Spike Barrage** (`SpikeBarrageAbility`) adapts to hybrid tail geometry/animation (`SpikeBarrageAbilityMixin`)[cite: 1, 3].

---

## 3. Stats, Visual Cues & Apex Dragons
- **Blended Stats & Scale:** Averages parent attributes with a multiplicative hybrid vigor bonus (`hybridStatBonus`, default `+8%`) and blends physical scale within `hybridScaleVariance`[cite: 1, 5].
- **Visual Cues & Portmanteau Names:**
  - **Coat Tint Blending:** Blends parent colors on render when `enableTintBlending` is `true`[cite: 1, 5].
  - **Tail Grafting:** Attaches secondary-parent tail geometry when `enableTailGrafting` is `true`[cite: 1, 3, 5].
  - **Portmanteau Names:** Combines parent species into names like *Nightnadder* or *Hideousnadder* across tooltips, Dragon Bonds (`J`), and Book of Dragons entries while keeping un-renamed floating nameplates clean until nicknamed[cite: 1, 5].
- **Wild & Bred Apex Dragons:** Apex dragons can appear naturally in the wild (`wildApexSpawnChance`), hatch from high-grade or multi-generation eggs (`hatchApexBaseChance`), or inherit from an Apex parent (`apexParentInheritChance`)[cite: 3, 4]. Apex dragons feature a Titan scale surge (`apexScaleBonus`), boosted combat attributes (`apexHealthBonus`, `apexDamageBonus`, `apexArmorBonus`, toughness, and knockback resistance), golden-prismatic `END_ROD` and `SOUL_FIRE_FLAME` particles, **Elemental Overcharge** on hits, **Wild Dragon Dominance** (wild non-Apex dragons will not aggro a rider mounted on an Apex dragon), and **Alpha Pack Rally** (`apexAuraRadius`) buffing nearby allied dragons[cite: 3, 4].