# schematic-settings.yml

Defines schematic templates used when creating private mines. Located at `/plugins/XPrivateMines/schematic-settings.yml`.

A schematic is a pre-built mine layout saved as a `.schem` file (FAWE format). Each entry in this file maps a schematic name to its region offsets, permissions, and expansion settings. The plugin uses these settings every time a mine of that type is created or managed.

After editing, run `/pmine reload` to apply changes.

---

## Default File

```yaml
schematic-settings:
  pmine:
    permission: xprivatemines.schematic.default
    # Permission required to use /pmine create pmine.

    mine-size: 11
    # Starting width and length (NxN) of the mineable inner region in blocks.
    # This must match the actual distance between mine.pos1 and mine.pos2.

    bedrock-walls: false
    # When true, places a 1-block-thick bedrock floor and four side walls
    # around the mine region on every reset. No top cover is placed.

    wall-gap: 0
    # Air blocks left between the ore and the wall. 1 gives a walkable shaft
    # down every side, so a player can drop to the bottom of the mine and work
    # upward instead of tunnelling down through the ore. 0 = flush walls.

    max-expand: 10
    # Maximum number of times a player can expand this mine type.

    expand-cost: 1000000.0
    # Cost (in the configured economy) per expansion level.

    spawn: 0;100;0;0.0;0.0
    # Where players are teleported by /pmine tp.
    # Format: x;y;z;yaw;pitch
    # x and z are offsets from the paste origin. y is the absolute world Y.

    reset-teleport: -27;102;25;0.0;0.0
    # Where players are moved during a mine reset.
    # Format: x;y;z;yaw;pitch
    # x and z are offsets from the paste origin. y is the absolute world Y.

    mine:
      pos1: -20;82;19
      pos2: -30;101;29
      # Diagonal corners of the hollow inner region — the area that gets
      # filled with ore blocks on every reset.
      # Format: x;y;z — x and z are offsets, y is absolute world Y.
      priority: 2
      wg-flags:
        block-break: ALLOW
        upc-enchants: ALLOW
      # WorldGuard region settings for the inner mine area.
      # block-break: ALLOW is required for players to mine here.

    region:
      pos1: 46;70;73
      pos2: -75;144;-32
      # Diagonal corners of the full protected outer zone — must fully
      # enclose the entire mine structure (walls, ceiling, floor, decoration).
      # Format: x;y;z — x and z are offsets, y is absolute world Y.
      priority: 1
      wg-flags:
        build: DENY
        block-break: DENY
      # WorldGuard region settings for the outer protected zone.
      # build: DENY and block-break: DENY prevent griefing outside the mine.
```

---

## Adding a Custom Schematic

For a full step-by-step walkthrough — including how to build the structure, copy it correctly, measure all coordinates, and configure this file — see the dedicated guide:

