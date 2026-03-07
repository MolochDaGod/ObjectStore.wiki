<div align="center">

<img src="images/conquered-logo.png" width="120" />

# Grudge Angeler

*A pixel art fishing adventure in the waters of the Grudge universe*

</div>

Cast your line across faction-controlled shores, reel in rare catches, and level your Fishing profession from Novice to Legendary.

🔗 **Repo:** [github.com/MolochDaGod/grudge-angeler](https://github.com/MolochDaGod/grudge-angeler)

---

## Overview

Grudge Angeler takes the Fishing gathering profession from the Grudge universe and builds a full standalone experience around it. Players fish across different biomes and faction territories, each with unique fish species, rare drops, and environmental hazards.

### Tech Stack

- **Language:** TypeScript
- **Frontend:** Vite + TailwindCSS
- **Backend:** Express.js + Drizzle ORM
- **Architecture:** Client / Server / Shared / API directory structure
- **Art Style:** Pixel art sprites and environments

---

## Fishing System

Fishing is one of the **6 gathering professions** in the Grudge universe. In Grudge Angeler, it's the core gameplay loop:

### Resources
Fish, Shellfish, Bones, and Random Items — all feeding into the **Chef** and **Mystic** crafting professions.

### Progression Milestones

| Level | Unlock |
|-------|--------|
| 1 | T1 fish — common catches |
| 13 | T2 fish — uncommon species |
| 25 | T3 fish — rare coastal fish |
| 38 | T4 fish — deep water species |
| 50 | T5 fish — faction-specific catches |
| 63 | T6 fish — legendary lake fish |
| 76 | T7 fish — abyssal creatures |
| 88 | T8 fish — mythic sea beasts |
| 100 | Grandmaster Fisher — 25% legendary drop rate |

### Tier Progression
Novice → Apprentice → Journeyman → Expert → Artisan → Master → Grandmaster → Legendary

---

## Locations

<img src="images/fabled-forest.png" width="400" />

> *The enchanted shores of Fabled territory — home to magical fish species*

Each faction controls different waterways with unique fish populations:

- **Crusade Shores** — Temperate coastal waters, common and uncommon catches
- **Fabled Lakes** — Enchanted inland waters with magical fish species
- **Legion Depths** — Dark abyssal fishing with dangerous and rare specimens
- **Piglin Docks** — Contested waters with high-risk, high-reward catches

---

## Connection to the Universe

Grudge Angeler is deeply integrated with the broader Grudge ecosystem:

- **Fishing profession data** comes from [ObjectStore](Home) (`/api/v1/professions.json`)
- **Fish tiers** follow the universal [Tier System](Tier-System) (T1–T8)
- **Catches feed into** Chef (cooking) and Mystic (enchanting) crafting
- **Player identity** shared via Discord OAuth across all Grudge games
- **Items use** the [GRUDGE UUID System](GRUDGE-UUID-System) for universal tracking

---

## Crafting Integration

Fish caught in Grudge Angeler can be used across the Grudge universe:

| Catch Type | Used By | Product |
|------------|---------|---------|
| Fish | Chef | Food buffs |
| Shellfish | Chef | Potions, stews |
| Bones | Mystic | Enchantment reagents |
| Random Items | Various | Crafting materials, relics |

---

**Next:** [Beta Warlords](Beta-Warlords) · [Nexus Nemesis TCG](Nexus-Nemesis-TCG) · [Classes & Professions](Classes-and-Professions) · [Universe of Grudge](Universe-of-Grudge)
