# config.yml

Main configuration file for X-PrivateMines. Located at `/plugins/XPrivateMines/config.yml`.

After editing, run `/pmine reload` to apply changes.

---

## Full Default File

```yaml
use-minimessage: true
# Enables MiniMessage formatting in titles, messages, and GUI text.
# Set to false to use legacy & color codes instead (not recommended).

enable-debug: false
# Enables extra debug logging in the console. Useful when troubleshooting issues.

enable-metrics: false
# Enables anonymous bStats plugin metrics.

private-mines-world: private_mines
# Name of the world where private mines are placed.
# This world is auto-created on first startup if it does not exist.

last-x: 0
last-z: 0
# INTERNAL USE ONLY — tracks the paste coordinates for the next mine.
# ⚠️ Do NOT modify these values manually!

default-entry-fee: 500000.0
# Default entry fee a player must pay to enter another player's mine.

min-entry-fee: 0.0
max-entry-fee: 1000000.0
# Allowed range for entry fees players can set.

min-tax: 0.0
max-tax: 30.0
# Allowed range (in percent) for mine tax players can set.

default-tax: 10
# Default tax percentage when a mine is created.

space-between-mines: 250
# Distance in blocks between each mine's paste location.
# Do not change after mines have already been created.

teleport-on-create: true
# Teleport a player to their mine the moment it is created. Set false to leave them where they are.

teleport-existing-on-create: true
# When a player who already owns a mine runs /pmine create, teleport them to their existing mine instead of only warning them. Set false to just show the "already have a mine" message.

default-reset-percentage: 50
# Default percentage of blocks that must be mined before auto-reset triggers.

min-reset-percentage: 30
max-reset-percentage: 90
# Allowed range for the reset percentage players can configure.

reset-check-interval-seconds: 2
# How often (in seconds) the plugin checks whether mines need to auto-reset.

# Auto Expand / Auto Upgrade.
# Each mine owner toggles these per mine in the mine settings menu. When on, the mine buys the
# next expand level / the next tier every time it resets, as soon as the owner can afford it -
# charged at the normal expand/upgrade cost, exactly as if they had clicked the button.
# At most one step is bought per reset (expand is tried first, then upgrade), and the owner has
# to be online for it to fire.
# 'enabled' turns the feature on server-wide; when false the menu toggle is hidden and mines that
# already have it saved stay dormant. 'default-for-new-mines' is the starting value for a
# freshly created mine.
auto-expand:
  enabled: true
  default-for-new-mines: false

auto-upgrade:
  enabled: true
  default-for-new-mines: false

packet-mines: false
# Packet-based (virtual) mines: ore blocks inside the mining region exist only on players'
# clients and in an in-memory store — resets are instant with zero world lag, and remaining-block
# counts are exact. The schematic shell and bedrock walls stay real blocks.
# REQUIRES 'allow-flight=true' in server.properties (players stand on virtual blocks).
# Supported on Spigot or Paper 1.20+ (incl. 26.x); older versions auto-fall back to the classic
# real-block reset. X-Prison integration (autosell, enchants, bombs) requires X-Prison 2026.3.0.0+.
# Mined progress is memory-only: mines render fully filled again after a server restart.
# See the Packet Mines wiki page for full details.

packet-mines-settings:
  break-effects: true
  # Broadcast block-break particles + sound to other players viewing the mine.
  vanilla-drops-to-inventory: true
  # Only used when X-Prison is NOT installed: put the mined block into the digger's inventory.
  dig-leniency: 0.85
  # Fraction of the vanilla-computed break time accepted at dig completion (tolerates timing skew).
  teleport-on-reset: false
  # Packet resets are instant; enable to restore the legacy teleport-to-reset-location behavior.
  clear-real-interior: true
  # Packet mines render ore as a client-side overlay over server-side AIR. When a mine is created,
  # expanded or upgraded, this wipes any REAL blocks left in the mining area to air, so a custom
  # schematic whose mining area contains real blocks (e.g. bedrock) doesn't show through and leave
  # the mine unmineable. Runs at most once per size/tier change, never per reset. Set false only if
  # every packet-mine schematic is guaranteed to have an empty (air) mining area.
  store-eviction-minutes: 0
  # Free the in-memory block store of mines nobody is viewing every N minutes (0 = disabled).
  # Note: evicting loses that mine's mined-out progress — it renders fully filled again.
  max-digs-per-tick: 2000
  # TPS safety net: how many queued digs are processed per tick (0 = unlimited). Sized far above any
  # legitimate rate, so it only spreads a pathological packet flood across ticks; excess rolls to the
  # next tick, nothing is lost. Raise it for very large servers.
  max-queued-digs: 20000
  # Memory safety net: hard cap on pending dig packets (0 = unbounded). Only reached under a genuine
  # flood, at which point the oldest pending digs are dropped and the client re-syncs.

auto-save-interval-seconds: 90
# How often (in seconds) the plugin saves all mine data to mines.yml.

economy:
  type: Vault
  # Economy provider. Options: Vault, X-Prison, ExcellentEconomy, PlayerPoints
  currency: tokens
  # Currency name — only used when type is X-Prison or ExcellentEconomy.

player-cooldowns:
  mine-reset: 10
  # Cooldown in seconds between manual mine resets per player.
  # Shared by /pmine reset, the menu button and the reset hotkey below.
  block-change: 86400
  # Cooldown in seconds between mine block changes per player. Default is 86400 (1 day).

mine-reset-hotkey:
  enabled: false
  # Reset your mine by pressing the drop key (Q) while holding a pickaxe, anywhere in your own mine.
  require-sneak: true
  # true = sneak + Q (recommended), false = plain Q.

main-command:
  - pmine
  - mine
  - privatemine
# Command aliases for the main plugin command (requires restart to change).

gui:
  blocks:
    - STONE
    - COBBLESTONE
    - COAL_ORE
    - IRON_ORE
    - DEEPSLATE_IRON_ORE
    - COPPER_ORE
    - GOLD_ORE
    - DEEPSLATE_GOLD_ORE
    - REDSTONE_ORE
    - DEEPSLATE_REDSTONE_ORE
    - LAPIS_ORE
    - DEEPSLATE_LAPIS_ORE
    - EMERALD_ORE
    - DEEPSLATE_EMERALD_ORE
    - DIAMOND_ORE
    - DEEPSLATE_DIAMOND_ORE
    - NETHER_QUARTZ_ORE
    - NETHER_GOLD_ORE
    - IRON_BLOCK
    - COPPER_BLOCK
    - GOLD_BLOCK
    - LAPIS_BLOCK
    - REDSTONE_BLOCK
    - EMERALD_BLOCK
    - DIAMOND_BLOCK
    - ANCIENT_DEBRIS
    - NETHERITE_BLOCK
  # Blocks available in the block-change GUI. Use Bukkit material names, or custom-block
  # ids from a supported provider (when that plugin is installed):
  #   ItemsAdder: itemsadder:ruby_block   (real namespaced id)
  #   Nexo:       nexo:ruby_ore           (nexo: prefix + bare id)
  #   Oraxen:     oraxen:ruby_ore         (oraxen: prefix + bare id)
  # Restrict specific blocks with: xprivatemines.block.[MATERIAL]
  # (for custom blocks: xprivatemines.block.[provider].[id])

sounds:
  click: UI_BUTTON_CLICK
  success: ENTITY_PLAYER_LEVELUP
  info: BLOCK_NOTE_BLOCK_PLING
  error: BLOCK_NOTE_BLOCK_BASS
  teleport: ENTITY_ENDERMAN_TELEPORT
  open: BLOCK_WOODEN_DOOR_OPEN
  close: BLOCK_WOODEN_DOOR_CLOSE
  upgrade: UI_TOAST_CHALLENGE_COMPLETE
# Sound effects for various plugin actions.
# Use Bukkit Sound enum names. Set to "" to disable a sound.

placeholders:
  xprivatemines_is_open:
    true: "✔ Open"
    false: "✖ Closed"
  xprivatemines_has:
    true: "true"
    false: "false"
# Display strings for %xprivatemines_open% and %xprivatemines_has%.
# Supports MiniMessage formatting.

mine-name:
  max-length: 32
# Maximum character length of a custom mine name set with /pmine setname.

mine-motd:
  max-length: 128
  show-to-owner: false
# max-length: Maximum character length of the mine MOTD set with /pmine setmotd.
# show-to-owner: If true, the mine owner also sees their own MOTD when entering their mine.

leaderboard:
  categories:
    tier:
      enabled: true
      display-name: "Top Tiers"
      gui-title: "<gradient:#FFD700:#FFA500><bold>Leaderboard</bold></gradient> <gray>- Top Tiers"
      item-name: "<yellow><bold>#%rank%</bold> <white>%mine_name%"
      item-lore:
        - " "
        - "<gray>Owner: <yellow>%owner%"
        - "<gray>Tier: <green>%tier%"
        - "<gray>Size: <aqua>%size%x%size%"
        - " "
        - "<yellow>➤ Click to visit"
    size:
      enabled: true
      display-name: "Biggest Mines"
      gui-title: "<gradient:#FFD700:#FFA500><bold>Leaderboard</bold></gradient> <gray>- Biggest Mines"
      item-name: "<yellow><bold>#%rank%</bold> <white>%mine_name%"
      item-lore:
        - " "
        - "<gray>Owner: <yellow>%owner%"
        - "<gray>Size: <aqua>%size%x%size%"
        - " "
        - "<yellow>➤ Click to visit"
    tax:
      enabled: true
      display-name: "Highest Tax"
      gui-title: "<gradient:#FFD700:#FFA500><bold>Leaderboard</bold></gradient> <gray>- Highest Tax"
      item-name: "<yellow><bold>#%rank%</bold> <white>%mine_name%"
      item-lore:
        - " "
        - "<gray>Owner: <yellow>%owner%"
        - "<gray>Tax: <red>%tax%%"
        - " "
        - "<yellow>➤ Click to visit"
    fee:
      enabled: true
      display-name: "Highest Entry Fee"
      gui-title: "<gradient:#FFD700:#FFA500><bold>Leaderboard</bold></gradient> <gray>- Highest Entry Fee"
      item-name: "<yellow><bold>#%rank%</bold> <white>%mine_name%"
      item-lore:
        - " "
        - "<gray>Owner: <yellow>%owner%"
        - "<gray>Entry Fee: <gold>%fee%"
        - " "
        - "<yellow>➤ Click to visit"
# Leaderboard categories for /pmine top. Each category is independently configurable.
# item-lore placeholders: %rank%, %mine_name%, %owner%, %tier%, %size%, %tax%, %fee%
```

