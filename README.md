# BREAKOUT : LEGENDS
> Neon Arcade Roguelike Browser Game

## Quick Start

```bash
npm install
npm run dev       # Play the game at http://localhost:3000
npm run upgrader  # Open Game Upgrader at http://localhost:4242
```

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start game dev server (Vite, hot reload) |
| `npm run upgrader` | Launch Game Upgrader UI (port 4242) |
| `npm run build` | Build game to /dist |
| `npm run compile` | Zip /dist → breakout-legends-compiled.zip |
| `npm run preview` | Preview production build |

## Game Upgrader

Open `http://localhost:4242` after running `npm run upgrader`.

- **STORE ITEMS** — Add/remove/edit shop items, set prices, currencies, rarity
- **CURRENCIES** — Add new currencies (e.g. gems, crystals, whatever)
- **PERKS** — Design new perks with tiers: common / rare / legendary / cursed
- **CLASSES** — Edit class stats, ultimates, colors
- **SPRITES** — Upload PNG/JPG/GIF to replace any game sprite instantly
- **GAME MODES** — Edit mode descriptions and unlock levels
- **BUILD & COMPILE** — Save → Build → Compile to ZIP for distribution

## Sprite Replacement

Every sprite in the game is replaceable:
- `ball.png` — The ball
- `paddle.png` — Player paddle
- `brick_normal.png` — Normal brick
- `brick_hard.png` — Hard brick
- `brick_explosive.png` — Explosive brick  
- `brick_frozen.png` — Frozen brick
- `powerup.png` — Falling powerup
- `boss_gabriel.png` — Boss Gabriel
- `background.png` — Arena background

Drop any image into `public/sprites/` with the matching filename, or use the Sprite tab in the Game Upgrader.

## Distribution

1. `npm run build` → creates `/dist`
2. `npm run compile` → creates `breakout-legends-compiled.zip`
3. Upload ZIP contents to Netlify, GitHub Pages, or any static host

## Architecture

```
src/
  scenes/       # Phaser scenes (Menu, Game, HUD, Store, etc.)
  systems/      # BrickManager, PerkSystem, ComboSystem, PowerupSystem
  config/       # gameData.js (single source of truth — edited by Upgrader)
public/sprites/ # Replaceable sprite assets
upgrader/       # Game Upgrader server + UI
```

## Classes

| Class | Playstyle | Ultimate |
|---|---|---|
| Vanguard | Tank / Wide paddle | Shield Pulse — shockwave |
| Pyro | DPS / Fire trails | Inferno Surge — fireballs |
| Stormcaller | Speed / Chain lightning | Chain Lightning — arc chains |
| Voidkeeper | Control / Ball bending | Void Rift — implode bricks |
| Glitcher | Chaos / Random perks | System Crash — corrupt bricks |

## Lore

In **2157**, the ancient arcade known as the **GRID** became sentient. What were once digital arenas have become corrupted dimensions ruled by **Boss Entities** — fallen players absorbed into the machine. The legendary player **Gabriel** was the first to be consumed, becoming a **Fake Angel**: a being of pure signal, neither human nor program. The **ECA (Electronic Combat Authority)** now recruits elite "Breakers" — warriors who enter the Grid to smash the corruption brick by brick, armed with neon paddles and balls of pure plasma.

You are a Breaker. The Grid is waiting.
