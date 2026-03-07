# Ecosystem

ObjectStore is the data backbone for the entire Grudge Studio project family — 35+ repositories spanning Unity games, web apps, NPM packages, and backend services.

---

## High Priority Integrations

These projects are the primary consumers of ObjectStore data.

### Warlord-Crafting-Suite
- **Type:** React / TypeScript Web App
- **URL:** [warlord-crafting-suite.vercel.app](https://warlord-crafting-suite.vercel.app)
- **Repo:** `MolochDaGod/Warlord-Crafting-Suite` (Private)
- **Integration:** Arsenal tab displays all weapons with T1–T8 tiers, crafting calculator uses material data, character builder loads armor sets. UUID system originated here.

### GrudgeWarlords
- **Type:** Unity WebGL MMO
- **URL:** [grudge-warlords.vercel.app](https://grudge-warlords.vercel.app)
- **Repo:** `MolochDaGod/GrudgeWarlords`
- **Integration:** Runtime item loading, inventory with GRUDGE UUIDs, async initialization with caching. Uses the C# MonoBehaviour integration.

### GrudgeStudioNPM
- **Type:** NPM Package Aggregator
- **Repo:** `MolochDaGod/GrudgeStudioNPM`
- **NPM:** `@grudge-studio/tools`
- **Integration:** Exports ObjectStore SDK, UUID utilities, and shared type definitions as an NPM module.

---

## Medium Priority Integrations

### grudge-warlords (Voxel RPG)
- **Type:** TypeScript Voxel RPG
- **Integration:** ItemRegistry for loading ObjectStore weapons/materials into the voxel game world.

### PuterGrudge
- **Type:** Backend Server / AI
- **URL:** [puter-monitor-ai.vercel.app](https://puter-monitor-ai.vercel.app)
- **Repo:** `MolochDaGod/PuterGrudge`
- **Integration:** AI image generation endpoints, cloud storage for generated icons, account system linking to GRUDGE UUIDs.

### GrudgeGameIslands
- **Type:** WebGL Island Exploration
- **Integration:** Materials system for island resources, crafting using ObjectStore recipes.

### grudge-angeler
- **Type:** TypeScript Fishing Game
- **URL:** [grudge-angeler.vercel.app](https://grudge-angeler.vercel.app)
- **Repo:** `MolochDaGod/grudge-angeler`
- **Integration:** Fish database in ObjectStore format, loot tables with UUIDs, fishing rod/tackle equipment data.

### TheForge
- **Type:** Crafting UI
- **Integration:** Crafting interface using ObjectStore material and recipe data.

---

## Low Priority Integrations

| Project | Type | Language |
|---------|------|----------|
| GrudgeController | 3D Controller | JavaScript |
| grudge-match-webgl | Match WebGL | HTML |
| nexus-webgl | Unity WebGL | HTML |
| Grudge-Realms | Game | C++ |
| grudge-warlords-rts | RTS Game | Java |
| GrudgeGame | Web Game | ASP.NET |

---

## Full Project List

| Project | Type | Status | Priority |
|---------|------|--------|----------|
| **ObjectStore** | API / Core | ✅ Active | — (this repo) |
| **Warlord-Crafting-Suite** | React/TS | ✅ Active | 🔴 High |
| **GrudgeWarlords** | Unity WebGL | ✅ Active | 🔴 High |
| **GrudgeStudioNPM** | NPM Package | ✅ Active | 🔴 High |
| **grudge-warlords** | Voxel RPG | ✅ Active | 🟡 Medium |
| **GrudgeGameIslands** | WebGL | ✅ Active | 🟡 Medium |
| **grudge-angeler** | Fishing | ✅ Active | 🟡 Medium |
| **PuterGrudge** | Backend/AI | ✅ Active | 🟡 Medium |
| **TheForge** | Crafting UI | ✅ Active | 🟡 Medium |
| **GrudgeController** | 3D Controller | ✅ Active | 🟢 Low |
| **grudge-match-webgl** | Match WebGL | ✅ Active | 🟢 Low |
| **nexus-webgl** | Unity WebGL | ✅ Active | 🟢 Low |
| **Grudge-Realms** | C++ Game | 🟡 Dev | 🟢 Low |
| **grudge-warlords-rts** | Java RTS | ✅ Active | 🟢 Low |
| **GrudgeGame** | ASP.NET | ✅ Active | 🟢 Low |

Plus 20+ additional repositories in the Grudge Studio organization.

---

## Integration Health (Puter Audit)

ObjectStore runs automated integration audits:

| Project | Score | Status |
|---------|-------|--------|
| ObjectStore | 100 | ✅ Production-ready |
| GrudgeWarlords | 85 | ✅ Minor gaps |
| Warlord-Crafting-Suite | 55 | ⚠️ At-risk |
| PuterGrudge | 50 | ⚠️ At-risk |

**Portfolio average:** 73 (target: ≥ 85)

Run the audit yourself:
```bash
npm run audit:puter
```

---

## How to Integrate a New Project

1. **Choose your method:**
   - NPM: `npm install @grudgstudio/core`
   - Direct fetch: Use the static API URLs
   - Unity: Copy the C# integration file

2. **Load data on init:**
   ```javascript
   const weapons = await fetch('https://molochdagod.github.io/ObjectStore/api/v1/weapons.json')
     .then(r => r.json());
   ```

3. **Use GRUDGE UUIDs** for any item instances you create.

4. **Import tier-system.css** if you're rendering items visually.

5. **Add your project** to `docs/puter-integration-inventory.json` and re-run the audit.

---

## Links

- **ObjectStore API:** [molochdagod.github.io/ObjectStore](https://molochdagod.github.io/ObjectStore)
- **GitHub:** [MolochDaGod/ObjectStore](https://github.com/MolochDaGod/ObjectStore)
- **Grudge Warlords:** [grudgewarlords.com](https://grudgewarlords.com)
- **Issues:** [GitHub Issues](https://github.com/MolochDaGod/ObjectStore/issues)
- **Discussions:** [GitHub Discussions](https://github.com/MolochDaGod/ObjectStore/discussions)
