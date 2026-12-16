# PlaceholderAPI Placeholders

X-PrivateMines integrates with [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) to expose mine data for scoreboards, chat formats, holograms, and other plugins.

**Requires:** PlaceholderAPI installed on the server. No separate `/papi ecloud download` step needed — placeholders are registered internally by X-PrivateMines.

---

## All Placeholders

All placeholders use the identifier `xprivatemines_`.

| Placeholder | Returns | Notes |
|---|---|---|
| `%xprivatemines_has%` | `true` / `false` | Whether the player owns a private mine. Safe to use on any player. |
| `%xprivatemines_owner%` | Player name | The mine owner's display name |
| `%xprivatemines_tier%` | e.g. `Tier 1` | Current mine tier name (from `mine-tiers.yml`) |
| `%xprivatemines_is_max_tier%` | `true` / `false` | Whether the mine is at the highest configured tier |
| `%xprivatemines_is_max_expand%` | `true` / `false` | Whether the mine is at maximum expansion |
| `%xprivatemines_is_open%` | `true` / `false` | Whether the mine is publicly accessible |
| `%xprivatemines_auto_expand%` | `true` / `false` | Whether the mine has Auto Expand switched on |
| `%xprivatemines_auto_upgrade%` | `true` / `false` | Whether the mine has Auto Upgrade switched on |
| `%xprivatemines_open%` | `✔ Open` or `✖ Closed` | Human-readable open/closed status (configurable in `config.yml`) |
| `%xprivatemines_size%` | e.g. `18x18` | Current mine dimensions (width × length) |
| `%xprivatemines_expand_level%` | Number | Current expansion level |
| `%xprivatemines_expand_cost%` | Formatted currency | Cost of next expansion (formatted by economy provider) |
| `%xprivatemines_expand_cost_formatted%` | e.g. `1M`, `1.5B` | Expand cost in K/M/B/T shorthand |
| `%xprivatemines_tax%` | e.g. `10.00` | Current tax percentage |
| `%xprivatemines_reset_percentage%` | e.g. `50.00%` | Auto-reset threshold percentage |
| `%xprivatemines_reset_progress%` | e.g. `75.00%` | Percentage of mine blocks still remaining (100% = full mine) |
| `%xprivatemines_rankup_cost%` | Formatted currency | Cost to upgrade to the next tier |
| `%xprivatemines_rankup_cost_formatted%` | e.g. `500K`, `2M` | Next tier cost in K/M/B/T shorthand |
| `%xprivatemines_rankup_progress%` | Progress bar | Visual bar showing balance vs. next tier cost |
| `%xprivatemines_rankup_progress_percentage%` | e.g. `75.42%` | Percentage of the way to next tier cost (capped at 100%) |
| `%xprivatemines_entry_fee%` | Formatted currency | Current mine entry fee (formatted by economy provider) |
| `%xprivatemines_unclaimed_money%` | Formatted currency | Unclaimed tax earnings available to claim via `/pmine claim` |
| `%xprivatemines_name%` | e.g. `Jan's Mine` | Mine display name — custom name if set, otherwise "OwnerName's Mine" |
| `%xprivatemines_motd%` | Any text | Mine MOTD (empty string if none is set) |

### AFK Block

The player's own [AFK Block](AFK-Block) progress. These work for players without a mine too.

| Placeholder | Returns | Notes |
|---|---|---|
| `%xprivatemines_afk_tier%` | Number | The player's AFK Block tier |
| `%xprivatemines_afk_max_tier%` | Number | The highest tier in `afk-block.yml` |
| `%xprivatemines_afk_is_max_tier%` | `true` / `false` | Whether the player has the highest tier |
| `%xprivatemines_afk_bps%` | e.g. `2.5` | Blocks per second, permission bonuses included |
| `%xprivatemines_afk_next_bps%` | e.g. `3.0` | Blocks per second after the next upgrade (empty at max tier) |
| `%xprivatemines_afk_next_cost%` | Formatted currency | Cost of the next upgrade (empty at max tier) |
| `%xprivatemines_afk_active%` | `true` / `false` | Whether the player is AFK-mining right now |
| `%xprivatemines_afk_session_blocks%` | Number | Blocks broken since the player started at the AFK Block (`0` when not at one) |

---

## Leaderboard Placeholders

These placeholders let you embed live leaderboard data in scoreboards, holograms, or chat formats. The cache refreshes every **30 seconds**.

Pattern: `%xprivatemines_top_<category>_<rank>_<field>%`

- **category** — one of: `tier`, `size`, `tax`, `fee`
- **rank** — position (1 = top, 2 = second, etc.)
- **field** — one of:
  - `name` — mine display name
  - `owner` — owner's player name
  - `value` — the sort-field value as a string (tier name, size, tax %, or formatted fee)

**Examples:**

| Placeholder | Returns |
|---|---|
| `%xprivatemines_top_tier_1_name%` | Display name of the mine with the highest tier |
| `%xprivatemines_top_tier_1_owner%` | Owner of the #1 tier mine |
| `%xprivatemines_top_size_3_name%` | Name of the 3rd largest mine |
| `%xprivatemines_top_fee_1_value%` | Entry fee of the mine with the highest fee |

Returns an empty string if rank is out of range or the category is unknown.

---

## Notes

- Placeholders that return mine data (e.g. `%xprivatemines_tier%`) return an **empty string** if the player has no mine. The `afk_` placeholders are the exception: they belong to the player.
- `%xprivatemines_has%` always returns `true` or `false` and is safe to use on any player regardless of whether they have a mine.
- `%xprivatemines_rankup_progress%` and `%xprivatemines_rankup_progress_percentage%` return `MAX` (styled) when the mine is already at the maximum tier.
- `%xprivatemines_expand_cost%` and `%xprivatemines_rankup_cost%` are formatted according to your active economy provider (e.g. `$1,000,000.00` for Vault).
- `%xprivatemines_expand_cost_formatted%` and `%xprivatemines_rankup_cost_formatted%` use shorthand notation (K, M, B, T) regardless of economy provider.

---

## Customizing Display Strings

The display text for `%xprivatemines_open%` and `%xprivatemines_has%` can be customized in `config.yml`:

```yaml
placeholders:
  xprivatemines_is_open:
    true: "✔ Open"
    false: "✖ Closed"
  xprivatemines_has:
    true: "true"
    false: "false"
```

MiniMessage formatting is supported in these values.
