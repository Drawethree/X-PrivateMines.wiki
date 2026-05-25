# Frequently Asked Questions

Can't find your answer here? Join our [Discord](https://discord.com/invite/ZeSkmEC6mG) for support.

---

## Installation

**Q: What are the required dependencies?**

You need **all four** of these installed before X-PrivateMines will load:
- [Vault](https://www.spigotmc.org/resources/vault.34315/)
- [FastAsyncWorldEdit (FAWE)](https://www.spigotmc.org/resources/fastasyncworldedit.13932/)
- [WorldGuard](https://dev.bukkit.org/projects/worldguard)
- [helper](https://github.com/lucko/helper)

If any are missing the plugin will refuse to start.

---

**Q: The plugin loads but mines don't paste. What's wrong?**

1. Confirm `pmine.schem` is inside `/plugins/XPrivateMines/schematics/`.
2. Verify FAWE is working — test with `//wand`.
3. Check the console for error messages from X-PrivateMines on startup.
4. Enable `enable-debug: true` in `config.yml` and try creating a mine for detailed logs.

---

**Q: Do I need to create the `private_mines` world manually?**

No. The plugin creates this world automatically on first startup.

---

## Configuration

**Q: I changed config.yml but nothing changed in-game.**

Run `/pmine reload` to apply changes without restarting.

---

**Q: What are `last-x` and `last-z` in config.yml? Can I edit them?**

**No — do not edit these.** They are internal coordinates the plugin uses to determine where to paste the next mine. Modifying them causes mines to overlap or appear in wrong locations.

---

**Q: How do I change the minimum/maximum tax or entry fee?**

In `config.yml`:

```yaml
min-tax: 0.0
max-tax: 30.0
min-entry-fee: 0.0
max-entry-fee: 1000000.0
```

Then run `/pmine reload`.

---

**Q: How do I add more mine tiers?**

Add consecutive numbered entries in `mine-tiers.yml`. See [mine-tiers.yml](https://github.com/Drawethree/X-PrivateMines/wiki/mine-tiers.yml) for a full example.

---

**Q: How do I add a custom schematic?**

1. Save it: `/schematic save myname`
2. Copy to `/plugins/XPrivateMines/schematics/`
3. Add an entry in `schematic-settings.yml`
4. Run `/pmine reload`

See [schematic-settings.yml](https://github.com/Drawethree/X-PrivateMines/wiki/schematic-settings.yml) for the complete configuration guide.

---

## Economy

**Q: How do I use X-Prison tokens or CoinsEngine instead of Vault?**

In `config.yml`:

```yaml
economy:
  type: X-Prison     # or ExcellentEconomy, PlayerPoints
  currency: tokens   # used for X-Prison and ExcellentEconomy only
```

Then run `/pmine reload` or restart the server.

---

**Q: How does the tax system work?**

When a visitor breaks a block in an open mine, a percentage of that block's economy value is collected as tax for the mine owner. The owner claims the accumulated total via `/pmine claim` or the Claim Tax button in the main GUI.

---

## Mines

**Q: Players get "Invalid schematic name" when creating a mine.**

The name passed to `/pmine create [name]` must exactly match a key in `schematic-settings.yml`. The default key is `pmine`.

---

**Q: How does mine expansion work?**

Each expansion increases the mine's NxN dimensions by one level. Cost and the maximum number of expansions are set per schematic in `schematic-settings.yml` (`expand-cost`, `max-expand`).

---

**Q: Can I pre-generate mines so players get them instantly?**

Yes:

```
/pmine pregen <schematic_name> <amount>
```

Pre-generated mines are assigned instantly when a player creates one. Stop an active pregen with `/pmine pregenstop`.

---

**Q: How do I migrate from the old per-file format (before v2026.2.1.0)?**

```
/pmine migrate confirm
```

> ⚠️ **Make a backup first.** This converts old `/mines/*.yml` files into the new `mines.yml`. After successful migration you can delete the old `/mines/` folder.

---

## Permissions

**Q: How do I restrict which blocks players can use in their mine?**

Give `xprivatemines.block.[MATERIAL]` only to the ranks that should have access. Players without it see that block as **locked** in the block-change GUI.

---

**Q: How do I restrict a schematic to VIP players only?**

Give `xprivatemines.schematic.<name>` only to the target rank. Players can only run `/pmine create` with schematics they have permission for.

---

## PlaceholderAPI

**Q: Placeholders are not working on my scoreboard.**

1. Ensure PlaceholderAPI is installed.
2. No `/papi ecloud download` is needed — X-PrivateMines registers placeholders internally.
3. Verify the spelling: e.g. `%xprivatemines_tier%`.

---

## Still need help?

Join the [Discord server](https://discord.com/invite/ZeSkmEC6mG) and post with:
- Server version (Paper/Spigot + MC version)
- Plugin version
- Relevant console errors