---

## Packet-Based Mines

`packet-mines` and the `packet-mines-settings` block enable **packet-based (virtual) mines** — the ore inside every mining region exists only on players' clients and in an in-memory store, giving instant, lag-free resets. It is off by default; the classic real-block reset runs when it is `false`.

Requires `allow-flight=true` in `server.properties`, supports Spigot/Paper 1.20+ (older versions auto-fall back), and integrates with X-Prison 2026.3.0.0+. See the full **[Packet Mines](Packet-Mines)** page for how it works, requirements, limitations and the setting reference.

## Economy Types

| Value | Plugin Required | Notes |
|---|---|---|
| `Vault` | Any Vault-compatible plugin | Most common option |
| `X-Prison` | X-Prison | Uses the `currency` field for token type |
| `ExcellentEconomy` | CoinsEngine | Uses the `currency` field for coin type |
| `PlayerPoints` | PlayerPoints | Uses points as currency |

## Auto Expand & Auto Upgrade

*Added in 2026.3.0.10.*

Two per-mine settings that let a mine grow itself. When a mine owner switches one on from the **mine settings menu**, the mine buys its next expand levels (and tiers) as soon as the owner can afford them — at the normal expand/upgrade cost, exactly as if they had clicked the button themselves. A repeating task does the checking; see the interval below.