➡ **[Custom Schematic Setup](https://github.com/Drawethree/X-PrivateMines/wiki/Custom-Schematic-Setup)**

**Quick steps:**
1. Build your mine structure in-game.
2. Save it with FAWE: `/schematic save myname`
3. Copy `myname.schem` to `/plugins/XPrivateMines/schematics/`
4. Add an entry under `schematic-settings:` in this file.
5. Give players the permission: `xprivatemines.schematic.myname`
6. Run `/pmine reload`

---

## Understanding the Coordinate System

All coordinate values in `schematic-settings.yml` follow this rule:

- **X and Z values** are **offsets** added to the mine's paste X and Z position in the world. Each mine is pasted at a different X/Z location, but the same offsets are applied to all mines of that type.
- **Y values** are **absolute world Y coordinates**. They do not shift when the mine is pasted at a different X/Z position. The plugin always pastes schematics at Y=100, so your Y values should reflect where blocks actually sit in the world (e.g., a mine floor at world Y=82 has config Y=82).

### Formula

```
World X = paste_X + config_X
World Y = config_Y            ← absolute, does not shift
World Z = paste_Z + config_Z
```

### How to measure offsets

1. Stand at **(0, 100, 0)** in a test world and run `//paste` to paste your schematic (with the clipboard origin at your position from `//copy`).
2. Walk to each key point. Press **F3** to see coordinates.
3. The X and Z you see in-game are your config X and Z values (since paste_X=0, paste_Z=0).
4. The Y you see in-game is your config Y value directly.

---

## Field Reference

| Field | Format | Description |
|---|---|---|
| `permission` | String | Permission node required to create mines of this type |
| `mine-size` | Integer | Starting mine width/length in blocks (NxN). Must match the actual pos1/pos2 dimensions. |
| `bedrock-walls` | Boolean | Place bedrock floor and 4 side walls around the mine region on each reset |
| `wall-gap` | Integer | Air blocks left between the ore and the bedrock wall (`0` = flush). `1` gives a walkable shaft down every side. |
| `max-expand` | Integer | Maximum number of expansion levels allowed |
| `expand-cost` | Number | Cost per expansion level |
| `spawn` | `x;y;z;yaw;pitch` | Player teleport destination for `/pmine tp` |
| `reset-teleport` | `x;y;z;yaw;pitch` | Where players are evacuated during a mine reset |
| `afk-block` | `x;y;z` | *Optional (2026.4.2.0+).* The mine's [AFK Block](AFK-Block): the block a player stands in to mine while AFK. Applies to every mine of this schematic, old and new; `/pmine setafk` overrides it per mine |
| `mine.pos1` / `mine.pos2` | `x;y;z` | Diagonal corners of the hollow inner mineable region |
| `mine.priority` | Integer | WorldGuard region priority for the mine region (should be higher than `region.priority`) |
| `mine.wg-flags` | Map | WorldGuard flags for the mine region |
| `region.pos1` / `region.pos2` | `x;y;z` | Diagonal corners of the full protected outer zone |
| `region.priority` | Integer | WorldGuard region priority for the outer region |
| `region.wg-flags` | Map | WorldGuard flags for the outer protected region |

> **Coordinate note:** For `spawn`, `reset-teleport` and `afk-block`, X and Z are offsets from the paste origin; Y is absolute. For all `pos1`/`pos2` fields, same rule applies.

---

## Common WorldGuard Flags

| Flag | Value | Effect |
|---|---|---|
| `block-break` | `ALLOW` | Allow breaking blocks in this region |
| `block-break` | `DENY` | Prevent breaking blocks in this region |
| `build` | `DENY` | Prevent all building and breaking |
| `pvp` | `DENY` | Disable PvP inside the region |
| `upc-enchants` | `ALLOW` | Allow UltraBackpacks enchants (if that plugin is installed) |

Any valid WorldGuard flag name can be used with `ALLOW` or `DENY` as the value.

---

## Bedrock Walls

When `bedrock-walls: true`, the plugin automatically places bedrock on the floor and all four sides of the mine region on every reset. This creates a hard visible boundary that prevents players from digging through mine walls. There is intentionally no bedrock ceiling — the top is left open so players can enter and mine freely.

Bedrock walls are rebuilt from scratch on each reset, so they always match the current mine size (including after expansions). On [packet mines](Packet-Mines) they are placed whenever the mining region changes rather than on every reset — a packet reset touches no real blocks at all.

### wall-gap

`wall-gap` leaves N blocks of air between the ore and the wall. With `wall-gap: 1` every side of the mine has a one-block shaft running from the top of the ore down to the floor, so a player can drop straight to the bottom and mine upward instead of having to tunnel down through the ore. The shaft is cleared on each wall placement, so nothing left standing in it survives. `0` keeps the old flush-wall behaviour.

---

## Multiple Schematics

You can define as many schematics as you want. Each entry under `schematic-settings:` is a separate mine type:

```yaml
schematic-settings:
  pmine:
    permission: xprivatemines.schematic.default
    ...

  vip-mine:
    permission: xprivatemines.schematic.vip
    mine-size: 20
    ...

  elite-mine:
    permission: xprivatemines.schematic.elite
    mine-size: 30
    ...
```

Players create a specific type with: `/pmine create vip-mine`

If no schematic name is given to `/pmine create`, the first entry in `schematic-settings.yml` is used as the default.
