# Tier System

All items in Grudge Warlords use a **T1–T8 tier system**. Items at different tiers share the same base icon but are distinguished by colored borders, glowing effects, and animations. Higher tiers = rarer and more powerful.

---

## Tier Overview

| Tier | Name | Color | Hex | Visual Effect |
|------|------|-------|-----|---------------|
| T1 | Common | Bronze | `#8b7355` | Solid border |
| T2 | Uncommon | Silver | `#a8a8a8` | Solid border |
| T3 | Rare | Blue | `#4a9eff` | Border + subtle glow |
| T4 | Epic | Purple | `#9d4dff` | Border + medium glow |
| T5 | Legendary | Red | `#ff4d4d` | Border + strong glow |
| T6 | Mythic | Orange | `#ffaa00` | Border + strong glow |
| T7 | Ancient | Gold | `#d4a84b` | Border + pulsing gold glow |
| T8 | Legendary Artifact | Shimmering Gold | `#f0d890` | Border + pulsing glow + shimmer animation |

---

## CSS Integration

### Import the Tier Stylesheet

```html
<link rel="stylesheet" href="https://molochdagod.github.io/ObjectStore/css/tier-system.css">
```

### CSS Variables

The tier system defines these CSS custom properties:

```css
:root {
  --tier-1: #8b7355;  /* Bronze */
  --tier-2: #a8a8a8;  /* Silver */
  --tier-3: #4a9eff;  /* Blue */
  --tier-4: #9d4dff;  /* Purple */
  --tier-5: #ff4d4d;  /* Red */
  --tier-6: #ffaa00;  /* Orange */
  --tier-7: #d4a84b;  /* Gold */
  --tier-8: #f0d890;  /* Legendary Gold */
}
```

### HTML Usage

Use the `data-tier` attribute on `.item-card` elements:

```html
<!-- T1 Bronze item -->
<div class="item-card" data-tier="1">
  <div class="item-image-container">
    <span class="tier-badge tier-1">T1</span>
    <img class="item-image" src="icons/weapons/Sword_01.png" alt="Bronze Sword">
  </div>
  <div class="item-name">Bronze Sword</div>
  <div class="item-meta">Common • Damage</div>
</div>

<!-- T8 Legendary item (animated shimmer) -->
<div class="item-card" data-tier="8">
  <div class="item-image-container">
    <span class="tier-badge tier-8">T8</span>
    <img class="item-image" src="icons/weapons/Sword_01.png" alt="Legendary Sword">
  </div>
  <div class="item-name">Legendary Sword of the Ancients</div>
  <div class="item-meta">Legendary • Damage + Critical</div>
</div>
```

Both items use the **same icon** (`Sword_01.png`). The tier system CSS handles the visual distinction through borders, glows, and animations.

### Dynamic Rendering (JavaScript)

```javascript
function renderItem(item) {
  return `
    <div class="item-card" data-tier="${item.tier}">
      <div class="item-image-container">
        <span class="tier-badge tier-${item.tier}">T${item.tier}</span>
        <img class="item-image" src="${item.iconUrl}" alt="${item.name}">
      </div>
      <div class="item-name">${item.name}</div>
      <div class="item-meta">${item.primaryStat} • ${item.secondaryStat}</div>
    </div>
  `;
}
```

---

## Animations

### T7 — Pulsing Gold

```css
@keyframes pulse-gold {
  0%, 100% { box-shadow: 0 0 18px rgba(212, 168, 75, 0.6); }
  50%      { box-shadow: 0 0 28px rgba(212, 168, 75, 0.9); }
}
```

### T8 — Pulsing Legendary + Shimmer

```css
@keyframes pulse-legendary {
  0%, 100% { box-shadow: 0 0 24px rgba(240, 216, 144, 0.8), 0 0 48px rgba(240, 216, 144, 0.4); }
  50%      { box-shadow: 0 0 36px rgba(240, 216, 144, 1.0), 0 0 64px rgba(240, 216, 144, 0.6); }
}

@keyframes shimmer {
  0%   { transform: translateX(-100%) rotate(45deg); }
  100% { transform: translateX(100%) rotate(45deg); }
}
```

The T8 shimmer effect uses a `::before` pseudo-element with a diagonal gradient sweep.

---

## How Tiers Work in Game Data

Each weapon definition in `weapons.json` is a **base item** — it doesn't specify a tier. Tiers are applied at **instance** time when a player acquires the item:

```javascript
// Base weapon from ObjectStore
const baseWeapon = {
  id: 'bloodfeud-blade',
  name: 'Bloodfeud Blade',
  primaryStat: 'damage',
  secondaryStat: 'lifesteal'
};

// T3 instance (Rare)
const playerWeapon = {
  ...baseWeapon,
  tier: 3,
  uuid: generateGrudgeUuid('item', 'bloodfeud-blade-t3'),
  stats: calculateStatsForTier(baseWeapon, 3)
};
```

Higher tiers scale stats (damage, defense, etc.) upward. The exact scaling formula depends on the game system consuming the data.

---

## Tier System in Different Platforms

### React/TypeScript
```tsx
<div className={`item-card tier-${item.tier}`}>
  <TierBadge tier={item.tier} />
  <img src={item.iconUrl} alt={item.name} />
</div>
```

### Unity C#
```csharp
// Apply tier color to item border
Color tierColor = GrudgeStudioAPI.Instance.GetTierColor(item.Tier);
itemBorder.color = tierColor;
```

### CSS-Only (No Framework)
Just include the stylesheet and use `data-tier` attributes — works everywhere.

**Next:** [Integration Guide](Integration-Guide) — Platform-specific integration examples.
