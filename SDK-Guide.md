# SDK Guide

ObjectStore ships two SDK options: the modern `@grudgstudio/core` NPM package and the legacy browser-only `GrudgeSDK`.

---

## @grudgstudio/core (Recommended)

The unified SDK for all Grudge Studio projects.

### Installation
```bash
npm install @grudgstudio/core
```

### Configuration

```javascript
import { initGrudgeStudio } from '@grudgstudio/core';

const api = await initGrudgeStudio({
  objectStoreUrl: 'https://molochdagod.github.io/ObjectStore', // default
  arsenalUrl: 'https://warlord-crafting-suite.vercel.app',      // optional
  puterEnabled: true,                                            // optional: AI image gen
  aiBackendUrl: 'http://localhost:3000/api/ai',                  // optional: AI agents
  gameApiUrl: 'http://localhost:4000/api/gruda',                 // optional: GAME_API_GRUDA
  cache: true,                                                   // default: true
  debug: false                                                   // default: false
});
```

### Core Methods

#### `api.search(query, filters?)`
Search across all item types.
```javascript
const results = await api.search('sword');
const filtered = await api.search('legendary', { tier: 8, category: 'weapon', primaryStat: 'strength' });
```

#### `api.getItem(uuid)`
Fetch a single item by GRUDGE UUID.
```javascript
const item = await api.getItem('ITEM-20260225120000-000001-A1B2C3D4');
```

#### `api.createItem(data)`
Create an item with auto-generated UUID.
```javascript
const item = api.createItem({
  type: 'weapon',
  name: 'Legendary Blade',
  tier: 8,
  primaryStat: 'strength',
  secondaryStat: 'critical'
});
// item.uuid → ITEM-20260307120000-000001-F3E2D1C0
```

#### `api.generateUUID(entityType, metadata?)`
Generate a GRUDGE UUID for any entity type.
```javascript
const id = api.generateUUID('hero', { name: 'ShadowKnight' });
// HERO-20260307120000-000042-B2C3D4E5
```

#### `api.getWeapons(filters?)`
```javascript
const allWeapons = await api.getWeapons();
const t5Weapons = await api.getWeapons({ tier: 5 });
```

#### `api.getMaterials(filters?)`
```javascript
const materials = await api.getMaterials();
const ores = await api.getMaterials({ gatheredBy: 'mining' });
```

### AI Agent Methods

Requires `aiBackendUrl` or `puterEnabled: true` in config.

```javascript
// Query a specialized AI agent
const lore = await api.ai.queryAgent({
  agentType: 'lore',
  prompt: 'Create a backstory for a legendary sword',
  context: { faction: 'Crusade', tier: 8 }
});

// Generate item lore
const story = await api.ai.generateLore({ item: 'Mystic Staff' });

// Balance analysis
const balanced = await api.ai.balanceItem(item);

// Research game balance
const research = await api.ai.research({
  topic: 'T8 weapon damage scaling',
  category: 'balance',
  context: { currentMax: 500, proposedMax: 650 }
});

// Design a mission
const mission = await api.ai.designMission({
  level: 50,
  type: 'boss-raid',
  faction: 'Legion',
  rewards: ['epic-weapon', 'gold']
});
```

**Available AI agent types:** `code`, `art`, `lore`, `balance`, `qa`, `mission`

---

## Legacy SDK (GrudgeSDK)

Browser-friendly ESM module. No build step required. Maintained for backward compatibility — new projects should use `@grudgstudio/core`.

### Import
```javascript
import { GrudgeSDK } from 'https://molochdagod.github.io/ObjectStore/sdk/grudge-sdk.js';

const sdk = new GrudgeSDK(); // uses default base URL
// or
const sdk = new GrudgeSDK('http://localhost:3000'); // custom URL
```

### Caching

The SDK caches all fetched data for 5 minutes by default.

```javascript
sdk.clearCache(); // Force re-fetch on next call
```

### Weapon Methods

```javascript
// All weapons (full dataset)
const weapons = await sdk.getWeapons();

// Single category
const swords = await sdk.getWeaponsByCategory('swords');

// Single weapon by ID
const blade = await sdk.getWeapon('bloodfeud-blade');

// List all category names
const categories = await sdk.getWeaponCategories();
// ['swords', 'axes', 'hammers', 'daggers', ...]
```

### Material Methods

```javascript
const materials = await sdk.getMaterials();
const ores = await sdk.getMaterialsByCategory('ore');
const t5Mats = await sdk.getMaterialsByTier(5);
```

### Character Data Methods

```javascript
const races = await sdk.getRaces();
const warrior = await sdk.getClass('warrior');
const crusade = await sdk.getFaction('crusade');
const attrs = await sdk.getAttributes();
```

### Search

```javascript
// Searches across weapons and materials
const results = await sdk.search('iron');
```

### Icon URLs

```javascript
// Get icon URL for a weapon
const url = sdk.getWeaponIconUrl('swords', 0, 5);
// → https://molochdagod.github.io/ObjectStore/icons/weapons/Sword_05.png
```

### UUID Utilities

The SDK also exports standalone UUID functions:

```javascript
import {
  generateGrudgeUuid,
  parseGrudgeUuid,
  isValidGrudgeUuid
} from 'https://molochdagod.github.io/ObjectStore/sdk/grudge-sdk.js';

// Generate
const uuid = generateGrudgeUuid('item', 'legendary-sword');
// ITEM-20260307120000-000001-A1B2C3D4

// Parse
const parsed = parseGrudgeUuid(uuid);
// { prefix: 'ITEM', timestamp: '20260307120000', sequence: '000001',
//   hash: 'A1B2C3D4', entityType: 'item', createdAt: Date }

// Validate
isValidGrudgeUuid(uuid); // true
isValidGrudgeUuid('not-a-uuid'); // false
```

---

## TypeScript Support

Type definitions are included at `types/index.d.ts`:

```typescript
import type { AIRequest, AIResponse, ResearchQuery } from '@grudgstudio/core';

const request: AIRequest = {
  agentType: 'balance',
  prompt: 'Analyze this weapon',
  context: { weapon: myWeapon }
};
```

---

## Migration from Legacy SDK

```javascript
// Before (Legacy)
import { GrudgeSDK } from 'sdk/grudge-sdk.js';
const sdk = new GrudgeSDK();
const weapons = await sdk.getWeapons();

// After (@grudgstudio/core)
import { initGrudgeStudio } from '@grudgstudio/core';
const api = await initGrudgeStudio();
const weapons = await api.getWeapons();
```

The legacy SDK continues to work and is not deprecated — it's just simpler and lacks AI/UUID features.

**Next:** [GRUDGE UUID System](GRUDGE-UUID-System) — How universal identifiers work.
