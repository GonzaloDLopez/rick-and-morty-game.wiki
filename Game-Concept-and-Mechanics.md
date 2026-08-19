# Game concept and mechanics

## The idea

The game adapts the *Pickle Rick* theme into a compact, grid-based action adventure. The player controls Rick through several dimensions, recovers the equipment needed to fight, collects electronic components, and unlocks a final confrontation.

The design combines exploration and combat without changing the academic project's original rules: levels fit on a fixed 12 × 12 board, movement occurs one cell at a time, enemies occupy the same grid, and interaction depends on proximity or collision.

## Game flow

```text
Plap Games introduction
        ↓
Main menu ───────────────→ Credits / Exit
        ↓ Start
Comic sequence
        ↓
Rocky dimension: collect the weapon
        ↓
Three board dimensions in random order
        ↓ collect one electronic board in each
Final boss
        ↓
Victory or game over
        ↓ Restart
Introduction and main menu
```

The randomized stage set prevents a board dimension from being selected twice during the same game. Once the weapon stage and all three board stages are complete, the next portal leads to the boss.

## Core mechanics

### Movement and exploration

- Rick moves in the four cardinal directions on the grid.
- Board boundaries prevent characters from leaving the playable area.
- Side portals connect the dimensions.
- The interaction action only considers portals and collectibles, so an enemy sharing the same cell cannot block progression.

### Items and progression

- The first required collectible is Rick's weapon.
- Each of the following three dimensions contains one electronic board.
- Collected objects are stored in Rick's inventory for the current game.
- Collecting all four required items unlocks the final stage.

### Combat

- Rick can fire only after collecting the weapon.
- The weapon uses a three-projectile magazine. Once all three projectiles exist, parked projectiles are reused instead of creating new objects indefinitely.
- Rats and Pepitas attack through close contact.
- The boss uses ranged projectiles and has its own health indicator.
- Completed projectiles stop moving, release their collision handler, and leave active gameplay processing.

### Health and scoring

- Rick starts each game with 100 HP.
- The final boss starts with 200 HP.
- Regular rats award 2 points.
- Pepitas award 5 points.
- Defeating the boss adds a score bonus equal to Rick's remaining HP.
- The game displays the current score and retains a high score during the application session.

## Victory, defeat, and restart

The player wins by defeating the final boss and loses when Rick's HP reaches zero. From either final screen, a restart returns to the introduction and resets health, score, inventory, collectibles, enemies, projectiles, registered actions, and pending level progression. Session high score is intentionally retained.

## Controls

| Key | Action |
| --- | --- |
| `W` / `A` / `S` / `D` | Move up / left / down / right |
| `E` | Select a menu option, collect an item, or enter a portal |
| `F` | Fire after collecting the weapon |
| `Arrow Down` / `Arrow Up` | Mute / restore the current background track |
| `R` | Restart from the victory or game-over screen |
| `S` | Exit from the victory or game-over screen |

The controls, movement distance, enemy frequency, health values, scoring, and difficulty remain those of the original game.
