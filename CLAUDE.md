# Shadows of Liberty — CLAUDE.md

## Project Overview

2D Top-Down Action-RPG / Hack & Slash with Spy Elements set during the American Revolutionary War (1775–1783).  
Inspired by Arcuz. Built in **Godot 4.x** using **GDScript**.  
Solo passion project. Prototype-first. Desktop (Steam) → Mobile later.

**Full PRD:** `docs/shadows_of_liberty_prd.md`  
**Development Timeline:** `docs/development_timeline.md`

---

## CommandCenter Status

This project uses a `.claude/status.json` file to track its status for CommandCenter.
Keep this file up to date as work progresses. Update it whenever:
- The project status or stage changes
- A new blocker is identified or resolved
- The most important next action changes

The file should always reflect the current reality of the project.

---

## Documentation Policy

All docs in `docs/` are **living documents** — they must stay current as the project evolves.

**When to update docs:**
- A design decision changes → update the PRD
- A phase completes or timeline shifts → update the development timeline
- A new system is designed or scrapped → update the relevant doc
- A new doc is created → add it to `docs/README.md`

**Docs index:** `docs/README.md` — always the source of truth for what docs exist

**Rule:** Never leave a doc stale. If something in the game changes, update the doc in the same session.

---

## Current Phase

**Prototype (Month 1-2 goal):**
- [ ] Player movement (8-directional, WASD + mouse aim)
- [ ] Basic melee attack (3-hit combo)
- [ ] Basic ranged attack (musket, reload)
- [ ] Dodge roll with i-frames
- [ ] One enemy type: British Regular (melee AI)
- [ ] Health/damage system
- [ ] XP + leveling (1–5 for prototype)
- [ ] Small test map (forest clearing)

---

## Engine & Tech

- **Engine:** Godot 4.x
- **Language:** GDScript
- **2D Renderer:** Compatibility (targets integrated GPUs)
- **Target:** 60 FPS on recommended, 30 FPS on minimum
- **Resolution:** 1920×1080 native, scalable

---

## Project Structure

```
ShadowsOfLiberty/
├── project.godot
├── CLAUDE.md
├── shadows_of_liberty_prd.md
├── scenes/
│   ├── main/           # Main menu, boot, game manager
│   ├── gameplay/       # Core game scenes
│   ├── ui/             # HUD, menus, dialogs
│   ├── enemies/        # Enemy scenes
│   └── world/          # Map/level scenes
├── src/
│   ├── entities/
│   │   ├── player/     # Player controller, stats, animations
│   │   ├── enemies/    # Enemy AI, types
│   │   └── npcs/       # Friendly NPCs, quest givers
│   ├── systems/
│   │   ├── combat/     # Damage, hitboxes, combat resolution
│   │   ├── inventory/  # Items, equipment, loot
│   │   ├── quests/     # Quest tracking, objectives
│   │   ├── progression/ # XP, leveling, skill trees
│   │   ├── stealth/    # Detection states, stealth mechanics
│   │   └── economy/    # Gold, shops, crafting
│   ├── ui/             # UI components and controllers
│   ├── world/          # Map generation, tiles, exploration
│   └── utils/          # Helpers, constants, autoloads
├── assets/
│   ├── sprites/
│   │   ├── player/
│   │   ├── enemies/
│   │   ├── npcs/
│   │   ├── ui/
│   │   ├── environment/
│   │   └── effects/
│   ├── audio/
│   │   ├── music/
│   │   └── sfx/
│   ├── tilesets/
│   └── fonts/
├── resources/          # Godot .tres/.res files
│   ├── items/
│   ├── enemies/
│   ├── quests/
│   └── skills/
└── docs/               # Design notes, references
```

---

## Core Systems (Priority Order)

1. **Player Controller** — movement, dodge, animation state machine
2. **Combat System** — hitboxes, damage numbers, combo chain
3. **Enemy AI** — state machine: idle → patrol → chase → attack
4. **Stats & Health** — player/enemy HP, stat sheet, derived stats
5. **Leveling** — XP gain, level-up, stat point allocation
6. **Loot & Inventory** — item drops, inventory grid, equipping
7. **Quest System** — quest log, objectives, rewards
8. **Skill Trees** — Warrior / Ranger / Spy trees
9. **Stealth** — detection states, crouch, takedowns
10. **Map & Exploration** — fog of war, fast travel, secrets

---

## Key Design Rules

- Combat must feel **responsive** — no input lag tolerance
- 3-hit melee combo: light → light → heavy (knockback on 3rd)
- Dodge roll has **invincibility frames** (short cooldown)
- Player can **move while attacking** (kiting encouraged)
- Enemy AI uses **state machines**: Unaware → Suspicious → Alerted
- Difficulty is **player choice** — no forced grind
- Stealth is **optional variety**, not core requirement
- No microtransactions, no premium currency — ever

---

## Controls (Desktop)

| Action | Key |
|--------|-----|
| Move | WASD |
| Aim | Mouse |
| Primary Attack | Left Click |
| Secondary / Skill | Right Click |
| Skills 1-4 | 1–4 |
| Cycle Weapon | Q / E |
| Reload | R |
| Dodge Roll | Space |
| Inventory | Tab |
| Character Sheet | I |
| Map | M |
| Quest Log | J |
| Pause | ESC |
| Crouch (Stealth) | Shift (hold) |

---

## Placeholder Assets

During prototype, use free assets from:
- **Sprites:** [Kenney.nl](https://kenney.nl) — Top-down RPG assets
- **SFX:** [Freesound.org](https://freesound.org)
- **Tiles:** [OpenGameArt.org](https://opengameart.org)

---

## Weapon Tiers (Loot Color System)

| Tier | Color | Notes |
|------|-------|-------|
| Common | Gray | Starter gear |
| Uncommon | Green | Slight improvements |
| Rare | Blue | Special effects |
| Epic | Purple | Unique abilities |
| Legendary | Gold | Named, historical figures |

---

## Enemy Priority (Implement in order)

1. British Regular (melee, basic)
2. Light Infantry (ranged, retreats)
3. Grenadier (heavy, throws grenades)
4. Officer (elite, buffs allies)
5. Cavalry (fast, charges)
6. Hessian (elite melee)

---

## NPC Personalities (for dialogue tone)

- **Washington** — Grandiose, formal, secretly anxious
- **Franklin** — Wise-cracking, inappropriate, brilliant
- **Paul Revere** — Overdramatic, paranoid, always rushing
- **Betsy Ross** — No-nonsense, uses sewing metaphors
- **Spymaster** — Sarcastic, codenames everything, paranoid

---

## Save System

- Auto-save: entering towns, quest completion
- Manual save: any non-combat moment
- 3 save slots
- Steam Cloud saves

---

## Franchise Vision

- Game 1: Revolutionary War (current)
- Game 2: Civil War (1861–1865)
- Game 3: Modern Era (1960s–2001)
