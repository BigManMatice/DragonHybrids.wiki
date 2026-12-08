# Configuration & Commands Reference

## 1. Configuration (`config/dragonhybrids-common.toml`)
Delete `config/dragonhybrids-common.toml` (or `run/config/dragonhybrids-common.toml`) after updating defaults so NeoForge regenerates a clean file[cite: 1, 3].

### `[breeding]`
| Key | Default | Description |
| :--- | :--- | :--- |
| `enableCrossBreeding` | `true` | Enables cross-species breeding between different dragon species[cite: 1, 3]. |
| `allowHybridOffspringToBreed` | `true` | Allows hybrid dragons to breed and produce `Gen 2+` offspring[cite: 1, 3]. |
| `motherSpeciesBias` | `1.05` | Multiplier applied to the mother's gene weight when rolling body build (`1.0` = unbiased)[cite: 1, 3]. |
| `geneDominanceExponent` | `1.25` | Exponent applied to gene dominance weights when rolling body, breath, and special moves[cite: 1, 3]. |
| `blacklistedSpecies` | `[]` | Entity IDs excluded from cross-species breeding (e.g., `"bookofdragons:terrible_terror"`)[cite: 1, 3]. |

### `[gene_dominance_weights]`
Configurable per-species gene strength (`0.05`–`20.0`)[cite: 3]:
- `nightfury = 1.50`[cite: 3]
- `skrill = 1.38`[cite: 3]
- `monstrousnightmare = 1.26`[cite: 3]
- `whisperingdeath = 1.18`[cite: 3]
- `hideouszippleback = 1.10`[cite: 3]
- `deadlynadder = 1.00`[cite: 3]
- `gronckle = 0.92`[cite: 3]
- `speedstinger = 0.82`[cite: 3]
- `terribleterror = 0.68`[cite: 3]
- `hobgobbler = 0.58`[cite: 3]

### `[traits_and_visuals]`
| Key | Default | Description |
| :--- | :--- | :--- |
| `hybridStatBonus` | `0.08` | Multiplicative hybrid vigor bonus on blended Max Health, Attack Damage, and Armor (`0.08` = `+8%`)[cite: 1, 3]. |
| `hybridScaleVariance` | `0.06` | Max random scale variance (`+/-`) applied on top of blended parent scale[cite: 1, 3]. |
| `enableTintBlending` | `true` | Enables blended coat tinting on hybrid renderers[cite: 1, 3]. |
| `enableTailGrafting` | `true` | Enables secondary-parent tail grafting on hybrid renderers. |

---

## 2. Commands Reference

### Player Commands (No OP Required)

#### `/teammates`
Manages your personal, persistent teammate list stored in world `SavedData`. Any player on your list is completely protected from your tamed dragons—preventing target lock-on, melee bites, breath attacks, and projectile/ability friendly fire until removed.

| Subcommand | Description |
| :--- | :--- |
| `/teammates add <player>` | Adds an online player to your teammate list and immediately clears aggro from any of your nearby dragons targeting them. |
| `/teammates remove <player>` | Removes a player from your teammate list (tab-completes both online and offline saved teammates). |
| `/teammates list` | Lists all players currently on your teammate list. |
| `/teammates clear` | Clears your entire teammate list. |

---

### Admin & Debug Commands (Permission Level `2` / OP)

#### `/dragonhybrids dump`
Inspects the nearest `DragonBase` entity within **24 blocks**, printing its UUID, base species, hybrid portmanteau name, gender, bond level, breeding state, lineage/generation, body gene weight, inherited breath `attack_id`, inherited special move, scale, RGB tint, and active visual aura[cite: 1, 3].

#### `/dragonhybrids spawn`
Spawns a hybrid dragon with tab-completed `bookofdragons` species IDs[cite: 1, 3]:
- **Default weighted roll (Gen 1):**
  ```mcfunction
  /dragonhybrids spawn bookofdragons:nightfury bookofdragons:deadlynadder