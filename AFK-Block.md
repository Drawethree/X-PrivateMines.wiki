# AFK Block

Every private mine can have an **AFK Block**: a spot with a hologram where players stand to keep
mining while they are AFK. Each block it mines is a real mining event for X-Prison, so autosell,
enchant procs (including area enchants such as Explosive, Layer and Nuke), pickaxe exp, quests,
block stats and the mine owner's tax all work exactly like mining by hand.

Added in **2026.4.2.0**. All settings are in [afk-block.yml](afk-block.yml).

---

## Requirements

| | |
|---|---|
| **X-Prison** 2026.3.0.0 or newer | Required. Whole-mine enchants such as Nuke need 2026.3.1.0 or newer. Without X-Prison the feature stays off. |
| An empty space below each plot | The private mines world is a void world by default, so this is already true. See [How it works](#how-it-works). |
| Minecraft 1.19.4+ | Only for the hologram. Older servers get the AFK Block without it. |

Works in both mine modes: [Packet Mines](Packet-Mines) and regular FastAsyncWorldEdit mines.

---

## For players

1. Go to your mine's AFK Block: `/afkblock` → **Go to AFK Block**, or `/afkblock tp`.
2. Stand within **3 blocks** of the hologram (`activation.radius`) with a pickaxe in your hand.
3. A title shows your speed and the blocks broken so far, for example **AFK Block (2.0 BPS)** /
   **Blocks Broken: 154**. Walk away and a chat message tells you how many blocks you mined.

Visitors can use the AFK Block of an **open** mine (`activation.allow-visitors`). The owner's tax
applies to them as usual. Players banned from a mine cannot use it.

### Upgrades

`/afkblock` opens a menu with your current tier, your blocks per second (BPS) and the next upgrade.
Tiers belong to the **player**, not the mine, so an upgraded player mines faster at every AFK Block
they use. The default tiers:

| Tier | BPS | Cost |
|---|---|---|
| 1 | 1.0 | free (starting tier) |
| 2 | 1.5 | 1,000,000 |
| 3 | 2.0 | 5,000,000 |
| 4 | 2.5 | 25,000,000 |
| 5 | 3.0 | 100,000,000 |
| 6 | 4.0 | 500,000,000 |

Costs are paid in the economy from `config.yml` unless you set another one in
[afk-block.yml](afk-block.yml#upgrade-economy) (per tier if you like).

### Permission bonuses

Ranks can add extra BPS on top of the tier, for example `xprivatemines.afkblock.bonus.vip` (+0.5)
and `xprivatemines.afkblock.bonus.mvp` (+1.0). Only the highest bonus counts, unless
`permission-bonuses.stack` is `true`. Add as many bonuses as you need.

---

## Placing the AFK Block

A mine's AFK Block is taken from the first of these that is set:

1. **`/pmine setafk`** — the mine owner stands where it should be (inside their own plot).
   `/pmine setafk clear` goes back to the schematic's spot.
2. **`/pmine forcesetafk <player>`** — the same for an admin, in another player's plot.
   `/pmine forcesetafk <player> clear` removes it.
3. **`afk-block: x;y;z`** on the mine's schematic in
   [schematic-settings.yml](schematic-settings.yml#field-reference). This is an offset, like the
   spawn point, so it applies to **every mine of that schematic, old and new**.

A mine with none of these has no AFK Block. The [in-game schematic creator](Custom-Schematic-Setup)
has an optional **AFK Block** step (`/pmine schematic afk`) that writes the `afk-block` offset for you.

Pick a spot players can stand on (the coordinates are the block their feet are in). The hologram
floats above it (`hologram.offset`).

---

## How it works

Each mine with an AFK Block gets an **invisible copy of the mine**: same size (its current expand
level), same blocks (the mine's tier mix, or the block the owner selected). The copy sits in the
empty space below the mine's plot (`virtual-mine.gap-below-plot`) and is never shown to anyone. It
has its own WorldGuard region, `<mine-uuid>_afk`, with `upc-enchants: ALLOW` so X-Prison enchants
proc there.

The AFK Block breaks blocks from that copy, from the top layer down. Area enchants clear blocks of
the copy, so they pay out exactly as they would in a mine of that size. **The real mine, its blocks
and its reset counter are never touched.** The copy refills by itself when it runs low
(`virtual-mine.refill-at-percentage`) and is unloaded after 10 minutes without use.

The first time someone uses an AFK Block after a restart, its copy is prepared in the background:
players see **"Preparing your AFK Block..."** for a moment.

The copy is only used if the space it needs is completely empty. If there are real blocks there,
that mine's AFK Block shows **"This AFK Block is unavailable right now."** and the console logs a
warning. Raise `virtual-mine.gap-below-plot` or clear the space, then `/pmine reload`.

---

## Commands

| Command | Description | Permission |
|---|---|---|
| `/afkblock` | Opens the AFK Block menu (aliases `/afk-block`, `/afkb`) | `xprivatemines.afkblock.use` |
| `/afkblock tp` | Teleports you to your mine's AFK Block (also `teleport`, `go`) | `xprivatemines.afkblock.use` |
| `/afkblock upgrade` | Buys your next tier | `xprivatemines.afkblock.use` |
| `/afkblock settier <player> <tier>` | Sets a player's tier | `xprivatemines.afkblock.admin` |
| `/pmine setafk [clear]` | Places (or clears) your mine's AFK Block where you stand | `xprivatemines.command.setafk` |
| `/pmine forcesetafk <player> [clear]` | Places (or clears) another player's AFK Block | `xprivatemines.command.forcesetafk` |

The command name and aliases are set in `command:` in [afk-block.yml](afk-block.yml). Changing them
needs a restart.

## Permissions

| Permission | Description | Default |
|---|---|---|
| `xprivatemines.afkblock.use` | Use AFK Blocks and `/afkblock` | true |
| `xprivatemines.afkblock.admin` | `/afkblock settier` | OP |
| `xprivatemines.command.setafk` | `/pmine setafk` | true |
| `xprivatemines.command.forcesetafk` | `/pmine forcesetafk` | OP |
| `xprivatemines.afkblock.bonus.vip` | +0.5 BPS (example bonus) | false |
| `xprivatemines.afkblock.bonus.mvp` | +1.0 BPS (example bonus) | false |

`xprivatemines.admin` also allows `/afkblock settier`.

## Placeholders

| Placeholder | Returns |
|---|---|
| `%xprivatemines_afk_tier%` | The player's AFK tier |
| `%xprivatemines_afk_max_tier%` | The highest tier |
| `%xprivatemines_afk_is_max_tier%` | `true` / `false` |
| `%xprivatemines_afk_bps%` | The player's blocks per second, bonuses included (e.g. `2.5`) |
| `%xprivatemines_afk_next_bps%` | BPS after the next upgrade (empty at max tier) |
| `%xprivatemines_afk_next_cost%` | Cost of the next upgrade (empty at max tier) |
| `%xprivatemines_afk_active%` | `true` while the player is AFK-mining |
| `%xprivatemines_afk_session_blocks%` | Blocks broken since the player started at the AFK Block |

These work for players without a mine too.

---

## Messages and menu

- Messages: the `afk-block-*` keys and `titles.afk-block` in [messages.yml](messages.yml#afk-block).
- Menu: `afk-block-gui` in [guis.yml](guis.yml#afk-block-gui).
- Hologram text: `hologram.lines` in [afk-block.yml](afk-block.yml#hologram).

The messages, title and menu follow each player's language: German, Spanish, French and
Brazilian Portuguese are included (see [Languages](Setup#languages)). The hologram is shared
by everyone, so its text stays as written in `afk-block.yml`.

---

## Good to know

- **Anti-cheat and anti-abuse plugins** see each AFK break as a block break by the player, from a
  distance. If yours cancels them, the player is told after 20 cancelled breaks in a row
  (`afk-block-blocked`); exempt AFK Block players or the `<mine-uuid>_afk` regions there.
- **Block loggers** (CoreProtect and the like) log these breaks too.
- Spectator and adventure mode players do not AFK-mine.
- `performance.max-breaks-per-tick` caps the AFK breaks for the whole server per tick, so a full
  server cannot overload the main thread. Players share it fairly.
