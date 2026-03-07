# Integration Guide

Platform-specific examples for integrating ObjectStore into your project.

---

## React / TypeScript (Warlord-Crafting-Suite)

### Pre-built Arsenal Component

ObjectStore ships a ready-to-use React component for displaying weapons:

```typescript
// src/components/Arsenal/ArsenalTab.tsx
import { ArsenalWeapons } from '@grudge-studio/core/integrations/warlord-crafting-suite-integration';

export default function ArsenalTab() {
  return (
    <div className="arsenal-container">
      <h1>Arsenal - Weapon Database</h1>
      <ArsenalWeapons />
    </div>
  );
}
```

**Features:** Automatic T1–T8 generation, tier filtering, search, UUID display with copy-to-clipboard.

### Custom React Integration

```typescript
import { initGrudgeStudio } from '@grudgstudio/core';
import { useEffect, useState } from 'react';

function useObjectStore() {
  const [api, setApi] = useState(null);

  useEffect(() => {
    initGrudgeStudio({
      objectStoreUrl: 'https://molochdagod.github.io/ObjectStore'
    }).then(setApi);
  }, []);

  return api;
}

function WeaponList() {
  const api = useObjectStore();
  const [weapons, setWeapons] = useState([]);

  useEffect(() => {
    if (api) api.getWeapons().then(setWeapons);
  }, [api]);

  return (
    <div className="weapon-grid">
      {weapons.map(w => (
        <div key={w.id} className={`item-card tier-${w.tier}`}>
          <img src={w.iconUrl} alt={w.name} />
          <span>{w.name}</span>
        </div>
      ))}
    </div>
  );
}
```

### Import Tier CSS

```html
<link rel="stylesheet" href="https://molochdagod.github.io/ObjectStore/css/tier-system.css">
```

Or in your app's CSS:
```css
@import url('https://molochdagod.github.io/ObjectStore/css/tier-system.css');
```

---

## Unity C# (GrudgeWarlords)

### Setup

1. Copy `integrations/GrudgeWarlords-Unity-Integration.cs` to `Assets/Scripts/API/`
2. Attach `GrudgeStudioAPI` to a persistent GameObject
3. Initialize on game start

### Full Example

```csharp
using GrudgeStudio;
using UnityEngine;

public class GameManager : MonoBehaviour
{
    async void Start()
    {
        bool success = await GrudgeStudioAPI.Instance.Initialize();

        if (success)
        {
            // Get all swords
            var swords = GrudgeStudioAPI.Instance.GetWeaponsByCategory("Swords");
            Debug.Log($"Loaded {swords.Count} swords");

            // Create a player's starting weapon
            var sword = GrudgeStudioAPI.Instance.CreateItem("bloodfeud-blade", tier: 1);
            Debug.Log($"Created: {sword.uuid}");

            // Generate a UUID
            string heroId = GrudgeStudioAPI.Instance.GenerateUUID("hero", "player-1");
            Debug.Log($"Hero ID: {heroId}");
        }
    }
}
```

### Features
- Singleton pattern (`GrudgeStudioAPI.Instance`)
- Async initialization with response caching
- Weapons, Materials, Armor databases
- GRUDGE UUID generation
- Works in both WebGL and standalone builds

---

## Node.js (Backend / Server)

### Express API Proxy

```javascript
import { initGrudgeStudio } from '@grudgstudio/core';
import express from 'express';

const app = express();
const api = await initGrudgeStudio({
  objectStoreUrl: process.env.OBJECTSTORE_URL || 'https://molochdagod.github.io/ObjectStore',
  puterEnabled: true
});

// Search endpoint
app.get('/api/items/search', async (req, res) => {
  const results = await api.search(req.query.q, {
    tier: req.query.tier ? parseInt(req.query.tier) : undefined,
    category: req.query.category
  });
  res.json(results);
});

// Get item by UUID
app.get('/api/items/:uuid', async (req, res) => {
  const item = await api.getItem(req.params.uuid);
  if (!item) return res.status(404).json({ error: 'Not found' });
  res.json(item);
});

// Generate item icons
app.post('/api/generate-icon', async (req, res) => {
  const { itemName, tier } = req.body;
  const imageUrl = await api.generateImage(itemName, tier);
  res.json({ imageUrl });
});

app.listen(4000);
```

