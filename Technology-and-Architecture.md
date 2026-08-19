# Technology and architecture

## Technology used

| Technology | Use in the project |
| --- | --- |
| **Wollok** | Domain model, objects, classes, inheritance, polymorphism, collections, and tests |
| **Wollok Game** | Game board, visuals, input, scheduled actions, collision callbacks, sounds, and browser rendering |
| **Wollok TS CLI 0.2.11** | Verified local validation, test, and game commands |
| **Wollok runtime 4.0.0** | Version declared by `package.json` |
| **Node.js / npm** | Runs the pinned Wollok CLI package in the verified command-line workflow |
| **GitHub Actions** | Downloads CLI 0.2.11 and validates the project on pushes and pull requests |
| **PNG, JPG, JPEG, MP3** | Visual and audio resources loaded from `assets/` |

The fixed CLI version is deliberate: it is the version used to validate this revision, so upgrading the runtime or CLI should be treated as a separate compatibility task.

## Entry point and runtime

The executable entry point is `main.plapGames`, declared in `main.wpgm`. It configures the title and board dimensions, starts the Plap Games introduction, and then starts Wollok Game.

The runtime board contains 12 × 12 cells and is rendered as a 600 × 600 browser canvas.

## Architectural map

| Module | Main responsibilities |
| --- | --- |
| `main.wpgm` | Application entry point and game startup |
| `intro.wlk` | Plap Games presentation and main-menu scene |
| `Config.wlk` | Board configuration, keyboard binding, UI text, sound lifecycle, factories, and common visual helpers |
| `PickleRick.wlk` | Base character movement, animation ownership, Rick variants, inventory, health, interaction, shooting, and reset |
| `Enemigos.wlk` | Shared enemy behavior, random movement, contact damage, rats, Pepitas, and final boss |
| `Objetos.wlk` | Portals, transition visual, weapon, electronic boards, and reusable projectiles |
| `Mapas.wlk` | Background definitions, remaining-level collection, randomized progression, and scene transition |
| `Niveles.wlk` | Level construction, shared HUD, complete-game reset, boss stage, final screens, credits, and comic |
| `gameLogic.wtest` | Automated regression tests for gameplay logic and lifecycle behavior |

## Main object model

### Characters

`Personajes` centralizes bounded grid movement and direction-aware animation. `rick` is the gameplay character, while `rickPosta` is used for menu navigation. Animation callbacks are versioned so an older movement cannot overwrite the most recent facing direction.

### Enemies

`Enemigos` contains shared health, movement, damage, scoring, and collision behavior. `Ratas` and `Pepitas` specialize regular-enemy behavior; the singleton `danyTrejo` implements the boss, ranged attacks, boss reset, and victory transition.

### Levels and maps

`Niveles` defines common scene structure and collectible ownership. `nivel1` contains the weapon, `nivel2` through `nivel4` contain electronic boards, and `nivel5` hosts the boss. `mapaRandom` keeps the remaining level set and chooses only from unvisited stages.

### Interactive objects

`Portales`, `Armas`, and `Placas` model progression objects. `Lasers` represents both Rick's shots and boss projectiles using supplied images, sounds, direction, damage, owner, and parked position.

## Execution lifecycle

Events fall into four groups:

1. **One-time startup:** entry-point configuration, introduction, and initial menu.
2. **User input:** movement, interaction, shooting, audio controls, restart, and exit.
3. **Scheduled transitions:** introduction timing, comic panels, portal animation, temporary dialogue, scene changes, movement-frame resets, and sound cleanup.
4. **Repeated gameplay actions:** enemy movement, contact-damage ticks, projectile movement, and collision callbacks.

Scene changes park active pooled projectiles before Wollok clears the previous actions. The centralized `partida.reiniciarEstado()` operation restores mutable game state before a new run. One-shot audio that is still playing is rescheduled for cleanup after a scene clear, preventing both premature interruption and indefinite retention.

## Project structure

```text
rick-and-morty-game/
├── .github/workflows/ci.yml
├── assets/                     # 84 runtime assets
├── docs/
│   ├── media/gameplay.gif
│   └── VALIDATION.md
├── Config.wlk
├── Enemigos.wlk
├── Mapas.wlk
├── Niveles.wlk
├── Objetos.wlk
├── PickleRick.wlk
├── gameLogic.wtest
├── intro.wlk
├── main.wpgm
└── package.json
```

The asset set contains 59 PNG files, 7 JPG files, 3 JPEG files, and 15 MP3 files. Every runtime resource referenced by the Wollok source was checked for exact filename case.

## Design principles

- Shared movement and enemy behavior live in base classes; specialized behavior remains in concrete objects or subclasses.
- Level selection uses a remaining-stage collection instead of repeated conditionals.
- Collision callbacks reject non-combat visuals before sending damage messages.
- Temporary projectiles have explicit completion and cleanup paths.
- Reset behavior is centralized instead of being distributed across final screens.
- The implementation favors small, behavior-preserving refactors over a rewrite or framework-like abstractions.
