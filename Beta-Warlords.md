<div align="center">

<img src="images/grudge-rpg-banner.png" width="400" />

# Beta Warlords

*The flagship turn-based RPG of the Grudge universe*

🔗 **Live:** [grudge-warlords-rpg.replit.app](https://grudge-warlords-rpg.replit.app) · **Website:** [grudgewarlords.com](https://grudgewarlords.com)

</div>

Inspired by Final Fantasy VII's combat system, Beta Warlords features sprite-based arena battles, Discord integration, ranked PvP, and deep hero customization — all powered by [ObjectStore](Home).

---

## Overview

Players create heroes by choosing a race, class, and faction, then battle in turn-based PvP arena matches. Victory earns rank, loot, and progression through the tier system. The game runs in-browser and connects via Discord OAuth for identity.

### Tech Stack

- **Frontend:** React 19 + Vite + TailwindCSS
- **Backend:** Express.js + better-sqlite3
- **State:** Zustand (client) + SQLite (server)
- **Auth:** Discord OAuth via discord.js v14
- **Deployment:** Replit (legacy), migrating to Vercel

---

## Core Features

### Hero Creation

<p>
<img src="images/race-human.png" width="60" /> <img src="images/race-orc.png" width="60" /> <img src="images/race-elf.png" width="60" /> <img src="images/race-undead.png" width="60" /> <img src="images/race-barbarian.png" width="60" /> <img src="images/race-dwarf.png" width="60" />
</p>

- Choose from **6 races** (Human, Orc, Elf, Undead, Barbarian, Dwarf)
- Choose from **4 classes** (Warrior, Mage Priest, Worge, Ranger)
- Automatic faction assignment based on race
- Allocate starting attribute points across 8 stats
- Equipment loadout with class-restricted weapons

### Turn-Based Combat

<img src="images/sprite-mage.png" width="200" /> <img src="images/sprite-warrior.png" width="200" /> <img src="images/sprite-ranger.png" width="200" />

- **FF7-style** active turn-based battle system
- Sprite-based character rendering with attack animations
- Each class has 4–10 unique abilities with mana/stamina costs
- Status effects: Burn, Poison, Shock, Bleed, Freeze, Stun
- Buff/debuff stacking with turn-based duration tracking

### Arena PvP
- **Ranked ladder** with seasonal resets
- Tiers: Bronze → Silver → Gold → Platinum → Diamond → Legend
- Leaderboard with top-10 Legendary rank
- Win/loss tracking and Elo-style matchmaking
- Arena rewards scale with rank tier

### 8-Attribute System
Every hero has 8 attributes that drive 35+ derived combat stats:

| Attribute | Effect |
|-----------|--------|
| STR | Physical damage |
| INT | Magic damage, max mana |
| VIT | Max HP |
| DEX | Crit chance, ranged damage |
| END | Physical defense, stamina |
| WIS | Magic defense, healing power |
| AGI | Evasion, turn speed |
| TAC | Buff/debuff effectiveness |

Start with 20 points, gain +7 per level, max level 20.

---

## Equipment

### Weapon Types (17 total)

<img src="images/weapon-hammer.png" width="80" /> <img src="images/weapon-bow.png" width="80" /> <img src="images/weapon-staff.png" width="60" />

Swords, Greatswords, Axes, Greataxes, Hammers (1H/2H), Daggers, Spears, Maces, Shields, Bows, Crossbows, Guns, Wands, Staves, Tomes, Off-hand Relics

### Armor Sets (3 types × 6 tiers)
- **Cloth** — Mage Priest
- **Leather** — Worge, Ranger
- **Metal** (Plate/Mail) — Warrior

### Additional Gear
- **Relics** — Trinket equips, some with active abilities
- **Capes** — Active effects with cooldowns (no cape-swapping)
- **Necklaces** — Stat bonuses and set effects

All equipment follows the [Tier System](Tier-System) (T1–T8).

---

## Admin Tools

Beta Warlords includes a built-in admin dashboard for:
- Hero inspection and stat editing
- Item spawning and distribution
- Match history review
- Leaderboard management
- Balance tuning (damage formulas, ability costs)

---

## Discord Integration

- **Discord OAuth** for player identity
- Bot commands for checking stats, leaderboard, and match results
- Server-based community features
- Shared identity with all other Grudge universe games

---

## ObjectStore Integration

Beta Warlords pulls all game data from ObjectStore:

| Data | Endpoint |
|------|----------|
| Classes | `/api/v1/classes.json` |
| Races | `/api/v1/races.json` |
| Factions | `/api/v1/factions.json` |
| Attributes | `/api/v1/attributes.json` |
| Weapons | `/api/v1/weapons.json` |
| Armor | `/api/v1/armors.json` |
| Bosses | `/api/v1/bosses.json` |
| Professions | `/api/v1/professions.json` |

---

**Next:** [Classes & Professions](Classes-and-Professions) · [Grudge Angeler](Grudge-Angeler) · [Nexus Nemesis TCG](Nexus-Nemesis-TCG) · [Universe of Grudge](Universe-of-Grudge)
