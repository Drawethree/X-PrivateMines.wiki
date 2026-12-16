# Custom Schematic Setup

This guide walks you through creating a custom mine schematic and registering it in X-PrivateMines. When finished, players can run `/pmine create <yourname>` to receive a mine using your custom layout.

There are two ways to do this:

- **[In-game creator](#the-in-game-creator-recommended) (recommended)** — a selection wand and a guided GUI do everything for you: saving the `.schem`, working out all the coordinates, and writing `schematic-settings.yml`. No FAWE commands, no F3 measuring, no hand-editing config.
- **[Manual setup](#appendix-manual-setup) (advanced)** — the original workflow using FastAsyncWorldEdit and hand-edited config, kept for reference and fine-tuning.

---

## What Is a Schematic?

A schematic (`.schem` file) is a saved snapshot of a region of blocks. When a player creates a private mine, X-PrivateMines pastes the schematic into the dedicated `private_mines` world, then sets up WorldGuard regions around it.

The schematic defines the **visual shell** of the mine — walls, ceiling, entrance, decoration. The plugin fills the inner hollow region with ore blocks automatically, using the compositions defined in `mine-tiers.yml`.

Each schematic has three key volumes:

| Volume | What it is |
|---|---|
| **Build** | The whole structure that gets saved into the `.schem` and pasted for each mine. |
| **Mine** | The hollow inner area that is filled with ore and reset. Leave it empty when building. |
| **Protection** | The outer zone WorldGuard protects from griefing. Should enclose the entire build. |

Plus two points: a **spawn** (where `/pmine tp` sends players) and a **reset-teleport** (where players are moved during a reset).

---

## The In-Game Creator (Recommended)

### Prerequisites

- Operator access, or the `xprivatemines.command.schematic` permission.
- A creative world to build in (any world works — the creator reads wherever you are).

### Step 1 — Build your mine structure

Build the mine shell in-game. It should include:

| Part | Description |
|---|---|
| **Inner hollow region** | The empty void that the plugin fills with ore blocks on reset. Do not place blocks here. |
| **Outer shell** | Walls, floor, ceiling, and any decorative build surrounding the mine. |
| **Spawn platform** | Where players land after `/pmine tp`. Needs at least 2 blocks of headroom. |

**Build tips:**

- Leave the inner mine region completely **empty** — the plugin fills it automatically.
- Make the outer shell at least 3–5 blocks thick to prevent griefing.
- The creator handles all the coordinate math for you — you don't need to build at any specific location or height.

### Step 2 — Open the creator

```
/pmine schematic
```

This opens the **setup board**. Every step shows a live status — green ✔ when captured, red ✘ when still needed — and the **Create** button stays locked until everything required is done. You can reopen this menu at any time to check progress, or run `/pmine schematic status` in chat.

### Step 3 — Get the wand and select corners

Click **Get Selection Wand** in the menu (or run `/pmine schematic wand`). Then, with the wand in hand:

- **Left-click** a block → **corner 1**
- **Right-click** a block → **corner 2**

The wand works just like a WorldEdit selection and never actually breaks blocks. You'll get a chat confirmation with the exact coordinates each time.

> **Tip:** You can't click blocks while the menu is open. Close it, click your two corners, then reopen `/pmine schematic` to save them.

### Step 4 — Capture the three regions

Select two opposite corners with the wand, then click the matching slot in the menu to save that selection:

1. **Build** — select the outer bounds of your **entire structure**, then click **Build region**.
2. **Mine** — select the **hollow inner area** (only the empty void that should fill with ore), then click **Mine region**.
3. **Protection** — select the **full protected zone** enclosing everything, then click **Protection region**.

Each captured slot turns green and shows its size. Re-selecting and clicking again overwrites it.

> Corner order never matters — the plugin normalises the two corners automatically.

### Step 5 — Set spawn (and reset)

Stand exactly where you want players to appear, facing the direction they should look, then click **Spawn point** (or `/pmine schematic spawn`). Your position **and facing** are captured.

Optionally set a **Reset point** the same way — where players are moved during a reset. If you skip it, the spawn point is used.

Also optional: stand on the spot for the mine's [AFK Block](AFK-Block) and click **AFK Block** (or `/pmine schematic afk`). Every mine made from this schematic gets its AFK Block there.

### Step 6 — Region flags (optional)

Click **Region Flags** to open the flag editor. It's pre-filled from your **default schematic**, so your server's conventions carry over automatically. Click any flag to cycle it:

**ALLOW → DENY → NONE** (NONE = leave it at WorldGuard's default)

The left column is the **mine** region (e.g. `block-break: ALLOW` so players can mine), the right column is the **protection** region (e.g. `build: DENY`, `block-break: DENY`).

### Step 7 — Create

When every required step is green, click **Create Schematic** and type a name in chat (letters, numbers and hyphens only — e.g. `mymine`). Or run `/pmine schematic create mymine` directly.

The plugin then:

- Saves `plugins/XPrivateMines/schematics/mymine.schem`
- Writes the full `schematic-settings.mymine` entry (including the mine size, worked out from your mine region)
- Reloads the schematic so it's usable immediately

A permission `xprivatemines.schematic.mymine` is assigned automatically.

### Step 8 — Assign permissions and test

Grant `xprivatemines.schematic.mymine` to anyone who should be able to use it (or to your `default` group for everyone), then:

```
/pmine create mymine
/pmine tp
```

Verify the spawn point, mine some blocks until the auto-reset triggers, and confirm only the inner region refills. Test `/pmine expand` too.

> **Spacing note:** the creator reports your build's size after creating. Make sure `space-between-mines` in `config.yml` is at least the largest horizontal dimension of your build, so mines never overlap on the grid.

---

## Creator Command Reference

Every button has a command equivalent (alias: `/pmine sch`):

| Command | Action |
|---|---|
| `/pmine schematic` | Open the setup GUI |
| `/pmine schematic wand` | Get the selection wand |
| `/pmine schematic build` | Save the current selection as the **build** region |
| `/pmine schematic mine` | Save the current selection as the **mine** region |
| `/pmine schematic region` | Save the current selection as the **protection** region |
| `/pmine schematic spawn` | Capture your position as the spawn point |
| `/pmine schematic reset` | Capture your position as the reset point |
| `/pmine schematic afk` | Capture your position as the AFK Block (optional) |
| `/pmine schematic flags` | Open the region flags editor |
| `/pmine schematic status` | Show a chat checklist of what's captured / missing |
| `/pmine schematic create <name>` | Save the schematic and register it |
| `/pmine schematic cancel` | Discard the current setup |

---

## Fine-Tuning After Creation

The creator writes sensible defaults you can adjust in `schematic-settings.yml`, then apply with `/pmine reload`:

| Field | Default | Meaning |
|---|---|---|
| `max-expand` | `10` | How many times a mine can be expanded |
| `expand-cost` | `1000000.0` | Cost per expansion level |
| `bedrock-walls` | `false` | Wrap the mine with a bedrock floor/walls on reset |
| `permission` | `xprivatemines.schematic.<name>` | Permission required to use `/pmine create <name>` |

See [schematic-settings.yml](https://github.com/Drawethree/X-PrivateMines/wiki/schematic-settings.yml) for the complete field reference and WorldGuard flag list.

---

## Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `mine` region includes walls or floor | Walls get replaced with ore on reset | Re-select only the hollow inner void for the **Mine** region |
| `protection` region too small | Players can build/break outside the mine | Re-select the **Protection** region to fully cover the build |
| Points captured in different worlds | Create is refused | Build and capture everything in a single world |
| `space-between-mines` smaller than the build | Mines overlap each other | Raise `space-between-mines` in `config.yml` to at least the build's largest horizontal size |

---

## Appendix: Manual Setup

The original workflow, for advanced users who prefer to manage `.schem` files and config by hand. The [in-game creator](#the-in-game-creator-recommended) automates all of this.

### Coordinate system

The plugin always pastes schematics at **Y=100** in the `private_mines` world. Each mine gets a unique X/Z based on `last-x`, `last-z`, and `space-between-mines` in `config.yml`. In `schematic-settings.yml`:

- **X and Z values** are offsets added to the mine's paste X/Z.
- **Y values** are absolute world Y coordinates.

```
World X = paste_X + config_X
World Y = config_Y            (absolute — not offset)
World Z = paste_Z + config_Z
```

### Steps

1. **Build** your mine shell in a creative world, leaving the inner region hollow.
2. Stand at your chosen reference point (recommended: **X=0, Z=0**) and run `//copy`. The position you stand at becomes the clipboard origin — all X/Z offsets are measured from it.
3. `/schematic save mymine` (letters, numbers, hyphens only).
4. `/tp 0 100 0`, then `//paste`. Your clipboard origin now lands at `(0, 100, 0)`.
5. Walk to each point and press **F3** to read coordinates for:

   | Value | What it defines |
   |---|---|
   | `spawn` | `/pmine tp` destination (`x;y;z;yaw;pitch`) |
   | `reset-teleport` | Reset destination (`x;y;z;yaw;pitch`) |
   | `mine.pos1` / `mine.pos2` | Diagonal corners of the hollow inner region (`x;y;z`) |
   | `region.pos1` / `region.pos2` | Diagonal corners of the protected zone (`x;y;z`) |

   With the paste at `(0, 100, 0)`, the X and Z you read are your config offsets directly, and the Y is used as-is.
6. Copy `plugins/FastAsyncWorldEdit/schematics/mymine.schem` to `plugins/XPrivateMines/schematics/mymine.schem` — the file name (minus `.schem`) must match your config key.
7. Add an entry under `schematic-settings:` in `schematic-settings.yml`:

   ```yaml
   schematic-settings:
     mymine:
       permission: xprivatemines.schematic.mymine
       mine-size: 11          # actual NxN width of the hollow inner region
       bedrock-walls: false
       max-expand: 5
       expand-cost: 500000
       spawn: 0;103;0;0.0;0.0
       reset-teleport: 0;103;0;0.0;0.0
       mine:
         pos1: -5;85;-5
         pos2: 5;96;5
         priority: 2
         wg-flags:
           block-break: ALLOW
       region:
         pos1: -20;70;-20
         pos2: 20;120;20
         priority: 1
         wg-flags:
           build: DENY
           block-break: DENY
   ```

8. `/pmine reload`, then `/pmine create mymine` to test.

### Manual "common mistakes"

| Mistake | Symptom | Fix |
|---|---|---|
| `mine-size` doesn't match actual inner region | Reset fills too many/few blocks | Set `mine-size` to the real width between your `mine` corners |
| `//copy` from wrong reference point | All offsets are shifted | Re-copy while standing at X=0, Z=0 and re-measure |
| File not copied / name mismatch | "Invalid schematic name" error | Copy the `.schem` into `plugins/XPrivateMines/schematics/` and match the config key exactly |
| Forgot `/pmine reload` | New schematic not recognised | Run `/pmine reload` after every config change |

---

## See Also

- [schematic-settings.yml](https://github.com/Drawethree/X-PrivateMines/wiki/schematic-settings.yml) — Full field reference and WorldGuard flag list
- [Commands & Permissions](https://github.com/Drawethree/X-PrivateMines/wiki/Commands-&-Permissions) — Permission reference
- [Setup](https://github.com/Drawethree/X-PrivateMines/wiki/Setup) — Server setup guide
