# AI Features

ObjectStore integrates AI capabilities for image generation, game balancing, lore creation, and more.

---

## AI Image Generation (Puter.js)

Generate item icons dynamically using AI text-to-image via [Puter.js](https://js.puter.com/).

### Setup

```javascript
import { initGrudgeStudio } from '@grudgstudio/core';

const api = await initGrudgeStudio({
  puterEnabled: true  // Enable Puter.js AI
});
```

### Generate a Single Icon

```javascript
import { ImageGenerator } from '@grudge-studio/core/utils';

const generator = new ImageGenerator();

const imageUrl = await generator.generateItemIcon({
  name: 'Flaming Sword',
  tier: 5,
  category: 'weapon',
  properties: {
    primaryStat: 'strength',
    secondaryStat: 'fire damage'
  }
});
```

The generator builds a smart prompt from the item properties (e.g., `"legendary fire sword icon, fantasy RPG, game asset, transparent background"`).

### Batch Generation

```javascript
const items = [
  { name: 'Iron Sword', tier: 1 },
  { name: 'Steel Axe', tier: 2 },
  { name: 'Mythril Hammer', tier: 3 }
];

const results = await generator.generateBatch(items);
// Rate-limited: 500ms delay between requests
```

### Features

- **Smart Prompts** — Automatically builds descriptive prompts from item data
- **localStorage Caching** — Generated images are cached to avoid re-generation
- **Rate Limiting** — 500ms delay between batch requests to respect API limits
- **Emoji Fallback** — If generation fails, items fall back to their emoji representation

### Direct Puter.js Usage

```javascript
import puter from 'https://js.puter.com/v2/';

// Generate image
const imageBlob = await puter.ai.txt2img('legendary fire sword icon, fantasy RPG');

// Store in Puter cloud
await puter.fs.write(`/icons/${itemId}.png`, imageBlob);
```

---

## AI Agent System

ObjectStore v2.1.0+ includes an integrated AI agent framework with specialized agents for game development tasks.

### Available Agents

| Agent | Specialization |
|-------|---------------|
| `code` | Code generation, refactoring, optimization |
| `art` | Asset generation, style guidance, icon design |
| `lore` | World building, narrative consistency, character backstories |
| `balance` | Game balance analysis, stat tuning, economy balance |
| `qa` | Test strategies, bug detection, edge case analysis |
| `mission` | Quest design, mission flow, reward structures |

### Query an Agent

```javascript
const api = await initGrudgeStudio({
  aiBackendUrl: 'http://localhost:3000/api/ai'
});

const response = await api.ai.queryAgent({
  agentType: 'lore',
  prompt: 'Create a backstory for a legendary sword',
  context: { faction: 'Crusade', tier: 8 }
});

console.log(response.result);
```

### Lore Generation

```javascript
const lore = await api.ai.generateLore({
  item: 'Bloodfeud Blade',
  faction: 'Legion',
  tier: 6
});
// Returns narrative text about the weapon's history
```

### Balance Analysis

```javascript
const balanced = await api.ai.balanceItem(item);

const research = await api.ai.research({
  topic: 'T8 weapon damage scaling',
  category: 'balance',
  context: { currentMax: 500, proposedMax: 650 }
});
```

### Mission Design

```javascript
const mission = await api.ai.designMission({
  level: 50,
  type: 'boss-raid',
  faction: 'Legion',
  rewards: ['epic-weapon', 'gold']
});
```

### GAME_API_GRUDA Connection

Connect to the local IDE game API for real-time character updates:

```javascript
const result = await api.ai.connectToGameAPI('update-character', {
  characterId: 'hero-123',
  stats: { strength: 100 }
});
```

---

## Puter Fallback

If the AI backend (`aiBackendUrl`) is unavailable, the system automatically falls back to Puter.js:

```javascript
// Works even without a backend
const api = await initGrudgeStudio({ puterEnabled: true });
const lore = await api.ai.generateLore({ item: 'Mystic Staff' });
```

---

## Puter Governance Audit

ObjectStore maintains a Puter integration audit system for all Grudge Studio projects:

### Run the Audit

```bash
npm run audit:puter          # stdout report
npm run audit:puter:save     # save to docs/reports/puter-audit-report.json
```

### Audit Checks
- URL reachability (HTTP 200)
- Puter.js script tag presence
- Integration module availability
- Health endpoint existence

### Key Files
- `scripts/puter-audit.mjs` — Audit runner script
- `docs/PUTER-AUDIT-INTEGRATION.md` — Governance standard
- `docs/puter-integration-inventory.json` — Portfolio inventory
- `docs/reports/puter-audit-report.json` — Latest audit results

**Next:** [Data Architecture](Data-Architecture) — How static and dynamic data fit together.
