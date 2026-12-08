# DragonHybrids Wiki

**DragonHybrids** (`dragonhybrids`, NeoForge 1.21.1) adds multi-generation cross-species dragon breeding, independent breath and special-move inheritance, gene dominance weights, Apex hybrid variants, visual hybrid cues, and practical dragon utilities.

## Wiki Pages
- **[Breeding & Genetics](Breeding-and-Genetics)** — Cross-species pairing, multi-generation lineages (`Gen 1`, `Gen 2+`), gene dominance, and Apex hybrids.
- **[Dragons, Abilities & Utilities](Dragons-Abilities-and-Utilities)** — Complete breakdown of all 10 dragon species, their breath IDs, special abilities, hybrid inheritance, and cave/utility behaviors.
- **[Configuration & Commands](Configuration-and-Commands)** — Every setting in `config/dragonhybrids-common.toml`, `/dragonhybrids` admin commands, and `/teammates` protection commands.
- **[Dragon Armor](Dragon-Armor)** — Multi-stage scale forging, optional Create recipes, species attunement, and equipped scale damage mitigation.

---

## Quick Start
1. **Cross-Species Breeding:** Pair two opposite-gender dragons of different species with breeding enabled and their bond threshold met (`BreedingMixin`), then feed their favorite foods to lay a hybrid egg.
2. **Hatching & Lineages:** When the egg hatches (`DragonEggMixin`), the hatchling inherits blended stats, scale, coat tint, and independent rolls for **Body Build**, **Fire Breath**, and **Special Move**, incrementing its generation (`Gen 1`, `Gen 2`, etc.).
3. **Visual Cues & Naming:** Hybrids automatically receive portmanteau species names (such as *Nightnadder*, *Nightmarefury*, or *Gronckleback*), blended coat tints, head horn/crest cues, and secondary-parent tail grafting.