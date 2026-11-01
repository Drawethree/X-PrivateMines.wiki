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

> ⚠️ **Do NOT modify** `last-x` and `last-z` in `config.yml`. These are managed internally to track where the next mine schematic is pasted. Changing them will cause mines to overlap or appear in the wrong location.

---

## Step 4 — Configure Economy

Edit `config.yml` to select your economy provider:

```yaml
economy:
  type: Vault          # Options: Vault, X-Prison, ExcellentEconomy, PlayerPoints
  currency: tokens     # Only used for X-Prison and ExcellentEconomy
```

See [config.yml](https://github.com/Drawethree/X-PrivateMines/wiki/config.yml) for all available settings.

---

## Step 5 — Configure Schematic Settings

The `schematic-settings.yml` file maps schematic names to region offsets and settings. The default `pmine` entry is pre-configured for the included `pmine.schem` and works out of the box.

If you want to use a **custom schematic**, see the dedicated guide:

➡ **[Custom Schematic Setup](https://github.com/Drawethree/X-PrivateMines/wiki/Custom-Schematic-Setup)**

That guide covers building the mine structure, measuring the correct offset coordinates, adding the config entry, and testing.

---

## Step 6 — Set Up Mine Tiers

Edit `mine-tiers.yml` to define the block compositions for each tier. Players upgrade through tiers using `/pmine upgrade`.

See [mine-tiers.yml](https://github.com/Drawethree/X-PrivateMines/wiki/mine-tiers.yml) for full documentation and multi-tier examples.

---

## Step 7 — Assign Permissions

Give players the permission to create a mine:

```
xprivatemines.command.create
```

For a full permission list, see [Commands & Permissions](https://github.com/Drawethree/X-PrivateMines/wiki/Commands-&-Permissions).

---

## Step 8 — (Optional) Pre-Generate Mines

Pre-generating mines means players receive an already-pasted mine instantly when they run `/pmine create`:

```
/pmine pregen <schematic_name> <amount>
```

**Example:** `/pmine pregen pmine 100` generates 100 ready-to-use mines.

Stop an ongoing pregen at any time: `/pmine pregenstop`

---

## Step 9 — Reload

After editing any configuration file:

```
/pmine reload
```

---

## Languages

With **X-Prison 2026.3.15.1** or newer, every message, title, menu, the visit list, the leaderboards and the tier names follow each player's
[`/xprison language`](https://github.com/Drawethree/X-Prison/wiki/Translations) choice. German,
Spanish, French and Brazilian Portuguese are included.

- Your own edits always win - a translation only replaces a line you have not changed from the English
  default, and your files stay in English on disk.
- To change a translation, write the line in
  `plugins/X-Prison/lang/addons/X-PrivateMines/<language>/<file>.yml`, under the same keys as the plugin's own
  file. Only the lines you change are needed.
- Without X-Prison, or on an older X-Prison, everything stays exactly as written in your files.

## Migrating from v2026.2.0.x or Earlier

If upgrading from before `2026.2.1.0`, run once to migrate mine data from the old per-file format to the new `mines.yml`:

```
/pmine migrate confirm
```

> ⚠️ **Make a backup first.** After successful migration, you can safely delete the old `/plugins/XPrivateMines/mines/` folder.
