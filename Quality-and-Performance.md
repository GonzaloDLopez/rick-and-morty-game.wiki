# Quality and performance

## Validation status

| Area | Verified result |
| --- | --- |
| Wollok validation | No errors or warnings |
| Automated tests | 22/22 passing |
| Defeat flow | Complete flow and restart passed |
| Victory flow | Five consecutive complete flows and restarts passed |
| Browser/runtime console | No errors in final validation |
| Canvas | One 600 × 600 canvas loaded correctly |
| Runtime resources | All referenced filenames exist with matching case |
| External local dependencies | None |

## Automated coverage

The regression suite covers behavior rather than simple object existence:

- firing with and without a weapon;
- three-projectile pooling and parked-projectile reuse;
- projectile movement, target filtering, damage, collision cleanup, and stage-change cleanup;
- inventory collection and interaction when an enemy overlaps a portal;
- movement boundaries and animation ownership;
- enemy health reset, score awards, and valid random spawn positions;
- randomized level progression and boss-stage selection;
- complete gameplay-state reset;
- melee-damage tick filtering and deduplication;
- one-shot sound release and cleanup across scene transitions;
- final-boss projectile cleanup on defeat.

## Performance problems addressed

### Unbounded one-shot audio retention

Short sound effects remained in runtime sound state after playback and accumulated across long or repeated sessions. Effects now have a bounded lifecycle based on the measured MP3 playback duration. Pending cleanup survives scene clearing and releases each effect after its safe playback window.

### Projectile lifecycle and collision cost

Projectiles could retain collision actions after completion or attempt to damage backgrounds, text, portals, and collectibles. The final implementation:

- filters targets before applying damage;
- removes movement and collision actions together;
- parks pooled projectiles on scene changes;
- removes completed visuals from active gameplay;
- stops boss projectiles already in flight when the boss dies.

### Repeated contact-damage actions

Non-hostile overlaps could enter the contact-damage path, and the same damage tick could be registered more than once. Only hostile combat actors now start it, and an active tick is guarded against duplicate registration.

### Stale animation callbacks

An older movement callback could reset the sprite after a newer input, causing the visible direction to lag behind the latest control. Movement animations now use ownership/version checks. Identical Pepita animation frames also avoid unnecessary reset callbacks.

## Before-and-after observations

The same five-playthrough browser scenario was observed before and after the lifecycle changes. Counts below came from Wollok Game runtime state; they are not estimates.

| Observation after each restart | Before | After |
| --- | --- | --- |
| Visual objects | 6 every time | 6 every time |
| Maximum visual objects | 16 | 16 |
| Retained sounds after cycles 1–5 | 93, 192, 289, 380, 473 | 2, 2, 2, 2, 2 |
| Sound-state payload after cycle 5 | 51,611 bytes | 218 bytes |
| Movement from one key event | One cell | One cell |
| Runtime or page errors | Two invalid projectile-target errors | None |

The baseline server process grew from approximately 120.1 MB to 280.3 MB of private memory during five cycles. In the final five-cycle run it changed from approximately 327.5 MB after startup/build to 279.8 MB after the scenario. Process memory depends on garbage collection and is recorded as an observation, not as a precise allocation benchmark.

## What was not claimed

- No quantitative FPS improvement is claimed because Wollok did not provide a sufficiently precise frame profiler for this validation.
- Assets were not recompressed or replaced: no evidence showed that doing so would improve this game's runtime without affecting presentation quality.
- No spatial partitioning or complex collision structure was introduced because the observed object count did not justify the added complexity.
- Speed, health, enemy frequency, score, controls, rules, and difficulty were not changed to simulate better performance.

## Remaining limitations

- Performance depends partly on the browser, host machine, and Wollok Game runtime.
- Random level order and spawn positions make exact frame-for-frame comparisons impractical.
- The fixed-size board is an original design constraint.
- CLI 0.2.11 can expose a Node.js 24 shutdown error when manually interrupted; it occurs outside the completed game flow.

The complete reproducible record is available in [`docs/VALIDATION.md`](https://github.com/GonzaloDLopez/rick-and-morty-game/blob/main/docs/VALIDATION.md) in the game repository.