```yaml
auto-expand:
  enabled: true
  default-for-new-mines: false

auto-upgrade:
  enabled: true
  default-for-new-mines: false

auto-progress-check-interval-seconds: 10
```

| Option | Default | Description |
|---|---|---|
| `auto-expand.enabled` | `true` | Turns Auto Expand on server-wide. When `false` the menu button is hidden and any mine that already has it saved stays dormant. |
| `auto-expand.default-for-new-mines` | `false` | Whether a freshly created mine starts with Auto Expand already on. |
| `auto-upgrade.enabled` | `true` | Same, for Auto Upgrade. |
| `auto-upgrade.default-for-new-mines` | `false` | Whether a freshly created mine starts with Auto Upgrade already on. |
| `auto-progress-check-interval-seconds` | `10` | How often (in seconds) every mine is checked for an Auto Expand / Auto Upgrade step. *Added in 2026.3.0.11.* |

How it behaves:

- **A repeating task checks every mine**, on the interval set by `auto-progress-check-interval-seconds`. Progression is deliberately *not* tied to the reset: an owner who has the currency gets the step on the next check instead of waiting for their mine to hit the reset threshold. *(Before 2026.3.0.11 it ran once per mine reset.)*
- **Each check buys everything the owner can afford** — every affordable tier and every affordable expand level, in one go. The tier upgrade is charged first; the mine only widens on a pass that actually gained a tier, or once it is already at max tier, so an owner is never left with a huge mine of the cheapest block. With Auto Upgrade off, Auto Expand runs on its own. *(Before 2026.4.0.1 the expand was charged first; before 2026.3.0.11 only one step was bought per reset.)* The mine is repainted once for the whole jump, not once per level.
- **The owner must be online.** The purchase goes through the normal player economy path, and the owner gets the usual expand/upgrade title, sound and message when it happens.
- **Nothing is free.** The mine is charged the same `expand-cost` from [schematic-settings.yml](schematic-settings.yml) and the same `upgrade-cost` from [mine-tiers.yml](mine-tiers.yml) a manual click would cost. When the owner cannot afford the next step, nothing happens — no error, no spam.
- **The toggles are saved per mine** in `mines.yml`, so they survive restarts.

