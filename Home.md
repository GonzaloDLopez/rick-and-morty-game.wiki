# Pickle Rick — Wollok Game

![Gameplay demo](https://github.com/GonzaloDLopez/rick-and-morty-game/blob/main/docs/media/gameplay.gif?raw=true)

**Pickle Rick** is a grid-based 2D action game developed in Wollok as an academic project for Algorithms I at Universidad Nacional de San Martín (UNSAM). Rick must recover his weapon, collect three electronic boards across randomized dimensions, and defeat the final boss before losing all his health.

The repository is self-contained: it includes the Wollok source code, automated tests, images, sounds, project configuration, and continuous-integration workflow needed to validate the game.

## Project highlights

- Animated introduction, menu, comic sequence, credits, victory, and game-over screens.
- Four collectible stages followed by a final boss encounter.
- Random order for the three electronic-board dimensions.
- Grid movement, item interaction, ranged combat, melee enemies, health, score, and session high score.
- Reusable three-projectile magazine instead of unbounded projectile creation.
- Centralized reset that restores the complete gameplay state.
- 22 automated Wollok tests plus validated browser flows for victory, defeat, and repeated restarts.

## Technology snapshot

| Component | Version or role |
| --- | --- |
| Wollok | Project language and object-oriented programming model |
| Wollok Game | 2D board, visuals, keyboard events, collisions, scheduling, and audio |
| Project runtime | Wollok `4.0.0` |
| Verified CLI | Wollok TS CLI `0.2.11` |
| Renderer | Browser-based 12 × 12 board, 600 × 600 pixels |
| Test suite | `gameLogic.wtest`, 22 passing tests |
| CI | GitHub Actions on pushes and pull requests |

## Wiki contents

- [Game concept and mechanics](Game-Concept-and-Mechanics)
- [Technology and architecture](Technology-and-Architecture)
- [Running and testing](Running-and-Testing)
- [Quality and performance](Quality-and-Performance)
- [Credits and legal notice](Credits-and-Legal-Notice)

## Current status

The migrated game has been validated with its pinned Wollok toolchain. Automated validation reports no errors or warnings, all 22 tests pass, and complete browser flows have been exercised through both victory and defeat. Five consecutive victory-and-restart cycles were also completed without accumulating visuals, sounds, or runtime errors.

> This is an unofficial, non-commercial academic project inspired by *Rick and Morty*. It is not affiliated with or endorsed by the franchise's rights holders.
