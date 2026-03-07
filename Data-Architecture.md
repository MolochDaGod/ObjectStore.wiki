# Data Architecture

Grudge Studio uses a **hybrid data architecture** — static game definitions served from ObjectStore and dynamic player data stored in Supabase.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                   Game Clients                       │
│  (Unity, WebGL, React, Node.js)                      │
└──────────┬─────────────────────────┬────────────────┘
           │                         │
           ▼                         ▼
┌──────────────────────┐  ┌──────────────────────────┐
│  ObjectStore (Static) │  │  Supabase (Dynamic)       │
│  GitHub Pages CDN     │  │  PostgreSQL               │
│  No auth required     │  │  Auth required             │
│                       │  │                            │
│  • Weapon definitions │  │  • Player accounts         │
│  • Material catalog   │  │  • Character data          │
│  • Armor sets         │  │  • Inventory (item UUIDs)  │
│  • Race/Class/Faction │  │  • Islands                 │
│  • Skill trees        │  │  • Arena/PvP state         │
│  • Sprite icons       │  │  • Leaderboards            │
│  • Boss definitions   │  │  • Save states             │
└──────────────────────┘  └──────────────────────────┘
```

---

## Static Data (ObjectStore)

**What it stores:** Game *definitions* — what items, races, classes, and factions *exist*. This data rarely changes and is the same for every player.

**Hosting:** GitHub Pages (free CDN, global distribution)

**Base URL:** `https://molochdagod.github.io/ObjectStore`

**No auth required.** Any client can fetch this data directly.

### Repository Structure

```
ObjectStore/
├── api/v1/                   # Static JSON endpoints
│   ├── weapons.json          # 816 weapons (17 × 6 × 8)
│   ├── armor.json            # Armor sets
│   ├── materials.json        # 98 crafting materials
│   ├── consumables.json      # 132 consumables
│   ├── skills.json           # 47 weapon skills
│   ├── weaponSkills.json     # Extended skill trees
│   ├── races.json            # 6 races
│   ├── classes.json          # 4 classes
│   ├── factions.json         # 3 factions
│   ├── attributes.json       # 8 attributes
│   ├── professions.json      # 5 professions
│   ├── bosses.json           # Boss encounters
│   ├── enemies.json          # Enemy NPCs
│   ├── sprites.json          # 4,000+ sprite catalog
│   ├── asset-registry.json   # UUID-indexed asset registry
│   └── ... (27 total files)
├── icons/                    # 4,000+ PNG sprite icons
│   ├── weapons/
│   ├── weapons_full/
│   ├── armor/
│   └── resources/
├── integrations/             # Cross-platform SDK code
├── sdk/                      # Legacy browser SDK
├── utils/                    # Item registry, image generator
├── css/                      # Tier system CSS
├── scripts/                  # Build, audit, sync scripts
└── server.js                 # Local dev server
```

---

## Dynamic Data (Supabase)

**What it stores:** Player-specific data — accounts, characters, inventories, arena state, save files.

**Hosting:** Supabase (PostgreSQL)

**Auth required.** Uses Discord OAuth, Puter auth, or wallet-based login.

### Database Tables

#### `accounts`
Primary user account — single source of truth for authentication.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key |
| `grudge_id` | varchar(64) | `GRUDGE-{timestamp}-{random}` |
| `username` | varchar(50) | Unique username |
| `password_hash` | varchar(255) | bcrypt hash |
| `wallet_address` | varchar(255) | Solana wallet (optional) |
| `puter_uuid` | varchar(255) | Puter auth (optional) |
| `is_premium` | boolean | Premium status |
| `gold` | integer | Account-wide gold |
| `gbux_balance` | integer | Premium currency |

#### `characters`
Player characters with RPG stats.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key |
| `account_id` | uuid | FK → accounts.id |
| `name` | varchar | Character name |
| `class_id` | varchar | Class (warrior, mage, etc.) |
| `race_id` | varchar | Race |
| `level` | integer | Level (1–100) |
| `attributes` | jsonb | `{Strength, Vitality, ...}` |
| `equipment` | jsonb | Equipped item UUIDs |
| `profession_progression` | jsonb | XP per profession |

#### `inventory_items`
Player inventory — references ObjectStore definitions via `item_id` and tracks instances via `grudge_uuid`.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key |
| `character_id` | uuid | FK → characters.id |
| `item_id` | varchar | ObjectStore item ID (e.g., `bloodfeud-blade`) |
| `quantity` | integer | Stack count |
| `tier` | integer | Item tier (1–8) |
| `grudge_uuid` | varchar | GRUDGE UUID for this instance |
| `metadata` | jsonb | Enchants, sockets, etc. |

#### `islands`
Player home islands.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key |
| `account_id` | uuid | FK → accounts.id |
| `name` | varchar | Island name |
| `biome` | varchar | Island type |
| `resources` | jsonb | Resource nodes |
| `buildings` | jsonb | Placed structures |

### Dynamic API (GRUDA-Wars)

Live API hosted at [grudgewarlords.com](https://grudgewarlords.com):

| Resource | Endpoint |
|----------|----------|
| Auth | `/api/auth/*`, `/api/discord/*` |
| Characters | `/api/db/characters` |
| Inventory | `/api/db/inventory` |
| Arena PvP | `/api/arena/lobby`, `/api/arena/battle/simulate` |
| Leaderboards | `/api/arena/leaderboard` |
| Save/Load | `/api/db/save-game`, `/api/db/load-game` |

---

## How They Connect

A player's inventory connects static definitions to dynamic instances:

```
ObjectStore (Static)              Supabase (Dynamic)
┌──────────────────┐              ┌───────────────────────────┐
│ weapons.json     │              │ inventory_items            │
│                  │              │                            │
│ id: bloodfeud-   │◄─────────── │ item_id: bloodfeud-blade   │
│     blade        │  references  │ tier: 5                    │
│ name: Bloodfeud  │              │ grudge_uuid: ITEM-2026...  │
│     Blade        │              │ metadata: {enchant: fire}  │
│ primaryStat:     │              │ quantity: 1                │
│     damage       │              │ character_id: abc-123      │
└──────────────────┘              └───────────────────────────┘
```

1. **ObjectStore** defines *what* a Bloodfeud Blade is (stats, icon, category)
2. **Supabase** stores *that* a player has one at Tier 5 with a fire enchant

---

## Best Practices

1. **Cache static data** — ObjectStore data rarely changes; cache aggressively
2. **Use GRUDGE UUIDs** — Every item instance gets a unique UUID
3. **Reference, don't duplicate** — Store `item_id` references, not full item definitions
4. **Separate concerns** — Game definitions in ObjectStore, player state in Supabase

**Next:** [Ecosystem](Ecosystem) — All Grudge Studio projects and their integration status.
