# schematic-settings.yml

Defines schematic templates used when creating private mines. Located at `/plugins/XPrivateMines/schematic-settings.yml`.

A schematic is a pre-built mine layout saved as a `.schem` file (FAWE format). Each entry maps a schematic name to its settings and region offsets.

After editing, run `/pmine reload`.

---

## Default File

```yaml
schematic-settings:
  pmine:
    permission: xprivatemines.schematic.default
    # Permission required to use /pmine create pmine

    mine-size: 11
    # Default size (NxN blocks) of the mineable area before any expansions.

    bedrock-walls: false
    # When true, places a 1-block-thick bedrock floor and side walls
    # around the mine region on every reset (no top cover).

    max-expand: 10
    # Maximum number of times a player can expand this mine.

    expand-cost: 1000000.0
    # Cost (in the configured economy) per expansion level.

    spawn: 0;100;0;0.0;0.0
    # Teleport destination for /pmine tp.
    # Format: x;y;z;yaw;pitch — OFFSETS from schematic paste origin.

    reset-teleport: -27;102;25;0.0;0.0
    # Evacuation point during a mine reset.
    # Format: x;y;z;yaw;pitch — OFFSETS from schematic paste origin.

    mine:
      pos1: -20;82;19
      pos2: -30;101;29
      priority: 2
      wg-flags:
        block-break: ALLOW
        upc-enchants: ALLOW
      # Inner mineable region — blocks here are filled and reset.

    region:
      pos1: 46;70;73
      pos2: -75;144;-32
      priority: 1
      wg-flags:
        build: DENY
        block-break: DENY
      # Outer protected region — prevents griefing around the mine.
```

---

## Adding a Custom Schematic

1. Build your mine structure in-game.
2. Save it with FAWE: `/schematic save mymine`
3. Copy `mymine.schem` to `/plugins/XPrivateMines/schematics/`
4. Add a new entry in `schematic-settings.yml`
5. Give players the permission: `xprivatemines.schematic.mymine`
6. Run `/pmine reload`

> **Tip:** Paste your schematic once at a known test location with the origin at `0, 100, 0`. Measure the offsets for the mine region corners, spawn, and reset-teleport from that origin — those become your config values.

---

## Understanding Offsets

All coordinate values (`pos1`, `pos2`, `spawn`, `reset-teleport`) are **offsets from the schematic paste origin** — not absolute world coordinates. Each mine is pasted at a different world position, but uses the same offsets relative to its own paste origin.

---

## Field Reference

| Field | Format | Description |
|---|---|---|
| `permission` | String | Permission node to create mines of this type |
| `mine-size` | Integer | Starting mine width/length in blocks (NxN) |
| `bedrock-walls` | Boolean | Place bedrock floor + 4 side walls on each reset |
| `max-expand` | Integer | Maximum number of expansion levels |
| `expand-cost` | Double | Cost per expansion |
| `spawn` | `x;y;z;yaw;pitch` | Teleport destination for `/pmine tp` |
| `reset-teleport` | `x;y;z;yaw;pitch` | Evacuation point during mine reset |
| `mine.pos1` / `mine.pos2` | `x;y;z` | Corners of the mineable block region |
| `mine.priority` | Integer | WorldGuard region priority (inner) |
| `mine.wg-flags` | Map | WorldGuard flags for the mine region |
| `region.pos1` / `region.pos2` | `x;y;z` | Corners of the full protected area |
| `region.priority` | Integer | WorldGuard region priority (outer) |
| `region.wg-flags` | Map | WorldGuard flags for the outer protected region |

---

## Common WorldGuard Flags

| Flag | Value | Effect |
|---|---|---|
| `block-break` | `ALLOW` | Allow breaking blocks |
| `block-break` | `DENY` | Prevent breaking blocks |
| `build` | `DENY` | Prevent all building/breaking |
| `pvp` | `DENY` | Disable PvP inside the region |
| `upc-enchants` | `ALLOW` | Allow UltraBackpacks enchants (if installed) |

---

## Bedrock Walls

When `bedrock-walls: true`, the plugin places bedrock on the floor and all four sides of the mine region on every reset. This creates a hard visible boundary. There is no bedrock ceiling — the top is intentionally left open.
