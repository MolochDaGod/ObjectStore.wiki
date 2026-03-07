# Getting Started

Get up and running with ObjectStore in under a minute.

---

## Option 1: Direct Fetch (Zero Install)

ObjectStore is a static JSON API — just `fetch` it from anywhere:

```javascript
// Browser, Node.js 18+, Deno, Bun — all work
const BASE = 'https://molochdagod.github.io/ObjectStore/api/v1';

// Load weapons
const weapons = await fetch(`${BASE}/weapons.json`).then(r => r.json());
console.log(`${weapons.total} weapons loaded`);

// Load materials
const materials = await fetch(`${BASE}/materials.json`).then(r => r.json());

// Load races, classes, factions
const [races, classes, factions] = await Promise.all([
  fetch(`${BASE}/races.json`).then(r => r.json()),
  fetch(`${BASE}/classes.json`).then(r => r.json()),
  fetch(`${BASE}/factions.json`).then(r => r.json()),
]);
```

### Python
```python
import requests

BASE = 'https://molochdagod.github.io/ObjectStore/api/v1'
weapons = requests.get(f'{BASE}/weapons.json').json()
print(f"{weapons['total']} weapons loaded")
```

### cURL
```bash
curl https://molochdagod.github.io/ObjectStore/api/v1/weapons.json | jq '.total'
```

---

## Option 2: NPM Package

Install the unified SDK for richer features (search, UUID generation, AI integration):

```bash
npm install @grudgstudio/core
```

### Initialize
```javascript
import { initGrudgeStudio } from '@grudgstudio/core';

const api = await initGrudgeStudio({
  objectStoreUrl: 'https://molochdagod.github.io/ObjectStore',
  puterEnabled: false,  // set true to enable AI image gen
});
```

### Search Items
```javascript
// Find all T5 swords
const results = await api.search('sword', { tier: 5 });

// Find legendary weapons
const legendary = await api.search('legendary', { tier: 8, category: 'weapon' });
```

### Create Items with UUIDs
```javascript
const item = api.createItem({
  type: 'weapon',
  name: 'Bloodfeud Blade',
  tier: 6,
  primaryStat: 'damage',
  secondaryStat: 'lifesteal'
});

console.log(item.uuid); // ITEM-20260307120000-000001-A1B2C3D4
```

---

## Option 3: Legacy SDK (Browser ESM)

For quick browser usage without a bundler:

```html
<script type="module">
  import { GrudgeSDK } from 'https://molochdagod.github.io/ObjectStore/sdk/grudge-sdk.js';

  const sdk = new GrudgeSDK();
  const weapons = await sdk.getWeapons();
  const swords = await sdk.getWeaponsByCategory('swords');
  const ironItems = await sdk.search('iron');

  console.log(weapons, swords, ironItems);
</script>
```

---

## Option 4: Unity C#

Copy `integrations/GrudgeWarlords-Unity-Integration.cs` into your Unity project:

```csharp
using GrudgeStudio;

public class GameManager : MonoBehaviour
{
    async void Start()
    {
        bool success = await GrudgeStudioAPI.Instance.Initialize();
        if (success)
        {
            var swords = GrudgeStudioAPI.Instance.GetWeaponsByCategory("Swords");
            Debug.Log($"Loaded {swords.Count} swords");
        }
    }
}
```

---

## Local Development Server

Run the ObjectStore server locally for offline development:

```bash
cd ObjectStore
node server.js
```

This starts a server at `http://localhost:3000` with:
- Static file serving for all JSON data and sprites
- Dynamic asset API endpoints (`/api/assets/search`, `/api/assets/:uuid`)
- CORS enabled for cross-origin requests

---

## What's Next?

- **[API Reference](API-Reference)** — Full endpoint documentation
- **[SDK Guide](SDK-Guide)** — Deep dive into SDK methods
- **[GRUDGE UUID System](GRUDGE-UUID-System)** — How universal IDs work
- **[Tier System](Tier-System)** — Visual item tiers T1–T8
- **[Integration Guide](Integration-Guide)** — Platform-specific examples