---

## Voxel RPG (grudge-warlords)

### ItemRegistry Integration

```javascript
import { ItemRegistry } from '@grudge-studio/core/utils';

class ItemSystem {
  constructor() {
    this.registry = new ItemRegistry();
  }

  async loadItems() {
    const BASE = 'https://molochdagod.github.io/ObjectStore/api/v1';
    const weapons = await fetch(`${BASE}/weapons.json`).then(r => r.json());

    for (const [category, data] of Object.entries(weapons.categories)) {
      for (const weapon of data.items) {
        this.registry.register({
          ...weapon,
          category,
          source: 'ObjectStore'
        });
      }
    }

    console.log(`Loaded ${this.registry.getTotalCount()} items`);
  }

  getItem(uuid) {
    return this.registry.getByUUID(uuid);
  }
}
```

---

## WebGL Builds (Unity JavaScript Bridge)

For Unity WebGL games that need to load ObjectStore data at runtime:

```javascript
// jslib or external JS
async function LoadGameData() {
  const BASE = 'https://molochdagod.github.io/ObjectStore/api/v1';

  const [weapons, materials, armor] = await Promise.all([
    fetch(`${BASE}/weapons.json`).then(r => r.json()),
    fetch(`${BASE}/materials.json`).then(r => r.json()),
    fetch(`${BASE}/armor.json`).then(r => r.json()),
  ]);

  // Send to Unity via SendMessage
  SendMessage('GameManager', 'OnWeaponsLoaded', JSON.stringify(weapons));
  SendMessage('GameManager', 'OnMaterialsLoaded', JSON.stringify(materials));
  SendMessage('GameManager', 'OnArmorLoaded', JSON.stringify(armor));
}
```

---

## Game System Examples

### Inventory System

```javascript
const api = await initGrudgeStudio();

// Load player's saved items by UUID
const savedUUIDs = [
  'ITEM-20260225120000-000001-A1B2C3D4',
  'EQIP-20260225120530-000042-B2C3D4E5',
  'MATL-20260225121500-000123-C3D4E5F6'
];

const inventory = await Promise.all(
  savedUUIDs.map(uuid => api.getItem(uuid))
);
```

### Crafting System

```javascript
const recipe = await api.getRecipe('RECP-20260225120000-000001-A1B2C3D4');

const hasMaterials = recipe.materials.every(mat =>
  inventory.some(item => item.uuid === mat.uuid && item.quantity >= mat.required)
);

if (hasMaterials) {
  const crafted = api.createItem({
    type: 'weapon',
    name: recipe.result.name,
    tier: recipe.result.tier
  });
  await saveToDatabase(crafted);
}
```

### Loot Drop System

```javascript
const boss = await api.getBoss('BOSS-20260225120000-000001-A1B2C3D4');

const loot = boss.lootTable
  .filter(entry => Math.random() < entry.dropRate)
  .map(entry => api.createItem({
    type: entry.type,
    name: entry.name,
    tier: entry.tier
  }));

console.log('Boss dropped:', loot);
```

---

## Integration Checklist

### High Priority
- [ ] Install `@grudgstudio/core` or use direct fetch
- [ ] Load weapon/armor/material data on app init
- [ ] Implement GRUDGE UUID generation for new items
- [ ] Import `tier-system.css` for item display
- [ ] Test search and filtering

### Medium Priority
- [ ] Set up AI image generation (Puter.js)
- [ ] Implement crafting with material requirements
- [ ] Add inventory save/load with UUIDs
- [ ] Integrate with Supabase for player data

**Next:** [AI Features](AI-Features) — Image generation and AI agents.
