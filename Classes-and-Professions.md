<div align="center">

<img src="images/conquered-logo.png" width="150" />

# Classes & Professions

</div>

---

## The Four Classes

### ⚔️ Warrior

<img src="images/sprite-warrior.png" width="250" /> <img src="images/weapon-hammer.png" width="100" />

**Color:** Red · **Armor:** Plate, Mail · **Signature:** Invincible (2 turns invulnerability)

A fearless frontline fighter specializing in raw power and defense. Forged in the crucible of the Grudge Wars, Warriors are the backbone of any warband.

**Weapons:** Shields, Swords, Greatswords, 1H Axes, Greataxes, 1H Hammers, 2H Hammers

**Starting Stats:** STR 5, VIT 3, END 2, DEX 1, AGI 1

**Abilities:**
- **Slash** — Steady strike that restores stamina (+8) and mana (+5)
- **Power Strike** — Devastating blow dealing 2× damage (25 stamina)
- **War Cry** — +30% damage buff for 3 turns
- **Shield Bash** — Stuns enemy for 1 turn
- **Cleave** — AoE attack with bleed DOT for 3 turns
- **Demon Blade** — Transform into Demon Swordsman: +40% damage, +15 defense for 3 turns

**Unique Mechanic:** Stamina system tied to sprint. Fills through parries, dodges, and blocks. Perfect actions grant extra progression. Warriors can double jump, have AoE attacks, and provide group invincibility.

---

### 🔮 Mage Priest

<img src="images/sprite-mage.png" width="250" /> <img src="images/weapon-staff.png" width="80" />

**Color:** Purple · **Armor:** Cloth · **Signature:** Mana Shield (mana → defense barrier)

Master of arcane magic and divine healing arts. Drawing power from ancient ley lines and forgotten gods, Mage Priests wield destruction alongside sacred healing.

**Weapons:** Fire Staves, Frost Staves, Holy Staves, Lightning Staves, Arcane Staves, Nature Staves

**Starting Stats:** INT 5, WIS 4, TAC 1, VIT 1, END 1

**Abilities:**
- **Arcane Bolt** — Focused pulse restoring mana (+8) and stamina (+5)
- **Fireball** — Massive damage + burn DOT for 2 turns (35 mana)
- **Divine Heal** — Restore 30% max HP (40 mana)
- **Ice Storm** — AoE freeze, reduces enemy damage by 40% for 2 turns

**Unique Mechanic:** Can create special particle teleport blocks (limit 10), placeable by AI companions, breakable by other factions, with limited health.

---

### 🐺 Worge
**Color:** Amber · **Armor:** Leather · **Signature:** Worge Transform (toggle beast form)

A shapeshifter who wields nature and storm magic in human form, then transforms into a devastating beast. Scholars of storm and root in mortal guise, unstoppable predators in beast form.

**Weapons:** Fire Staves, Nature Staves, Spears, Daggers, Bows, 1H Hammers

**Starting Stats:** STR 2, VIT 2, DEX 2, AGI 2, INT 2, END 1, WIS 1

**Abilities:**
- **Mace Strike** — Storm-charged blow restoring mana (+6) and stamina (+6)
- **Lightning Lash** — Bolt of lightning + shock DOT (25 mana)
- **Nature's Grasp** — HoT healing 8% HP/turn for 3 turns
- **Dagger Toss** — Envenomed dagger, poison DOT for 3 turns
- **Heal Totem** — Summon totem that heals when you act
- **Fire Totem** — Summon totem that attacks enemies
- **Fear Totem** — Summon totem that slows and causes skipped attacks
- **Call Leaf Sprite** — Nature spirit companion (heals + poisons)
- **Call War Imp** — Fire imp companion (attacks)
- **Call Twig Guardian** — Bark guardian (taunts + retaliates)

**Three Beast Forms:**
- **Bear** — Large and powerful melee form
- **Raptor** — Invisible rogue-like form
- **Large Bird** — Flyable, mountable by players and AI

---

### 🏹 Ranger

<img src="images/sprite-ranger.png" width="250" /> <img src="images/weapon-bow.png" width="80" />

**Color:** Green · **Armor:** Leather, Mail · **Signature:** Focus (stacking crit passive)

A deadly marksman with precise long-range attacks. Silent and patient, Rangers strike from the shadows with lethal precision.

**Weapons:** Bows, Crossbows, Guns, Daggers, Greatswords, Spears

**Starting Stats:** DEX 4, AGI 3, STR 1, VIT 1, END 1, INT 1, TAC 1

**Abilities:**
- **Quick Shot** — Swift arrow restoring stamina (+7) and mana (+4)
- **Aimed Shot** — Guaranteed critical hit (20 stamina)
- **Poison Arrow** — Poison DOT for 3 turns
- **Evasive Roll** — +50% evasion for 2 turns
- **Arrow Volley** — AoE rain of arrows for heavy damage

