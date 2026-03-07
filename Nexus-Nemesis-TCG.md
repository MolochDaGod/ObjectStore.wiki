<div align="center">

<img src="images/boss-logo.png" width="150" />

# Nexus Nemesis TCG

*Collect, trade, and battle with NFT-backed cards from the Grudge universe*

</div>

Nexus Nemesis is the Grudge universe's trading card game on the Solana blockchain. Collect cards representing heroes, spells, and creatures from across the Grudge factions, then battle in strategic card duels.

🔗 **Repos:** [github.com/MolochDaGod/Nemesis](https://github.com/MolochDaGod/Nemesis) · [github.com/MolochDaGod/Nexus](https://github.com/MolochDaGod/Nexus)

---

## Overview

Nexus Nemesis brings the Grudge universe to the trading card format. Every card represents an entity from the shared lore — Warriors, Mage Priests, Worges, Rangers, faction leaders, bosses, and magical items. Cards are minted as NFTs on Solana, giving players true ownership of their collections.

The **Nexus** platform serves as the game launcher and lobby system for the entire Grudge ecosystem.

---

## Tech Stack

- **Blockchain:** Solana (NFT minting and ownership)
- **Smart Contracts:** Hardhat + Solidity (EVM-compatible bridge)
- **Frontend:** HTML/CSS/JS with Firebase Hosting
- **NFT Standard:** GrudgeWarlordsNFT contract
- **Metadata:** CSV-based card definitions + on-chain metadata
- **Auth:** Web3Auth for Solana wallet authentication

---

## Card System

<img src="images/mystic-constellation.png" width="600" />

> *The arcane constellation — each node represents a card ability in the Nexus system*

### Card Types
- **Hero Cards** — Represent the 4 classes across 6 races
- **Spell Cards** — Class abilities translated to card effects
- **Creature Cards** — Bosses and summons from the Grudge world
- **Item Cards** — Weapons, armor, and relics as equippable card buffs

### Card Tiers
Cards follow the universal [Tier System](Tier-System):

| Tier | Rarity | Color |
|------|--------|-------|
| T1 | Common | Gray |
| T2 | Uncommon | White |
| T3 | Rare | Green |
| T4 | Superior | Blue |
| T5 | Epic | Purple |
| T6 | Legendary | Orange |
| T7 | Mythic | Red |
| T8 | Ancient | Cyan |

### Faction Alignment
Every card belongs to one of the three factions:
- **Crusade** (Odin) — Human and Barbarian cards
- **Legion** (Madra) — Orc and Undead cards
- **Fabled** (The Omni) — Elf and Dwarf cards

---

## NFT Integration

### Solana Blockchain
- Cards are minted as **Solana NFTs** with on-chain metadata
- **GrudgeWarlordsNFT** smart contract handles minting and transfers
- Players connect via **Web3Auth** wallet authentication
- True ownership — trade, sell, or hold cards outside the game

### Season System
- **Season 0** — Launch collection with founding cards
- Seasonal card drops tied to game events and lore updates
- Limited edition cards for tournament winners and special events

---

## The Nexus Launcher

The **Nexus** platform (`MolochDaGod/Nexus`) is the central hub:

- **Game Launcher** — Launch any Grudge universe game from one place
- **Lobby System** — Find opponents, create rooms, matchmake
- **Collection Viewer** — Browse and manage your card collection
- **Marketplace** — Trade cards with other players
- **Profile** — Cross-game stats, achievements, and faction standing

---

## ObjectStore Integration

Nexus Nemesis pulls card data from ObjectStore:

| Data | Source |
|------|--------|
| Hero stats | `/api/v1/classes.json`, `/api/v1/races.json` |
| Abilities | `/api/v1/classes.json` (abilities array) |
| Boss cards | `/api/v1/bosses.json` |
| Item cards | `/api/v1/weapons.json`, `/api/v1/armors.json` |
| Factions | `/api/v1/factions.json` |
| Tier colors | `/api/v1/tiers.json` |

---

## Notable Boss Cards

<img src="images/weapon-hammer.png" width="80" /> <img src="images/weapon-bow.png" width="80" /> <img src="images/weapon-staff.png" width="60" />

> *Weapons and items from the Grudge universe rendered as collectible cards*

| Card | Tier | Location | Special |
|------|------|----------|---------|
| The Hunter | T4 | Fabled Island | — |
| Ancient Tortoise | T5 | Crusade Island | — |
| Minotaur King | T6 | Underground | — |
| Necromancer Lord | T6 | Legion Crypt | — |
| Terror Bringer | T7 | Piglin Outpost | Dragon |

---

**Next:** [Beta Warlords](Beta-Warlords) · [Grudge Angeler](Grudge-Angeler) · [Classes & Professions](Classes-and-Professions) · [Universe of Grudge](Universe-of-Grudge)
