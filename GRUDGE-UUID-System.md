# GRUDGE UUID System

Every game entity across all Grudge Studio projects uses the same universal identifier format — the **GRUDGE UUID**. This ensures items, heroes, materials, and other entities can be tracked consistently across ObjectStore, Unity, React, and backend systems.

---

## Format

```
{PREFIX}-{TIMESTAMP}-{SEQUENCE}-{HASH}
```

| Part | Length | Description |
|------|--------|-------------|
| **PREFIX** | 4 chars | Entity type identifier (uppercase) |
| **TIMESTAMP** | 14 digits | Creation time: `YYYYMMDDHHmmss` |
| **SEQUENCE** | 6 hex chars | Auto-incrementing counter (uppercase) |
| **HASH** | 8 hex chars | FNV-1a hash for uniqueness (uppercase) |

### Example

```
ITEM-20260225120000-000001-A1B2C3D4
│    │              │      │
│    │              │      └─ FNV-1a hash
│    │              └─ Sequence counter (hex)
│    └─ 2026-02-25 12:00:00
└─ Entity type: Item
```

---

## Entity Prefixes

| Entity Type | Prefix | Example |
|-------------|--------|---------|
| Hero / Character | `HERO` | `HERO-20260225120000-000001-F3E2D1C0` |
| Item (generic) | `ITEM` | `ITEM-20260225120000-000002-B4A3C2D1` |
| Equipment | `EQIP` | `EQIP-20260225120000-000003-C5B4D3E2` |
| Ability / Skill | `ABIL` | `ABIL-20260225120000-000004-D6C5E4F3` |
| Material | `MATL` | `MATL-20260225120000-000005-E7D6F5G4` |
| Recipe | `RECP` | `RECP-20260225120000-000006-F8E7G6H5` |
| Resource Node | `NODE` | `NODE-20260225120000-000007-G9F8H7I6` |
| Mob / Enemy | `MOBS` | `MOBS-20260225120000-000008-H0G9I8J7` |
| Boss | `BOSS` | `BOSS-20260225120000-000009-I1H0J9K8` |
| Mission | `MISS` | `MISS-20260225120000-000010-J2I1K0L9` |
| Infusion | `INFU` | `INFU-20260225120000-000011-K3J2L1M0` |
| Loot Table | `LOOT` | `LOOT-20260225120000-000012-L4K3M2N1` |
| Consumable | `CONS` | `CONS-20260225120000-000013-M5L4N3O2` |
| Quest | `QUST` | `QUST-20260225120000-000014-N6M5O4P3` |
| Zone | `ZONE` | `ZONE-20260225120000-000015-O7N6P5Q4` |
| Save State | `SAVE` | `SAVE-20260225120000-000016-P8O7Q6R5` |
| Sprite (assets) | `SPRT` | `SPRT-20260306000000-000001-517F0A6A` |

---

## Usage

### JavaScript (SDK)

```javascript
import {
  generateGrudgeUuid,
  parseGrudgeUuid,
  isValidGrudgeUuid
} from 'https://molochdagod.github.io/ObjectStore/sdk/grudge-sdk.js';

// Generate a UUID
const weaponId = generateGrudgeUuid('item', 'legendary-sword');
// → ITEM-20260307153000-000001-A1B2C3D4

const heroId = generateGrudgeUuid('hero', 'shadow-knight');
// → HERO-20260307153000-000002-B2C3D4E5

const bossId = generateGrudgeUuid('boss', 'dragon-king');
// → BOSS-20260307153000-000003-C3D4E5F6
```

### Parse a UUID

```javascript
const parsed = parseGrudgeUuid('ITEM-20260225120000-000001-A1B2C3D4');
console.log(parsed);
// {
//   prefix: 'ITEM',
//   timestamp: '20260225120000',
//   sequence: '000001',
//   hash: 'A1B2C3D4',
//   entityType: 'item',
//   createdAt: Date('2026-02-25T12:00:00')
// }
```

### Validate a UUID

```javascript
isValidGrudgeUuid('ITEM-20260225120000-000001-A1B2C3D4'); // true
isValidGrudgeUuid('some-random-string');                    // false
isValidGrudgeUuid('');                                      // false
```

### Validation Pattern (Regex)

```
/^[A-Z]{4}-\d{14}-[0-9A-F]{6}-[0-9A-F]{8}$/
```

### Unity C#

```csharp
using GrudgeStudio;

// Generate
string uuid = GrudgeStudioAPI.Instance.GenerateUUID("item", "custom-sword-t5");

// Use in inventory
var inventoryItem = new InventoryItem {
    UUID = uuid,
    ItemId = "legendary-blade",
    Tier = 5,
    Quantity = 1
};
```

### @grudgstudio/core

```javascript
import { initGrudgeStudio } from '@grudgstudio/core';

const api = await initGrudgeStudio();

// Generate UUID through API
const uuid = api.generateUUID('item', { name: 'Custom Sword', tier: 5 });

// Create item (UUID auto-generated)
const item = api.createItem({ type: 'weapon', name: 'Flame Axe', tier: 3 });
console.log(item.uuid); // ITEM-20260307153000-000004-D4E5F6G7
```

---

## Hash Algorithm

UUIDs use **FNV-1a** (32-bit) for the hash component:

1. Initialize hash to `0x811c9dc5` (FNV offset basis)
2. For each byte of input: XOR with hash, multiply by `0x01000193` (FNV prime)
3. Final mix: XOR hash with hash >> 16
4. Output as 8-character uppercase hex

The hash input is: `{PREFIX}-{TIMESTAMP}-{SEQUENCE}-{metadata}-{random}`

This ensures uniqueness even when multiple UUIDs are generated in the same second with the same metadata.

---

## Cross-Project Compatibility

The UUID format originated in the **Warlord-Crafting-Suite Arsenal tab** and is now the standard across:

- **ObjectStore** — Asset registry UUIDs (`SPRT-...`)
- **Warlord-Crafting-Suite** — Arsenal item tracking
- **GrudgeWarlords (Unity)** — Runtime item instances
- **Supabase** — `grudge_uuid` column in `inventory_items` table
- **GRUDA-Wars** — Character and save state IDs
- **All WebGL builds** — Save/load item persistence

Any project that creates, stores, or references a game entity should use GRUDGE UUIDs.

**Next:** [Tier System](Tier-System) — Visual item tier progression T1–T8.
