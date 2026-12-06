# DragonHybrids — Configuration & Commands Reference

Reference for **DragonHybrids** (`dragonhybrids`, NeoForge 1.21.1) configuration options and chat/debug commands[cite: 1, 4].

---

## 1. Configuration (`config/dragonhybrids-common.toml`)

DragonHybrids registers its common config under `dragonhybrids-common.toml`[cite: 1, 4]. If you change default options in code, delete `run/config/dragonhybrids-common.toml` (or `config/dragonhybrids-common.toml`) before launching so NeoForge regenerates the file cleanly.

### `[breeding]`
| Key | Default | Description |
| :--- | :--- | :--- |
| `enableCrossBreeding` | `true` | Enables cross-species breeding between different dragon species via DragonBond. |
| `allowHybridOffspringToBreed` | `true` | Allows existing hybrid dragons to breed and produce multi-generation (`Gen 2+`) offspring. |
| `motherSpeciesBias` | `1.05` | Multiplier applied to the mother's gene weight when rolling body build (`1.0` = unbiased, `> 1.0` favors mother, `< 1.0` favors father). |
| `geneDominanceExponent` | `1.25` | Exponent applied to species gene dominance weights when rolling body build, breath, and special moves (`1.0` = linear, higher = stronger dominance). |
| `blacklistedSpecies` | `[]` | List of entity IDs excluded from cross-species breeding (for example, `"bookofdragons:terrible_terror"`)[cite: 1]. |

### `[gene_dominance_weights]`
Each dragon species has its own gene strength weight (`0.05`–`20.0`) affecting body build, breath, and special move inheritance rolls[cite: 1]:

| Species Key | Default Weight | Notes |
| :--- | :--- | :--- |
| `nightfury` | `1.50` | Highest Strike-class gene dominance[cite: 1] |
| `skrill` | `1.38` | High Strike-class dominance[cite: 1] |
| `monstrousnightmare` | `1.26` | Stoker-class dominance[cite: 1] |
| `whisperingdeath` | `1.18` | Subterranean dominance[cite: 1] |
| `hideouszippleback` | `1.10` | Twin-head dominance[cite: 1] |
| `deadlynadder` | `1.00` | Baseline[cite: 1] |
| `gronckle` | `0.92` | Heavy-plate/Boulder genes[cite: 1] |
| `speedstinger` | `0.82` | Pack-runner genes[cite: 1] |
| `terribleterror` | `0.68` | Recessive small-frame genes[cite: 1] |
| `hobgobbler` | `0.58` | Most recessive small-frame genes[cite: 1] |

### `[traits_and_visuals]`
| Key | Default | Description |
| :--- | :--- | :--- |
| `hybridStatBonus` | `0.08` | Multiplicative hybrid vigor bonus applied to blended Max Health, Attack Damage, and Armor (e.g., `0.08` = `+8%`)[cite: 1]. |
| `hybridScaleVariance` | `0.06` | Maximum random scale variance (`+/-`) applied on top of blended parent scale[cite: 1]. |
| `enableTintBlending` | `true` | Applies blended tinting on client render when parent species differ[cite: 1]. |
| `enableTailGrafting` | `true` | Toggles secondary-parent tail grafting on hybrid renderers[cite: 1]. |

---

## 2. Commands Reference

All `/dragonhybrids` commands require permission level `2` (OP / cheats enabled in singleplayer or server)[cite: 1].

### `/dragonhybrids dump`
Inspects the nearest `DragonBase` entity within **24 blocks**[cite: 1].

* **Usage:** `/dragonhybrids dump`[cite: 1]
* **Output includes:**
  * Entity UUID, base species, and hybrid portmanteau species name[cite: 1]
  * DragonBond gender, bond level, and breeding toggle state[cite: 1]
  * Lineage string and generation[cite: 1]
  * Scale multiplier and blended RGB tint hex value[cite: 1]

### `/dragonhybrids spawn`
Spawns a hybrid dragon directly for testing[cite: 1]. Species arguments tab-complete `bookofdragons` entity IDs[cite: 1].

* **Gen 1 hybrid:**
  ```mcfunction
  /dragonhybrids spawn bookofdragons:nightfury bookofdragons:deadlynadder