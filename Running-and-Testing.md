# Running and testing

These instructions describe the command-line workflow that was actually used to validate this revision.

## Requirements

- Node.js and npm. Local validation used Node.js `24.14.1`.
- A modern web browser.
- Internet access the first time npm downloads `wollok-ts-cli@0.2.11`.

The project declares Wollok runtime `4.0.0` in `package.json`. The verified command-line tool is Wollok TS CLI `0.2.11`.

## Clone the game repository

```bash
git clone https://github.com/GonzaloDLopez/rick-and-morty-game.git
cd rick-and-morty-game
```

No sibling repository or external asset folder is required.

## Run the game

From the repository root:

```bash
npm exec --yes --package=wollok-ts-cli@0.2.11 -- wollok run main.plapGames -p . -g
```

When the CLI reports that the game is available, open [http://localhost:3000](http://localhost:3000) in a browser.

The entry name combines the file and program names:

- File: `main.wpgm`
- Program: `plapGames`
- Entry argument: `main.plapGames`

## Run all tests

```bash
npm exec --yes --package=wollok-ts-cli@0.2.11 -- wollok test -p .
```

Expected result for this revision:

```text
✓ No problems found building the environment!
Running 22 tests...
✓ 22 passing
```

The test command validates the Wollok project before running `gameLogic.wtest`. Validation must not be skipped.

## Continuous integration

`.github/workflows/ci.yml` runs on pushes and pull requests. The workflow:

1. Checks out the repository.
2. Downloads the fixed Wollok TS CLI 0.2.11 Linux executable from the official Uqbar release.
3. Runs `./wollok-ts-cli test -p .`.

The job has read-only repository permissions and a ten-minute timeout.

## Manual smoke test

After the game starts:

1. Wait for the introduction and select **COMENZAR** with `E`.
2. Advance through the comic.
3. Collect the weapon in the first dimension.
4. Enter portals and collect the three electronic boards.
5. Reach the boss and complete either a victory or defeat flow.
6. Press `R` on the final screen.
7. Confirm that the game returns to the introduction and begins with clean state.

For lifecycle validation, repeat the complete flow and restart several times. Visuals, sounds, projectiles, enemies, controls, and scheduled actions must not accumulate between games.

## Environment notes

- Browser autoplay policy may keep introduction audio muted until the first user interaction.
- Stage order and enemy spawn positions are random, so individual runs are not identical.
- The board is fixed at 12 × 12 cells rather than responsive.
- With Node.js 24.14.1, interrupting CLI 0.2.11 with `Ctrl+C` can print an upstream `ERR_INVALID_ARG_TYPE` during shutdown after the game process has finished. This was not produced by the Wollok game and did not affect validation, tests, or complete gameplay flows.

The CLI workflow above is the verified procedure. Other IDE or runtime versions may work, but they were not used as evidence for this revision.
