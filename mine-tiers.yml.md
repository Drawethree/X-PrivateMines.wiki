# mine-tiers.yml

Defines the tier progression system for private mines. Located at `/plugins/XPrivateMines/mine-tiers.yml`.

Each tier sets what blocks fill the mine and how much it costs to upgrade to it. After editing, run `/pmine reload`.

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

- Players start on **Tier 1** when their mine is created.
- `/pmine upgrade` (or the Upgrade button in the GUI) moves them to the next tier if they have enough money.
- The mine automatically **resets with the new tier's block composition** after upgrading.
- Tiers are numbered starting at `1` and must be consecutive integers.
- The highest-numbered tier is the **max tier** — players cannot upgrade further.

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

## Block Percentages

Values in `blocks:` are **relative weights**, not strict percentages. The plugin normalizes them automatically.

- Any valid Bukkit material name can be used.
- Values must be positive numbers.
- The total does not need to equal 100.

---

## Tier Fields

| Field | Type | Description |
|---|---|---|
| `name` | String | Display name shown in GUIs and placeholders |
| `upgrade-cost` | Number | Cost to upgrade **to** this tier (`0` for Tier 1) |
| `blocks` | Map | Block material to weight mapping |

---

## Notes

- Tier 1's `upgrade-cost` should always be `0` — it is the starting tier and cannot be "upgraded to."
- Admins can bypass costs with `/pmine forceupgrade [player] {tier}`.
- `%xprivatemines_tier%` returns the current tier's `name` value.
- `%xprivatemines_rankup_cost%` returns the cost of the **next** tier.
