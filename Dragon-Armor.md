# Scale-Forged Dragon Armor

**DragonHybrids** adds multi-stage scale-forged armor (`dragon_scale_helm`, `dragon_scale_chestplate`, and `dragon_scale_tailguard`, plus species-attuned variants) with optional **Create** automation and slot/tier-aware damage mitigation.

## 1. Multi-Stage Forging Pipeline
1. **Collect Scales:** Gather dragon scales (`#bookofdragons:dragon_scales` and species-specific scales) from *Book of Dragons*.
2. **Fireproof Scalemail:** Craft or obtain `bookofdragons:fireproof_scalemail`.
3. **Heating:** Smelt or blast into a **Heated Scale Core** (`dragonhybrids:heated_scale_core`)—or use *Create* heated mixing when **Create** is installed (not required).
4. **Pressing:** Shape the heated core into **Pressed Dragon Helm / Chest / Tail Plates** (`pressed_dragon_helm_plate`, `pressed_dragon_chest_plate`, `pressed_dragon_tail_plate`) via Crafting Table or *Create* Mechanical Press when **Create** is installed.
5. **Reinforcing & Species Attunement:** Combine pressed plates with matching species scales and catalyst materials to forge species-attuned armor pieces.
6. **Enchanting:** Enchant finished armor pieces on an Enchanting Table or Anvil as desired.

## 2. Equipped Scale Mitigation
- **Slot & Tier Scaling:** Equipped **Helm**, **Chestplate**, and **Tailguard** pieces from `DragonArmorData` reduce incoming damage based on equipped slots and armor/species tier, with a bonus when all 3 slots are equipped.
- **Armor-Piercing & High-Damage Attacks:** Scale plating still provides partial damage reduction against attacks tagged as bypassing armor or invulnerability, while leaving out-of-world (`fell_out_of_world`) void damage untouched.