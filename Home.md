# DragonHybrids Wiki

Documentation for the **DragonHybrids** mod (`dragonhybrids`), covering cross-species dragon breeding, hybrid traits, visual cues, utilities, configuration, and commands[cite: 1, 2].

---

## 1. Cross-Species Breeding & Lineages
* **Cross-Species Pairing:** Enables breeding between different dragon species (`AnimalMixin`, `BreedGoalMixin`, and `BreedingMixin`), handling both direct hybrid offspring and egg-to-hatch lineage transfer (`DragonEggMixin`)[cite: 1].
* **Multi-Generation Lineages:** Tracks hybrid parents, generations (`Gen 1`, `Gen 2`, etc.), and lineage data across spawns, hatches, and world reloads (`HybridSyncEvents`)[cite: 1].
* **Gene Dominance & Blending:** Uses configurable per-species gene dominance weights and exponents to influence body proportions, scale multipliers, and inherited traits across hybrid pairs[cite: 1].

---

## 2. Hybrid Traits, Abilities & Visuals
* **Blended Appearance:** Applies blended coat tinting, scale adjustments, and portmanteau or lineage naming (`EntityTypeNameMixin`, `LivingEntityRendererMixin`, `EntityRenderDispatcherMixin`)[cite: 1].
* **Inherited Breath & Special Moves:** Allows hybrids to inherit breath attacks and secondary/special abilities from their parents, keeping `OmniAttackHandler` locked to the intended attack ID without duplicate breath effects (`OmniAttackHandlerMixin`, `SpikeBarrageAbilityMixin`)[cite: 1].
* **Visual State Sync:** Keeps visual states (such as fire-coat / immolation and other active hybrid states) synchronized between server and client (`HybridData`, `HybridNetwork`, `DragonBaseTickMixin`)[cite: 1].

---

## 3. Dragon Utilities
* **Cave Companion & Shoulder Perch:** Small dragons (`Terrible Terror` and `Hobgobbler`) can act as cave companions and perch on the player's shoulder to cast dynamic light hands-free underground with subtle fire/ember audio cues (`CaveLanternKeyHandler`, `ToggleCaveLanternPayload`, `DragonBaseTickMixin`)[cite: 2].
* **Species & Hybrid Utilities:** Supports practical dragon utilities—such as Gronckle / hybrid boring or smelting perks and Hideous Zippleback crop-mist growth—without interfering with normal base or crop safety[cite: 2].

---

## 4. Configuration (`dragonhybrids-common.toml`)
Configure **DragonHybrids** behavior in `dragonhybrids-common.toml`:
* **Dragon Namespaces & Blacklists:** Define recognized dragon namespaces (`dragonNamespaces`) and excluded species (`speciesBlacklist`) so `DragonCompat` identifies valid dragons properly[cite: 1].
* **Breeding & Genetics Rules:** Adjust cross-species breeding toggles, level/gender checks, gene dominance weights, blend exponents, and scale/tint settings[cite: 1].
* **NBT / Profile Keys:** Configure fallback NBT keys (such as `levelKeys`) when inspecting or resolving entity profiles[cite: 1].

---

## 5. Commands & Testing
* `/dragonhybrids dump` — Prints the nearest dragon's resolved entity info, hybrid lineage, scale, tint, inherited breath/ability, and NBT details for debugging[cite: 1].
* `/dragonhybrids spawn <parentA_id> <parentB_id> [generation] [breath_parent] [ability_parent]` — Spawns a hybrid dragon directly with optional generation and breath/ability overrides for fast testing[cite: 1].
* `/dragonhybrids spawn_apex <species1> <species2> ...` — Spawns an Apex hybrid variant[cite: 1].
* `/dragonhybrids make_apex` — Promotes the nearest eligible hybrid dragon to Apex status[cite: 1].