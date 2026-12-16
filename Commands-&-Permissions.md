# Commands & Permissions

`[]` = Required argument &nbsp;&nbsp; `{}` = Optional argument

Main command aliases: `/pmine`, `/mine`, `/privatemine` (configurable in `config.yml`)

---

## Player Commands

| Command | Description | Permission |
|---|---|---|
| `/pmine` or `/pmine help` | Opens the mine GUI (or shows command help) | `xprivatemines.command.help` |
| `/pmine create [schematic_name]` | Creates a new private mine | `xprivatemines.command.create` |
| `/pmine tp` | Teleports you to your mine | `xprivatemines.command.tp` |
| `/pmine reset` | Manually resets your mine (can also be bound to the drop key — see [Mine Reset Hotkey](config.yml#mine-reset-hotkey)) | `xprivatemines.command.reset` |
| `/pmine upgrade` | Upgrades your mine to the next tier | `xprivatemines.command.upgrade` |
| `/pmine expand` | Expands your mine by one level | `xprivatemines.command.expand` |
| `/pmine open` | Opens your mine to the public | `xprivatemines.command.open` |
| `/pmine close` | Closes your mine from the public | `xprivatemines.command.close` |
| `/pmine entryfee [amount]` | Sets the entry fee visitors must pay | `xprivatemines.command.entryfee` |
| `/pmine tax [amount]` | Sets your mine's tax percentage | `xprivatemines.command.tax` |
| `/pmine claim` | Claims accumulated tax earnings | `xprivatemines.command.claim` |
| `/pmine kick [player]` | Kicks a player from your mine | `xprivatemines.command.kick` |
| `/pmine ban [player]` | Bans a player from your mine | `xprivatemines.command.ban` |
| `/pmine unban [player]` | Unbans a player from your mine | `xprivatemines.command.unban` |
| `/pmine list` | Opens GUI showing all public mines | `xprivatemines.command.list` |
| `/pmine setname [name\|clear]` | Sets (or clears) a custom display name for your mine | `xprivatemines.command.setname` |
| `/pmine setmotd [message\|clear]` | Sets (or clears) the MOTD shown to players entering your mine | `xprivatemines.command.setmotd` |
| `/pmine top [category]` | Opens the leaderboard GUI (`tier`, `size`, `tax`, `fee`) | `xprivatemines.command.top` |
| `/pmine setafk [clear]` | Places your mine's [AFK Block](AFK-Block) where you stand (inside your plot), or clears it | `xprivatemines.command.setafk` |

> **Aliases for `/pmine tp`:** `/pmine teleport`, `/pmine go`
> **Aliases for `/pmine adminlist`:** `/pmine alist`
> **Aliases for `/pmine help`:** `/pmine ?`
> **Aliases for `/pmine schematic`:** `/pmine sch`

---

## AFK Block Commands

See [AFK Block](AFK-Block). The command name and aliases are set in [afk-block.yml](afk-block.yml).

| Command | Description | Permission |
|---|---|---|
| `/afkblock` | Opens the AFK Block menu (aliases `/afk-block`, `/afkb`) | `xprivatemines.afkblock.use` |
| `/afkblock tp` | Teleports you to your mine's AFK Block (also `teleport`, `go`) | `xprivatemines.afkblock.use` |
| `/afkblock upgrade` | Buys your next AFK Block tier | `xprivatemines.afkblock.use` |
| `/afkblock settier [player] [tier]` | Sets a player's AFK Block tier | `xprivatemines.afkblock.admin` |

---

## Admin Commands

| Command | Description | Permission |
|---|---|---|
| `/pmine adminlist` | Opens GUI showing all players' mines | `xprivatemines.admin` |
| `/pmine status` | Shows total mine count (owned + unowned) | `xprivatemines.command.status` |
| `/pmine reload` | Reloads all plugin config files | `xprivatemines.command.reload` |
| `/pmine pregen [schematic] [amount]` | Pre-generates a number of mines | `xprivatemines.command.pregen` |
| `/pmine pregenstop` | Stops an ongoing pre-generation | `xprivatemines.command.pregenstop` |
| `/pmine forcecreate [player] [schematic]` | Creates a mine for a specific player | `xprivatemines.command.forcecreate` |
| `/pmine forcedelete [player]` | Deletes a player's private mine | `xprivatemines.command.forcedelete` |
| `/pmine forceupgrade [player] {tier}` | Upgrades mine by 1 tier, or to specified tier | `xprivatemines.command.forceupgrade` |
| `/pmine forceexpand [player] {level}` | Expands mine by 1, or to a specific level | `xprivatemines.command.forceexpand` |
| `/pmine forcesetblock [player] [MATERIAL]` | Sets the block type of a player's mine (vanilla material, or an ItemsAdder / `nexo:` / `oraxen:` custom-block id; omit to revert to tier composition) | `xprivatemines.admin` |
| `/pmine fixblocks [player\|all]` | Removes real blocks left inside a mine's mining area and refills it — the recovery path when a mining region grew over solid schematic blocks (see [Packet Mines](Packet-Mines)) | `xprivatemines.command.fixblocks` |
| `/pmine repair [player\|unowned\|all]` | Re-pastes mines from their schematic and refills them — restores bedrock walls, floor, decoration and island that an expanded mining region grew over. Use `unowned` once after updating from a build before 2026.4.0.3 to clean the recycle pool. Mines are repaired one at a time; players inside are sent to spawn | `xprivatemines.command.repair` |
| `/pmine schematic {action}` | Opens the in-game schematic creator GUI, or runs a setup action: `wand`, `build`, `mine`, `region`, `spawn`, `reset`, `afk`, `flags`, `status`, `create <name>`, `cancel` | `xprivatemines.command.schematic` |
| `/pmine forcesetafk [player] {clear}` | Places another player's [AFK Block](AFK-Block) where you stand (inside their plot), or clears it | `xprivatemines.command.forcesetafk` |
| `/pmine migrate confirm` | Migrates old per-file mine data to `mines.yml` | `xprivatemines.admin` |
| `/pmine addons` | Opens the addon manager GUI | `xprivatemines.admin` |

---

## Permissions Reference

### Admin

| Permission | Description | Default |
|---|---|---|
| `xprivatemines.admin` | Full administrative access | OP |

### Player Commands

| Permission | Command | Default |
|---|---|---|
| `xprivatemines.command.create` | `/pmine create` | true |
| `xprivatemines.command.tp` | `/pmine tp` | true |
| `xprivatemines.command.reset` | `/pmine reset` | true |
| `xprivatemines.command.upgrade` | `/pmine upgrade` | true |
| `xprivatemines.command.expand` | `/pmine expand` | true |
| `xprivatemines.command.open` | `/pmine open` | true |
| `xprivatemines.command.close` | `/pmine close` | true |
| `xprivatemines.command.entryfee` | `/pmine entryfee` | true |
| `xprivatemines.command.tax` | `/pmine tax` | true |
| `xprivatemines.command.claim` | `/pmine claim` | true |
| `xprivatemines.command.kick` | `/pmine kick` | true |
| `xprivatemines.command.ban` | `/pmine ban` | true |
| `xprivatemines.command.unban` | `/pmine unban` | true |
| `xprivatemines.command.list` | `/pmine list` | true |
| `xprivatemines.command.setname` | `/pmine setname` | true |
| `xprivatemines.command.setmotd` | `/pmine setmotd` | true |
| `xprivatemines.command.top` | `/pmine top` | true |
| `xprivatemines.command.help` | `/pmine help` | true |
| `xprivatemines.command.setafk` | `/pmine setafk` | true |

### Admin Commands

| Permission | Command | Default |
|---|---|---|
| `xprivatemines.command.reload` | `/pmine reload` | OP |
| `xprivatemines.command.status` | `/pmine status` | OP |
| `xprivatemines.command.pregen` | `/pmine pregen` | OP |
| `xprivatemines.command.pregenstop` | `/pmine pregenstop` | OP |
| `xprivatemines.command.forcecreate` | `/pmine forcecreate` | OP |
| `xprivatemines.command.forcedelete` | `/pmine forcedelete` | OP |
| `xprivatemines.command.forceupgrade` | `/pmine forceupgrade` | OP |
| `xprivatemines.command.forceexpand` | `/pmine forceexpand` | OP |
| `xprivatemines.command.fixblocks` | `/pmine fixblocks` | OP |
| `xprivatemines.command.repair` | `/pmine repair` | OP |
| `xprivatemines.command.schematic` | `/pmine schematic` | OP |
| `xprivatemines.command.forcesetafk` | `/pmine forcesetafk` | OP |

### AFK Block

| Permission | Description | Default |
|---|---|---|
| `xprivatemines.afkblock.use` | Use AFK Blocks and `/afkblock` | true |
| `xprivatemines.afkblock.admin` | `/afkblock settier` (also allowed by `xprivatemines.admin`) | OP |
| `xprivatemines.afkblock.bonus.<id>` | Extra blocks per second, as configured in `permission-bonuses` of [afk-block.yml](afk-block.yml). Defaults: `vip` (+0.5), `mvp` (+1.0) | false |

### Block Permissions

Control which blocks are available in the block-change GUI per player/rank:

```
xprivatemines.block.[MATERIAL]
```

**Examples:**
- `xprivatemines.block.DIAMOND_ORE` — allows selecting Diamond Ore
- `xprivatemines.block.NETHERITE_BLOCK` — allows selecting Netherite Block

For custom blocks (ItemsAdder / Nexo / Oraxen), replace the separator (`:`) with a dot:
- `xprivatemines.block.itemsadder.ruby_block` — allows selecting the `itemsadder:ruby_block` custom block
- `xprivatemines.block.nexo.ruby_ore` — allows selecting the `nexo:ruby_ore` custom block
- `xprivatemines.block.oraxen.ruby_ore` — allows selecting the `oraxen:ruby_ore` custom block

Blocks without a corresponding permission are accessible to all players. Blocks with a permission show as **locked** in the GUI for players who don't have it.

### Schematic Permissions

Control which schematics players can use with `/pmine create`:

```
xprivatemines.schematic.[schematic_name]
```

**Example:** `xprivatemines.schematic.default` is required for the default `pmine` schematic.
