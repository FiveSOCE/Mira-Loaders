# ValkyriaLoaders

Paid physical full-column chunk loaders for the Mira Paper server suite.

ValkyriaLoaders provides an admin-issued Beacon item that, once placed and fueled, keeps its **entire containing chunk column** active from the world's minimum build height to maximum build height. It does this without synthetic or fake players.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraLoaders_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Valkyria-Loaders/releases/download/dev-1.18.2/MiraLoaders_1.18.2.jar) |
| **Paper 1.21.11–26.3 / modern target** | Java 21 baseline; Paper 26.3 requires Java 25 | `ValkyriaLoaders_1.21.11-26.3.jar` | [Download modern JAR](https://github.com/FiveSOCE/Valkyria-Loaders/releases/download/valkyria-modern-1.21.11-26.3/ValkyriaLoaders_1.21.11-26.3.jar) |

**Build status:** Modern build passed ([CI run 47095367441](https://github.com/FiveSOCE/Valkyria-Loaders/actions/runs/47095367441), source `3d7a17a`). Published JAR SHA-256: `041d38ad35cc4b7f85197318f80abfceef12f55a98d9fe42b7fc2aefe8f54bf0`. Live integration testing remains outstanding.

**Installation:** Back up plugin data, remove older JAR copies and install only the build matching your server. Never install both builds together.

[Legacy source](https://github.com/FiveSOCE/Valkyria-Loaders/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Valkyria-Loaders) · [All releases](https://github.com/FiveSOCE/Valkyria-Loaders/releases)

## Dependencies and installation

- **Required:** Paper and Java for the chosen JAR, **Vault** and a working Vault-compatible economy provider. Without Vault, ValkyriaLoaders will not load.
- **Optional:** ValkyriaSpawners matching your Paper version. Use the legacy ValkyriaSpawners JAR on 1.18.2 for managed and stacked spawner integration.
- **Not required:** MiraCore. This plugin has its own runtime services.
- **Install:** Back up `plugins/ValkyriaLoaders/`, remove older ValkyriaLoaders JARs, install the correct build and restart.

## Permissions and commands

| Permission | Default | Purpose |
| --- | --- | --- |
| `valkyrialoaders.admin` | OP | Admin give, reload and owner bypass |

| Command | Permission | Description |
| --- | --- | --- |
| `/mloader give <player> [amount]` | `valkyrialoaders.admin` | Give a physical loader Beacon |
| `/mloader reload` | `valkyrialoaders.admin` | Reload settings |
| `/mloader help` | `valkyrialoaders.admin` | Admin help |

Aliases: `/valkyrialoader` and `/loaders`.

## Loader Item

The physical loader is a modified `BEACON` carrying ValkyriaLoaders persistent item identity.

Only administrators can create loaders through commands. Once issued, any player may place one.

Default behavior:

- **Valkyria Chunk Loader**
- entire `16 x world-height x 16` chunk column remains active while fueled
- loader Y coordinate does not change the simulated vertical area
- fuel cost: **$150,000 per hour**
- maximum stored fuel: **12 hours**

Normal Beacons are not treated as loaders.

## Full-Column Simulation

While fueled, ValkyriaLoaders owns the chunk directly:

1. a Paper plugin chunk ticket keeps the chunk resident
2. ValkyriaLoaders force-loads the same chunk while active
3. the loader verifies Paper's chunk load level and keeps enforcing simulation
4. entities physically inside the chunk are kept activated so player-distance entity activation cannot switch them off vertically
5. physical Creature Spawners are driven by ValkyriaLoaders' own off-player spawn clock while the loader is fueled
6. original spawner settings and force-load state are restored when the loader shuts down or is removed

This is **chunk-column based**, not distance-from-beacon based.

A loader at bedrock and a loader at build height affect the same vertical column: the entire containing chunk from minimum world height to maximum world height.

### Spawners with no player nearby

Paper documents `requiredPlayerRange <= 0` as always active only while players are online. That is not sufficient for ValkyriaLoaders.

v0.2.2 therefore does not depend on vanilla player activation for fueled loader spawners. While a loader is active:

- ValkyriaLoaders temporarily suppresses the vanilla spawn attempt for each physical Creature Spawner in the chunk
- ValkyriaLoaders maintains that spawner's own delay, spawn count, spawn range and maximum-nearby limit
- when the timer expires, it performs a real `SpawnReason.SPAWNER` spawn attempt
- the source spawner coordinates are attached to the spawned entity before the spawn event fires
- ValkyriaSpawners v0.1.14+ consumes that source marker and applies the normal Mira stack multiplier, mob policy and managed-spawner safety rules

This works even when **no real player is within range or no real players are online**.

Both normal physical spawners and Mira-managed/stacked Creature Spawners are supported.

### No fake players

ValkyriaLoaders does not create, register, hide or simulate a Minecraft player.

There is no fake account, fake connection, player Y-position or player-shaped vertical activation radius.

### Natural mob spawning

Vanilla natural mob spawning is explicitly calculated around real players and mob caps. ValkyriaLoaders does not create fake players and therefore does not fabricate a replacement natural-spawn player population.

Physical/managed spawners, entity farms, redstone farms, crop farms, block entities and loaded entities are handled by the chunk-column system above.

## Fuel & GUI

Right-clicking a placed Valkyria Chunk Loader suppresses the normal Beacon interface and opens the ValkyriaLoaders GUI.

The GUI shows:

- current active/inactive state
- exact remaining time
- chunk coordinates
- **Deposit $150,000** button, adding exactly one hour
- **Remove Loader** button

Fuel behavior:

- one deposit = one hour
- default cost = `$150,000`
- default maximum stored time = `12 hours`
- expiry is stored as an absolute timestamp
- restarting the server does not pause or reset fuel
- active persisted loaders re-establish their chunk simulation after restart

By default only one Mira loader may exist in a chunk.

## Removal & Protection

Tracked loaders cannot be broken normally and are excluded from explosion destruction. Piston movement involving a tracked loader is cancelled so the persisted location cannot become desynchronised.

The player who placed the loader can remove it through the GUI. Administrators with `valkyrialoaders.admin` can also remove it.

Removal restores loader-owned spawner settings, releases the force-load state and plugin ticket, removes the Beacon and persisted record, and returns a physical Valkyria Chunk Loader item.

If the inventory is full, the returned loader is dropped safely at the player's location.

## Commands

| Command | Permission | Purpose |
| --- | --- | --- |
| `/mloader give <player> [amount]` | `valkyrialoaders.admin` | Gives physical Valkyria Chunk Loader items. |
| `/mloader reload` | `valkyrialoaders.admin` | Reloads ValkyriaLoaders configuration. |
| `/mloader help` | `valkyrialoaders.admin` | Shows command help. |

Aliases: `/valkyrialoader`, `/loaders`.

## Permissions

| Permission | Default | Purpose |
| --- | --- | --- |
| `valkyrialoaders.admin` | OP | Gives loaders and bypasses loader ownership for removal. |

## Configuration

```yaml
fuel:
  cost-per-hour: 150000.0
  maximum-hours: 12

loader:
  one-per-chunk: true
```

Item name/lore and the Mira chat prefix are also configurable.

The modern loader retains the historical `miraloaders` spawner-source marker namespace temporarily for compatibility with the current ValkyriaSpawners listener. New loader items use the Valkyria plugin namespace. Runtime tests remain required.

## Seasons integration (modern build)

Clears loader records and releases tickets; physical blocks revert with seasonal worlds.

Use only on a disposable staging server until full integration testing passes.
