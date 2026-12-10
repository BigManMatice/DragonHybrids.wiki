# Configuration & Commands Reference

## 1. Configuration (`config/dragonhybrids-common.toml`)
Delete `config/dragonhybrids-common.toml` (or `run/config/dragonhybrids-common.toml`) after changing default config values so NeoForge regenerates a clean file[cite: 1, 3].

### `[breeding]`
| Key | Default | Description |
| :--- | :--- | :--- |
| `enableCrossBreeding` | `true` | Allows cross-species breeding between different dragon species[cite: 1, 3]. |
| `allowHybridOffspringToBreed` | `true` | Allows existing hybrids to breed and produce `Gen 2+` offspring[cite: 1, 3]. |
| `motherSpeciesBias` | `1.05` | Multiplier applied to the mother's gene weight when rolling body build (`1.0` = unbiased)[cite: 1, 3]. |
| `geneDominanceExponent` | `1.25` | Exponent applied to species gene dominance weights when rolling body, breath, and special moves[cite: 1, 3]. |
| `blacklistedSpecies` | `[]` | Entity IDs excluded from cross-species breeding (e.g., `"bookofdragons:terrible_terror"`)[cite: 1, 3]. |

### `[gene_dominance_weights]`
Default relative gene strength (`0.05`–`20.0`) per species[cite: 1, 3]:
- `nightfury = 1.50`[cite: 1, 3]
- `skrill = 1.38`[cite: 1, 3]
- `monstrousnightmare = 1.26`[cite: 1, 3]
- `whisperingdeath = 1.18`[cite: 1, 3]
- `hideouszippleback = 1.10`[cite: 1, 3]
- `deadlynadder = 1.00`[cite: 1, 3]
- `gronckle = 0.92`[cite: 1, 3]
- `speedstinger = 0.82`[cite: 1, 3]
- `terribleterror = 0.68`[cite: 1, 3]
- `hobgobbler = 0.58`[cite: 1, 3]

### `[traits_and_visuals]`
| Key | Default | Description |
| :--- | :--- | :--- |
| `hybridStatBonus` | `0.08` | Multiplicative hybrid vigor bonus on blended Max Health, Attack Damage, and Armor (`0.08` = `+8%`)[cite: 1, 3]. |
| `hybridScaleVariance` | `0.06` | Max random scale variance (`+/-`) applied on top of blended parent scale[cite: 1, 3]. |
| `enableTintBlending` | `true` | Enables blended coat tinting on hybrid renderers[cite: 1, 3]. |
| `enableTailGrafting` | `true` | Enables secondary-parent tail grafting on hybrid renderers[cite: 1, 3]. |

### `[apex_dragons]`
| Key | Default | Description |
| :--- | :--- | :--- |
| `enableApexDragons` | `true` | Enables wild and bred Apex dragons. |
| `wildApexSpawnChance` | `0.045` | Chance (`0.0`–`1.0`) for a wild dragon to spawn as an Apex dragon (`1.35x` at night or during thunder). |
| `hatchApexBaseChance` | `0.08` | Base chance (`0.0`–`1.0`) for an egg to hatch as an Apex dragon (scaled by generation and genetics). |
| `apexParentInheritChance` | `0.45` | Chance (`0.0`–`1.0`) for an egg from an Apex parent to inherit Apex status. |
| `apexHealthBonus` | `0.35` | Multiplicative Max Health bonus on Apex dragons (`0.35` = `+35%`). |
| `apexDamageBonus` | `0.35` | Multiplicative Melee & Elemental Overcharge damage bonus on Apex dragons (`0.35` = `+35%`). |
| `apexArmorBonus` | `0.25` | Multiplicative Armor bonus on Apex dragons (`0.25` = `+25%`). |
| `apexScaleBonus` | `0.24` | Multiplicative physical scale bonus on Apex dragons (`0.24` = `+24%`). |
| `apexAuraRadius` | `24.0` | Radius in blocks for the Apex Alpha Pack Rally aura (`Strength`, `Speed`, `Resistance` for nearby allies). |

---

## 2. Commands Reference

### Player Commands (No OP Required)
- **`/teammates add <player>` | `remove <player>` | `list` | `clear`:** Manages your persistent teammate list so your tamed dragons do not target or harm trusted players[cite: 4].
- **`/watchlist add <ore_block>` | `remove <ore_block>` | `list` | `clear`** (also under `/dragonhybrids watchlist`): Customizes which ores your dragon alerts you to underground[cite: 4, 6].

### Admin & Debug Commands (Permission Level `2` / OP)
- **`/dragonhybrids dump`:** Inspects the nearest dragon within **24 blocks**[cite: 1, 3].
- **`/dragonhybrids spawn <mother_species> <father_species> [generation] [breath_parent] [ability_parent]`:** Spawns a hybrid dragon with optional generation and breath/ability overrides[cite: 1, 3].
- **`/dragonhybrids spawn_apex <species1> [species2] [generation]`:** Spawns a purebred Apex dragon (single species) or hybrid Apex dragon (two species).
- **`/dragonhybrids make_apex`:** Awakens the dragon you are looking at (or nearest within **24 blocks**) into an Apex dragon.
- **`/dragonhybrids bore`:** Toggles Gronckle boring behavior[cite: 4, 6].