> ⚠️ With both toggles on and a generous `max-expand`, a wealthy owner's mine can jump straight to its maximum size on the first check. That is intended — but do check that your schematic's mining area is sized for it, especially on packet mines: a mining region that grows into solid schematic terrain has to have those real blocks cleared out, and `packet-mines-settings.clear-real-interior` (on by default) is what does it. See [Packet Mines](Packet-Mines).

Players toggle them with the two buttons in the mine settings menu (`toggle-auto-expand` and `toggle-auto-upgrade` in [guis.yml](guis.yml)), and the current state is readable through `%xprivatemines_auto_expand%` and `%xprivatemines_auto_upgrade%` — see [Placeholders](Placeholders).

> 💡 Turning `default-for-new-mines` on for both is a quick way to give an OP-prison server a hands-off feel: mines simply keep growing as players earn. On a slower economy leave them off and let players opt in.

## Mine Lighting

*Added in 2026.3.0.13.*

```yaml
relight-after-region-change: true
```

| Option | Default | Description |
|---|---|---|
| `relight-after-region-change` | `true` | Recompute lighting for a mine's mining area after it is created, expanded or shrunk. |

Carving a mine out of solid terrain turns blocks into air without moving the stored light, so the area keeps the darkness it had while it was solid. On [packet mines](Packet-Mines) — whose ore is a client-side overlay with no light of its own — that shows up as a pitch-black patch of mine until the chunk happens to be reloaded.

The relight runs **once per region change, never per reset** (a reset swaps one solid block for another; light does not move), off the main thread, over the mining area only, in FAWE's `OPTIMAL` mode. With `enable-debug: true` the log reports how long each one took, so you can measure it against your own mine sizes.

Set it to `false` if you would rather have the dark patches than the relight cost. Schematics whose mining area is already hollow do not need it either way — nothing there was ever solid, so the light was right to begin with.

## Mine Reset Hotkey

