# afk-block.yml

Settings of the [AFK Block](AFK-Block) (2026.4.2.0+). The file is created on first start. Everything
applies on `/pmine reload` except `command:`, which needs a restart.

Unlike the other files, missing **tiers** and **permission bonuses** are not filled back in from the
defaults: delete a tier or a bonus and it stays deleted. Single settings you leave out fall back to
their default.

---

## Settings

### General

| Key | Default | Description |
|---|---|---|
| `enabled` | `true` | Switch the AFK Block off for the whole server |
| `command.name` | `afkblock` | Name of the player command (restart to change) |
| `command.aliases` | `afk-block`, `afkb` | Aliases of the command |

### Activation

| Key | Default | Description |
|---|---|---|
| `activation.radius` | `3.0` | Distance in blocks from the AFK Block within which a player mines |
| `activation.check-interval-ticks` | `10` | How often players are checked for standing at an AFK Block |
| `activation.require-pickaxe` | `true` | Players must hold a pickaxe. X-Prison still decides which enchants proc |
| `activation.allowed-tools` | `[]` | Materials that count as a pickaxe. Empty = any `*_PICKAXE` |
| `activation.allow-visitors` | `true` | Visitors may use the AFK Block of an open mine (the owner's tax applies) |

### Performance

| Key | Default | Description |
|---|---|---|
| `performance.max-breaks-per-tick` | `500` | AFK breaks for the whole server in one tick (`0` = unlimited). Players share it fairly |
| `performance.max-breaks-per-player-per-tick` | `20` | AFK breaks for one player in one tick |

### Virtual mine

The invisible copy of the mine that the AFK Block mines. See [How it works](AFK-Block#how-it-works).

| Key | Default | Description |
|---|---|---|
| `virtual-mine.gap-below-plot` | `8` | Empty blocks between the plot's bottom (or the mine's floor, if lower) and the copy's top |
| `virtual-mine.max-volume` | `4000000` | Largest copy in blocks. A mine bigger than this gets a shorter copy |
| `virtual-mine.refill-at-percentage` | `10` | The copy refills when this % of its blocks is left |
| `virtual-mine.region-priority-bonus` | `1` | Priority of the copy's WorldGuard region = highest mine/plot priority + this |
| `virtual-mine.wg-flags` | `build`, `block-break`, `upc-enchants`: `ALLOW` | Flags of the copy's region `<mine-uuid>_afk`. Keep `upc-enchants: ALLOW` or X-Prison enchants will not proc |

### Hologram

Shown on Minecraft 1.19.4 and newer.

| Key | Default | Description |
|---|---|---|
| `hologram.enabled` | `true` | Show a hologram at every AFK Block |
| `hologram.offset` | `0.5`, `2.6`, `0.5` | Position relative to the AFK Block's block corner |
| `hologram.lines` | 3 lines | Text. Placeholders: `%owner%`, `%mine_name%`, `%command%` |
| `hologram.billboard` | `CENTER` | `CENTER` (always faces the player), `FIXED`, `VERTICAL` or `HORIZONTAL` |
| `hologram.see-through` | `false` | Visible through blocks |
| `hologram.shadow` | `true` | Text shadow |
| `hologram.view-range` | `1.0` | View distance multiplier |
| `hologram.refresh-ticks` | `40` | How often holograms are checked, respawned and redrawn |

### Display

| Key | Default | Description |
|---|---|---|
| `display.update-interval-ticks` | `20` | How often the title / action bar is refreshed |
| `display.title` | `true` | Title + subtitle while mining (`titles.afk-block` in [messages.yml](messages.yml#afk-block)) |
| `display.actionbar` | `false` | Action bar while mining (`afk-block-actionbar`) |
| `display.start-stop-messages` | `true` | `afk-block-start` / `afk-block-stop` chat messages |

### Upgrade economy

| Key | Default | Description |
|---|---|---|
| `upgrade-economy.type` | `default` | `default` (the economy in `config.yml`), `Vault`, `X-Prison`, `ExcellentEconomy` or `PlayerPoints` |
| `upgrade-economy.currency` | `default` | Currency id for X-Prison and ExcellentEconomy |

### Tiers

Each tier has a number, its blocks per second (`bps`) and its `cost`. Every player starts at the
lowest tier, whose cost is ignored. Costs can be as large as you need (`'1000000000000000000000'`).
A tier may pay in its own currency:

```yaml
tiers:
  7:
    bps: 5.0
    cost: 2500
    economy:
      type: X-Prison
      currency: tokens
```

If you remove a tier that players already reached, they are moved to the highest tier at or below it.

### Permission bonuses

| Key | Default | Description |
|---|---|---|
| `permission-bonuses.stack` | `false` | `true` = add up every bonus the player has; `false` = only the highest |
| `permission-bonuses.bonuses.<id>.permission` | | Permission that grants the bonus |
| `permission-bonuses.bonuses.<id>.bps` | | Extra blocks per second |

---

## Other places

- `afk-block: x;y;z` per schematic: [schematic-settings.yml](schematic-settings.yml#field-reference)
- Messages and the title: [messages.yml](messages.yml#afk-block)
- Menu: [guis.yml](guis.yml#afk-block-gui)
- Player tiers are saved in `plugins/XPrivateMines/afk-players.yml`.

---

## Full Default File

```yaml
# ============================================================================
#  AFK Block
# ============================================================================
# Players standing near their mine's AFK Block mine automatically. Every block
# is a real mining event for X-Prison: autosell, enchant procs (including area
# enchants like Explosive, Layer and Nuke), pickaxe exp, quests, block stats and
# the mine owner's tax all work exactly like mining by hand.
#
# Requires X-Prison 2026.3.0.0+ (2026.3.1.0+ for whole-mine enchants such as Nuke).
# Without X-Prison the feature stays off.
#
# Where is a mine's AFK Block?
#   - schematic-settings.yml: 'afk-block: x;y;z' on a schematic (an offset like the
#     spawn point). Applies to every mine of that schematic, old and new.
#   - /pmine setafk           - mine owners place it where they stand (in their plot)
#   - /pmine forcesetafk <p>  - admins place it in another player's mine
#   - /pmine schematic        - the in-game schematic creator has an "AFK Block" step
#
# Changing 'command' needs a restart; everything else applies on /pmine reload.
# ============================================================================

enabled: true

command:
  name: afkblock
  aliases:
    - afk-block
    - afkb

activation:
  # Distance (blocks) from the AFK Block within which a player mines.
  radius: 3.0
  # How often (ticks) players are checked for standing at an AFK Block.
  check-interval-ticks: 10
  # Players must hold a pickaxe. X-Prison still decides which enchants proc.
  require-pickaxe: true
  # Tools that count as a pickaxe. Empty = any *_PICKAXE material.
  allowed-tools: []
  # Let visitors use the AFK Block of an open mine (the owner's tax applies).
  allow-visitors: true

performance:
  # Simulated breaks for the whole server in one tick (0 = unlimited).
  max-breaks-per-tick: 500
  # Simulated breaks for one player in one tick.
  max-breaks-per-player-per-tick: 20

# Each mine's AFK Block mines an invisible copy of the mine (same size, same blocks),
# placed in the empty space below the mine's plot. It is never shown to anyone and
# never touches the real mine.
virtual-mine:
  # Empty blocks between the plot's bottom (or the mine's floor) and the copy's top.
  gap-below-plot: 8
  # Largest copy allowed, in blocks. A taller mine gets a shorter copy.
  max-volume: 4000000
  # The copy refills when this % of it is left.
  refill-at-percentage: 10
  # Priority of the copy's WorldGuard region = highest mine/plot priority + this.
  region-priority-bonus: 1
  # Flags of the copy's WorldGuard region (<mine-uuid>_afk).
  wg-flags:
    build: ALLOW
    block-break: ALLOW
    upc-enchants: ALLOW

hologram:
  enabled: true
  # Offset from the AFK Block's block corner.
  offset:
    x: 0.5
    y: 2.6
    z: 0.5
  # Placeholders: %owner% %mine_name% %command%
  lines:
    - '<red><bold>AFK Block</bold></red>'
    - '<gray>Get close to this hologram to start mining while AFK</gray>'
    - '<gray>TIP: You can upgrade your AFK Block by using /%command%</gray>'
  # CENTER (always faces the player), FIXED, VERTICAL or HORIZONTAL
  billboard: CENTER
  see-through: false
  shadow: true
  view-range: 1.0
  # How often (ticks) holograms are checked, respawned and redrawn.
  refresh-ticks: 40

display:
  # How often (ticks) the title / action bar is refreshed.
  update-interval-ticks: 20
  # Title + subtitle: 'titles.afk-block' in messages.yml
  title: true
  # Action bar: 'afk-block-actionbar' in messages.yml
  actionbar: false
  # 'afk-block-start' / 'afk-block-stop' chat messages
  start-stop-messages: true

# Default economy for upgrades.
# type: default (the economy in config.yml), Vault, X-Prison, ExcellentEconomy, PlayerPoints
# currency: the currency id for X-Prison / ExcellentEconomy
upgrade-economy:
  type: default
  currency: default

# Upgrade tiers. Every player starts at the lowest tier (its cost is ignored).
# A tier may pay in its own currency:
#   economy:
#     type: X-Prison
#     currency: tokens
tiers:
  1:
    bps: 1.0
    cost: 0
  2:
    bps: 1.5
    cost: 1000000
  3:
    bps: 2.0
    cost: 5000000
  4:
    bps: 2.5
    cost: 25000000
  5:
    bps: 3.0
    cost: 100000000
  6:
    bps: 4.0
    cost: 500000000

# Extra blocks per second from permissions (ranks, VIP).
permission-bonuses:
  # true = add up every matching bonus, false = only the highest one.
  stack: false
  bonuses:
    vip:
      permission: xprivatemines.afkblock.bonus.vip
      bps: 0.5
    mvp:
      permission: xprivatemines.afkblock.bonus.mvp
      bps: 1.0
```