**Unique Mechanic:** RMB + LMB triggers attempted parry. Perfect parry → counter with instant dash attack while enemy is stunned (0.5s stun, 2s window).

---

## The Eight Attributes

| Attribute | Abbr | Effect | Formula |
|-----------|------|--------|---------|
| **Strength** | STR | Physical damage | `Phys Dmg = Base × (1 + STR × 0.05)` |
| **Intellect** | INT | Magic damage, max mana | `Magic Dmg = Base × (1 + INT × 0.05)` |
| **Vitality** | VIT | Max HP | `Max HP = 100 + (VIT × 12)` |
| **Dexterity** | DEX | Crit chance, ranged damage | `Crit = 5% + (DEX × 1.5%)` |
| **Endurance** | END | Physical defense, stamina | `Defense = 2 + (END × 2)` |
| **Wisdom** | WIS | Magic defense, heal power | `Heal = Base × (1 + WIS × 0.04)` |
| **Agility** | AGI | Evasion, turn speed | `Evasion = AGI × 1.2%` |
| **Tactics** | TAC | Buff/debuff effectiveness | `Ability Bonus = TAC × 2%` |

**Progression:** Start with 20 points, +7 per level, max level 20 (160 total). Diminishing returns: full value 0–25, 50% for 26–50, 25% for 51+.

---

## Gathering Professions

<img src="images/crystal-mine.png" width="400" /> <img src="images/fabled-forest.png" width="400" />

Six gathering skills feed materials into crafting professions:

| Profession | Icon | Resources | Feeds Into |
|------------|------|-----------|------------|
| **Mining** | ⛏️ | Stone, Ore, Gems, Crystals, Mythril | Miner, Engineer, Mystic |
| **Logging** | 🪓 | Wood, Planks, Sticks, Hemp, Sap | Forester, Engineer |
| **Skinning** | 🔪 | Hide, Leather, Bones, Lures | Forester, Chef, Mystic |
| **Fishing** | 🎣 | Fish, Shellfish, Bones, Random Items | Chef, Mystic |
| **Herbalism** | 🌿 | Hemp, Berries, Cloth, Herbs, Potions | Chef, Mystic, Forester |
| **Scavenging** | 🧲 | Cogs, Metals, Mechanical Parts | Engineer, Miner |

### Gathering Milestones (Key Unlocks)

| Level | Unlock |
|-------|--------|
| 1 | Tier 1 resources |
| 13 | Tier 2 resources |
| 25 | Tier 3 resources |
| 35 | 5% equipment drop chance while gathering |
| 38 | Tier 4 resources |
| 50 | Tier 5 resources |
| 63 | Tier 6 resources |
| 76 | Tier 7 resources |
| 88 | Tier 8 (Legendary) resources |
| 100 | Grandmaster — max efficiency, 25% legendary drop, +10 quantity |

**Tier names:** Novice → Apprentice → Journeyman → Expert → Artisan → Master → Grandmaster → Legendary

---

## Crafting Professions

<img src="images/miner-skill-tree.png" width="350" /> <img src="images/chef-kitchen.png" width="350" />

| Profession | Role | Crafts | Specializations |
|------------|------|--------|-----------------|
| **Miner** | Weaponsmith & Armorsmith | Swords, Axes, Daggers, Hammers, Spears, Maces, Metal Armor, Shields | Weapons, Gathering, Armor |
| **Forester** | Ranger & Leatherworker | Bows, Leather Armor, Wood Processing, Capes, Necklaces, Relics, Structures, Vehicles | Logging, Leatherworking, Fletching |
| **Chef** | Cook & Alchemist | Food buffs, Potions, Bandages | Cooking, Brewing, First Aid |
| **Engineer** | Tinkerer & Builder | Guns, Crossbows, Gadgets, Explosives, Structures | Gunsmithing, Demolition, Construction |
| **Mystic** | Enchanter & Jeweler | Enchantments, Gems, Relics, Infusions | Enchanting, Gemcutting, Runecraft |

Each crafting profession has a full **skill tree** with 20–40+ nodes across 3 specialization branches, unlocking recipes and bonuses as you level.

**[See all Skill Trees with full node breakdowns →](Skill-Trees)**

---

## Rank Tiers

Arena rank is based on wins:

| Rank | Wins Required | Color |
|------|---------------|-------|
| Legendary | Top 10 | `#89f7fe` |
| Warlord | Rank 11–50 | `#f97316` |
| Epic | Rank 51–100 | `#a855f7` |
| Hero | Rank 101–200 | `#3b82f6` |
| Normal | Rank 201–300 | `#9ca3af` |

Arena uses Bronze → Silver → Gold → Platinum → Diamond → Legend tiers based on win count.

---

**Next:** [Universe of Grudge](Universe-of-Grudge) · [Beta Warlords](Beta-Warlords) · [Tier System](Tier-System)