Lets players reset their mine by pressing the **drop key (Q)** while holding a pickaxe, instead of running `/pmine reset` or opening the menu. **Disabled by default.**

```yaml
mine-reset-hotkey:
  enabled: true
  require-sneak: true
```

| Option | Default | Description |
|---|---|---|
| `enabled` | `false` | Turns the hotkey on. |
| `require-sneak` | `true` | `true` = sneak + Q, `false` = plain Q. |

The hotkey is intentionally narrow:

- It only fires **inside the player's own mine** — anywhere in the mine's region, including standing on top of the mining area. Dropping a pickaxe anywhere else — including in someone else's mine — works normally.
- It requires the existing `xprivatemines.command.reset` permission, so players who cannot use `/pmine reset` cannot use the hotkey either. A player who presses the key without it gets the no-permission message.
- It works even where a pickaxe cannot normally be dropped: X-Prison's "you can't drop your pickaxe" protection and similar features cancel the drop, but the keypress is still read *(since 2026.3.0.9 — before that the hotkey silently did nothing for those players)*. X-Prison 2026.3.2.x or newer is needed for it to stop printing its message on a successful reset.
- Each player can turn it off for their own pickaxe in X-Prison's **Pickaxe Settings** menu (**Reset Mine on Pickaxe Drop**, X-Prison 2026.3.11.1 or newer). With it off, Q drops that pickaxe normally inside their mine. This is an extra opt-out only: `enabled` here must still be `true` for anyone to use the hotkey *(since 2026.4.0.5)*.
- It shares the `player-cooldowns.mine-reset` cooldown with `/pmine reset` and the menu button, so the three cannot be alternated to reset faster than the cooldown allows. While the cooldown is active the keypress is consumed (the pickaxe stays in hand) and the player gets the usual cooldown message.

**Keep `require-sneak: true` unless you have a reason not to.** Plain Q means every attempt to drop a pickaxe inside your own mine becomes a reset, which surprises players and can collide with other plugins that use the drop key.

> ⚠️ With `packet-mines` disabled, every reset is a FastAsyncWorldEdit paste. A key players can hold down is far easier to spam than a menu button, so set a sensible `player-cooldowns.mine-reset` (30–60 seconds is reasonable) before enabling this on a busy server. With packet mines on, resets are in-memory and this matters much less.

## Block Permissions

Each block in `gui.blocks` can be locked behind a permission. Add `xprivatemines.block.[MATERIAL]` to a rank to allow only that rank to select that block. Players without the permission see the block as **locked** in the GUI.

For custom blocks the permission uses the id with the separator replaced by a dot — e.g. `itemsadder:ruby_block` → `xprivatemines.block.itemsadder.ruby_block`, `nexo:ruby_ore` → `xprivatemines.block.nexo.ruby_ore`.

## Custom Block Support (ItemsAdder / Nexo / Oraxen)

X-PrivateMines integrates with [ItemsAdder](https://www.spigotmc.org/resources/73355/), [Nexo](https://nexomc.com) and [Oraxen](https://oraxen.com) as optional dependencies. When one is installed, you can use its custom block ids anywhere vanilla materials are accepted:

- `gui.blocks` in this file (block-change GUI),
- block weights in [mine-tiers.yml](mine-tiers.yml),
- the `material:` field of any menu item in [guis.yml](guis.yml),
- the `/pmine forcesetblock` command.

Write ids like this — ItemsAdder uses its own real namespace, while Nexo and Oraxen ids need the provider prefix:

```yaml
blocks:
  - itemsadder:ruby_block   # ItemsAdder
  - nexo:ruby_ore           # Nexo
  - oraxen:ruby_ore         # Oraxen
```

Custom blocks fill and reset at full speed and drop correctly when mined. All three providers may be installed at once. If a provider is not installed, its ids fall back to stone (with a console warning) and vanilla entries are unaffected. See [Frequently Asked Questions](Frequently-Asked-Questions) for details.

## Sounds

Use any [Bukkit Sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html) enum name. Set a value to `""` to disable that specific sound.
