# mine-tiers.yml

Defines the tier progression system for private mines. Located at `/plugins/XPrivateMines/mine-tiers.yml`.

Each tier sets what blocks fill the mine and how much it costs to upgrade to it. After editing, run `/pmine reload`.

Block keys may be vanilla material names or custom-block ids from [ItemsAdder](https://www.spigotmc.org/resources/73355/) (`itemsadder:ruby_block`), [Nexo](https://nexomc.com) (`nexo:ruby_ore`) or [Oraxen](https://oraxen.com) (`oraxen:ruby_ore`) — see [Custom Block Support](config.yml#custom-block-support-itemsadder--nexo--oraxen).

---

## Default File

```yaml
tiers:
  1:
    name: Tier 1
    upgrade-cost: 0
    blocks:
      STONE: 80
      COBBLESTONE: 20
```

---

## How Tiers Work

- Players start on **the first tier** when their mine is created.
- `/pmine upgrade` (or the Upgrade button in the GUI) moves the player to the next tier if they have enough money.
- The mine automatically **resets with the new tier's block composition** after upgrading.
- Tiers are loaded in the order they appear in the file. The **last tier in the file** is the maximum — players cannot upgrade further.
- Admins can skip costs with `/pmine forceupgrade [player] {tier}`.

---

## Adding More Tiers

```yaml
tiers:
  1:
    name: Tier 1
    upgrade-cost: 0
    blocks:
      STONE: 80
      COBBLESTONE: 20

  2:
    name: Tier 2
    upgrade-cost: 50000
    blocks:
      COAL_ORE: 60
      IRON_ORE: 30
      STONE: 10

  3:
    name: Tier 3
    upgrade-cost: 250000
    blocks:
      IRON_ORE: 50
      GOLD_ORE: 30
      DIAMOND_ORE: 10
      STONE: 10

  4:
    name: Tier 4
    upgrade-cost: 1000000
    blocks:
      DIAMOND_ORE: 50
      DEEPSLATE_DIAMOND_ORE: 30
      EMERALD_ORE: 15
      ANCIENT_DEBRIS: 5
```

---

## Block Weights

The values under `blocks:` are **relative weights**, not strict percentages. The plugin converts them to a random pattern automatically.

- Any valid [Bukkit Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) name can be used.
- Values must be positive integers.
- The total does not need to equal 100, but it makes the math easier to reason about.

**Example:** `STONE: 80` and `COBBLESTONE: 20` means 80% stone and 20% cobblestone.

**Example with non-100 total:** `DIAMOND_ORE: 3` and `STONE: 97` gives the same 3% / 97% result.

---

## ItemsAdder Blocks

If you have [ItemsAdder](https://www.spigotmc.org/resources/73355/) installed, you can mix custom blocks into any tier by using their namespaced id as the key:

```yaml
tiers:
  5:
    name: Tier 5
    upgrade-cost: 5000000
    blocks:
      itemsadder:ruby_block: 60
      itemsadder:sapphire_block: 30
      DIAMOND_BLOCK: 10
```

- Use the full id exactly as configured in ItemsAdder, e.g. `itemsadder:ruby_block`.
- Only ItemsAdder **"real" blocks** are supported. These fill and reset at full speed (just like vanilla blocks) and drop their configured items correctly when mined.
- ItemsAdder is optional. If it is not installed, any custom-block entries are skipped and fall back to stone — vanilla entries are unaffected.
- Custom blocks are resolved automatically once ItemsAdder has finished loading on startup, and re-checked after `/iareload`. A warning is logged for unknown ids.

---

## Tier Fields

| Field | Type | Description |
|---|---|---|
| `name` | String | Display name shown in GUIs, messages, and PAPI placeholders |
| `upgrade-cost` | Number | Cost to upgrade **to** this tier. Set to `0` for the starting tier. |
| `blocks` | Map | Block material to weight mapping |

---

## Notes

- The first tier's `upgrade-cost` should always be `0` — it is the starting tier and is never "purchased."
- Tier keys (the numbers `1`, `2`, `3`, etc.) can be any string, but using consecutive integers is the convention and makes the file easy to read. The **order in the file** determines the upgrade sequence — not the key values.
- `%xprivatemines_tier%` returns the current tier's `name` value.
- `%xprivatemines_rankup_cost%` returns the cost of the next tier.
- `%xprivatemines_is_max_tier%` returns `true` when the player is on the last tier.
