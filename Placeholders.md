# PlaceholderAPI Placeholders

X-PrivateMines integrates with [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) to expose mine data for scoreboards, chat formats, holograms, and other plugins.

**Requires:** PlaceholderAPI installed on the server. No separate `/papi ecloud download` step needed — placeholders are registered internally.

---

## All Placeholders

All placeholders use the identifier `xprivatemines_`.

| Placeholder | Returns | Notes |
|---|---|---|
| `%xprivatemines_has%` | `true` / `false` | Whether the player owns a private mine |
| `%xprivatemines_owner%` | Player name | The owner's name |
| `%xprivatemines_tier%` | e.g. `Tier 1` | Current mine tier name (from `mine-tiers.yml`) |
| `%xprivatemines_is_max_tier%` | `true` / `false` | Whether the mine is at the highest tier |
| `%xprivatemines_is_max_expand%` | `true` / `false` | Whether the mine is at maximum expansion |
| `%xprivatemines_is_open%` | `true` / `false` | Whether the mine is open to the public |
| `%xprivatemines_open%` | `✔ Open` or `✖ Closed` | Human-readable status (configurable in `config.yml`) |
| `%xprivatemines_size%` | e.g. `18x18` | Current mine dimensions |
| `%xprivatemines_expand_level%` | Number | Current expansion level |
| `%xprivatemines_expand_cost%` | Formatted currency | Cost of next expansion (economy provider format) |
| `%xprivatemines_expand_cost_formatted%` | e.g. `1M`, `1.5B` | Expand cost in K/M/B/T/Q shorthand |
| `%xprivatemines_tax%` | e.g. `10.00` | Current tax percentage |
| `%xprivatemines_reset_percentage%` | e.g. `50.00%` | Auto-reset threshold |
| `%xprivatemines_rankup_cost%` | Formatted currency | Cost to upgrade to the next tier |
| `%xprivatemines_rankup_cost_formatted%` | e.g. `500K`, `2M` | Next tier cost in K/M/B/T/Q shorthand |
| `%xprivatemines_rankup_progress%` | Progress bar | Visual bar: balance vs. next tier cost |
| `%xprivatemines_rankup_progress_percentage%` | e.g. `75.42%` | Percentage of the way to next tier cost |
| `%xprivatemines_entry_fee%` | Formatted currency | Current entry fee (economy provider format) |
| `%xprivatemines_unclaimed_money%` | Formatted currency | Unclaimed tax earnings available to claim |
| `%xprivatemines_reset_progress%` | e.g. `75.00%` | Percentage of mine blocks still remaining |

---

## Notes

- Placeholders that return mine data (e.g. `%xprivatemines_tier%`) return an **empty string** if the player has no mine.
- `%xprivatemines_has%` always returns `true` or `false` and is safe to use on any player.
- Progress bar and percentage placeholders show `MAX` when the mine is already at the maximum tier.

---

## Customizing Display Strings

The display text for `%xprivatemines_open%` and `%xprivatemines_has%` can be changed in `config.yml`:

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
