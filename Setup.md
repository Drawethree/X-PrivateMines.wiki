# 🛠 Setup Guide

---

## Step 1 — Install Dependencies

Make sure **all required plugins** are installed and working before adding X-PrivateMines.

| Plugin | Download | Required? |
|---|---|---|
| Vault | [SpigotMC](https://www.spigotmc.org/resources/vault.34315/) | ✅ Yes |
| FastAsyncWorldEdit (FAWE) | [SpigotMC](https://www.spigotmc.org/resources/fastasyncworldedit.13932/) | ✅ Yes |
| WorldGuard | [Bukkit](https://dev.bukkit.org/projects/worldguard) | ✅ Yes |
| helper | [GitHub](https://github.com/lucko/helper) | ✅ Yes |
| PlaceholderAPI | [SpigotMC](https://www.spigotmc.org/resources/placeholderapi.6245/) | ⚪ Optional |

> **Note:** Java 17 or higher is required on your server.

---

## Step 2 — Install the Plugin

1. Download `X-PrivateMines.jar` from SpigotMC.
2. Place the `.jar` file into your server's `/plugins/` folder.
3. Place the schematic file `pmine.schem` into `/plugins/XPrivateMines/schematics/`.
4. Start your server. The plugin will generate all configuration files automatically.

---

## Step 3 — Understand the File Structure

After the first start, you will find these files in `/plugins/XPrivateMines/`:

```
/plugins/XPrivateMines/
├── config.yml               ← Main settings
├── messages.yml             ← All player messages
├── mine-tiers.yml           ← Mine tiers and block compositions
├── schematic-settings.yml   ← Schematic templates and region offsets
├── guis.yml                 ← GUI layout and items
├── mines.yml                ← Mine data storage (do not edit manually)
└── schematics/
    └── pmine.schem          ← Default mine schematic
```

> ⚠️ **Do NOT modify** `last-x` and `last-z` in `config.yml`. These are managed internally to calculate where the next mine schematic is pasted.

---

## Step 4 — Configure Economy

Edit `config.yml` to select your economy provider:

```yaml
economy:
  type: Vault          # Options: Vault, X-Prison, ExcellentEconomy, PlayerPoints
  currency: tokens     # Only used for X-Prison and ExcellentEconomy
```

---

## Step 5 — Configure Schematic Settings

The `schematic-settings.yml` file maps schematic names to region offsets and settings. The default `pmine` entry is pre-configured for the included `pmine.schem`.

**If you want to use a custom schematic:**

1. Build your mine structure in-game and save it with FAWE: `/schematic save myschematic`
2. Copy `myschematic.schem` to `/plugins/XPrivateMines/schematics/`
3. Add an entry in `schematic-settings.yml`

> **Tip:** Keep the paste origin at `0;100;0` when measuring your offset coordinates. All `pos1`, `pos2`, `spawn`, and `reset-teleport` values are **offsets from where the schematic is pasted**, not absolute world coordinates.

See [schematic-settings.yml](https://github.com/Drawethree/X-PrivateMines/wiki/schematic-settings.yml) for full field documentation.

---

## Step 6 — Set Up Mine Tiers

Edit `mine-tiers.yml` to define the block compositions for each tier. Players upgrade through tiers using `/pmine upgrade`.

See [mine-tiers.yml](https://github.com/Drawethree/X-PrivateMines/wiki/mine-tiers.yml) for examples with 4 tiers.

---

## Step 7 — Assign Permissions

Give players the permission to create a mine:

```
xprivatemines.command.create
```

For a full permission list, see [Commands & Permissions](https://github.com/Drawethree/X-PrivateMines/wiki/Commands-&-Permissions).

---

## Step 8 — (Optional) Pre-Generate Mines

Pre-generating mines means players receive an already-pasted mine instantly:

```
/pmine pregen <schematic_name> <amount>
```

**Example:** `/pmine pregen pmine 100` generates 100 ready-to-use mines.

Stop an ongoing pregen: `/pmine pregenstop`

---

## Step 9 — Reload

After editing any configuration file:

```
/pmine reload
```

---

## Migrating from v2026.2.0.x or Earlier

If upgrading from before `2026.2.1.0`, run once to migrate mine data:

```
/pmine migrate confirm
```

> ⚠️ **Make a backup first.** After migration, you can safely delete the old `/plugins/XPrivateMines/mines/` folder.
