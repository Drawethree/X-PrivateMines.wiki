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

If any are missing the plugin will refuse to start and print an error in the console.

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

**Q: The plugin doesn't start and the console shows an error about a missing dependency.**

Double-check that all four required plugins are installed (Vault, FAWE, WorldGuard, helper). Make sure they are all enabled and not showing errors themselves before X-PrivateMines loads.

---

## Configuration

**Q: I changed a config file but nothing changed in-game.**

Run `/pmine reload` to apply changes without restarting. Note that `main-command` aliases in `config.yml` require a full server restart to take effect.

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

Add consecutive numbered entries in `mine-tiers.yml`. Tiers are loaded in file order — the last entry is the maximum tier. See [mine-tiers.yml](https://github.com/Drawethree/X-PrivateMines/wiki/mine-tiers.yml) for a full example.

---

**Q: Can I use different schematics for different player ranks?**

Yes. Add a separate entry in `schematic-settings.yml` for each schematic, each with its own `permission` node. Grant `xprivatemines.schematic.<name>` only to the ranks that should have access to that mine type.

---

## Schematics

**Q: How do I add a custom mine schematic?**

See the full guide: **[Custom Schematic Setup](https://github.com/Drawethree/X-PrivateMines/wiki/Custom-Schematic-Setup)**

The short version:
1. Build your mine structure in-game
2. Save with FAWE: `/schematic save myname`
3. Copy `myname.schem` to `/plugins/XPrivateMines/schematics/`
4. Add an entry in `schematic-settings.yml`
5. Run `/pmine reload`

---

**Q: What do the coordinates in schematic-settings.yml mean?**

X and Z values are **offsets** from where the schematic is pasted. Each mine is pasted at a different X/Z location in the world, and these offsets are applied to calculate the actual world coordinates.

Y values are **absolute world Y coordinates** — they do not shift. The plugin always pastes schematics at Y=100, so your mine region and spawn point should sit at the Y heights you want them at in the world.

See [schematic-settings.yml](https://github.com/Drawethree/X-PrivateMines/wiki/schematic-settings.yml) for the full coordinate explanation, or [Custom Schematic Setup](https://github.com/Drawethree/X-PrivateMines/wiki/Custom-Schematic-Setup) for a hands-on measuring guide.

---

**Q: Players get "Invalid schematic name" when creating a mine.**

The name passed to `/pmine create [name]` must exactly match a key in `schematic-settings.yml`. The default key is `pmine`. Check that:
1. Your key in `schematic-settings.yml` is spelled correctly
2. The `.schem` file is in `/plugins/XPrivateMines/schematics/`
3. You ran `/pmine reload` after adding the entry

---

**Q: What does `mine-size` do and how do I set it correctly?**

`mine-size` defines the starting width and length (NxN) of the mineable inner region in blocks. It must match the actual dimensions between `mine.pos1` and `mine.pos2`. If it doesn't match, expansion calculations will be off.

---

**Q: What does `bedrock-walls: true` do?**

It places a 1-block-thick bedrock floor and four side walls around the mine's inner region on every reset. This prevents players from digging through the mine boundaries. There is no top cover — the top stays open so players can enter. The bedrock shell is always rebuilt from scratch on each reset, so it adjusts correctly after expansions.

---

**Q: `plugins/FastAsyncWorldEdit/clipboard/` is filling up with large `.bd` files.**

Those are FAWE clipboards. Up to 2026.3.0.12 the plugin did not close the clipboard it used to paste a mine's schematic, so every mine created left one behind — one file per mine, each roughly the size of your schematic's block volume. Fixed in 2026.3.0.13: clipboards are closed and their file deleted as soon as the paste finishes.

To clear the ones already there, stop the server and delete the contents of `plugins/FastAsyncWorldEdit/clipboard/`. Nothing in X-PrivateMines reads that folder — mines are stored in `mines.yml` and your schematics live in `plugins/XPrivateMines/schematics/`.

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

When a visitor breaks a block in an open mine, a percentage of that block's economy value is collected as tax for the mine owner. The tax accumulates as "unclaimed money." The owner claims all accumulated earnings via `/pmine claim` or the Claim Tax button in the main GUI.

---

**Q: A player claims tax but receives $0. Why?**

This happened in versions before `2026.2.2.2`. It was fixed in that release. Update to `2026.2.2.2` or later and the message will correctly say "no earnings to claim" when there is nothing to collect.

---

## Mines

**Q: How does mine expansion work?**

Each expansion increases the mine's NxN dimensions by one level. The cost and maximum number of expansions are set per schematic in `schematic-settings.yml` (`expand-cost`, `max-expand`). Players expand with `/pmine expand` or the Expand button in the GUI.

---

**Q: Can mines expand and upgrade themselves?**

Yes — Auto Expand and Auto Upgrade, two per-mine toggles in the mine settings menu. A repeating task checks every mine on the `auto-progress-check-interval-seconds` interval and buys everything the owner can afford: every affordable tier first, then every affordable expand level, in one pass — a mine never widens before it has upgraded unless it is already at max tier. The owner has to be online, and the normal costs apply. Server owners can disable either one, or default them on for new mines — see [config.yml](config.yml#auto-expand--auto-upgrade).

---

**Q: Players are getting bedrock (or other schematic blocks) in their inventory / autosell. Why?**

The mining region grew over real blocks from the schematic. Most mine schematics carve the pit out of a solid block, so every expand level swallows another ring of terrain that was never meant to be mineable. On [packet mines](Packet-Mines) the ore is a client-side overlay — the real block underneath is what anything reading the world sees and pays out for.

Keep `packet-mines-settings.clear-real-interior: true` (the default), update to 2026.3.0.12 or newer, and run `/pmine fixblocks all` once to clean mines that already picked blocks up. If you want to avoid the work entirely, hollow out the mine's maximum footprint in the schematic itself.

---

**Q: A recycled mine has no bedrock walls or floor — just air where they used to be.**

The previous owner had expanded it. Expanding widens the mining cuboid, and the refill fills that wider cuboid with ore, overwriting whatever the schematic had built there — for most setups the bedrock shell around the pit. Players then mine that ore away. Before 2026.4.0.3, deleting the mine only shrank the region back and refilled it, so the ring it had grown into stayed as air, and the next player was handed the mine in that state: a deleted mine is recycled, never pasted again.

Fixed in 2026.4.0.3 — deleting a mine now re-pastes its schematic first, so a recycled mine is identical to a fresh one. Mines that are already damaged are sitting in the pool where the fixed delete cannot reach them; run `/pmine repair unowned` once after updating to restore them (or `/pmine repair all` to also revert owned mines' islands to pristine).

---

**Q: Every mine says "no mining region", resets fail with `Failed to create region`, and the console shows a WorldGuard error at startup.**

Look at the WorldGuard error under `WorldLoadEvent` in the startup log. If it reads `Global tag is not allowed: tag:yaml.org,2002:com.sk89q.worldguard.protection.flags.StateFlag$State`, WorldGuard could not read `plugins/WorldGuard/worlds/<mines-world>/regions.yml` and is keeping **no** region data for the mines world at all — every region lookup and creation in that world comes back empty, which is what every later symptom is.

The file got that way on a boot where X-Prison was not loaded: its `upc-enchants` and `mine-bombs` flags were then unknown to WorldGuard, and before 2026.4.0.3 X-PrivateMines wrote the flag values through WorldGuard's unknown-flag placeholder, which serialises them as a Java enum tag that newer servers refuse to read back.

To repair: stop the server, open that `regions.yml`, replace every `!!com.sk89q.worldguard.protection.flags.StateFlag$State 'ALLOW'` with `allow` (and `'DENY'` with `deny`), and start again. Nothing else in the file is affected. 2026.4.0.3 no longer writes through placeholder flags, and reports the missing region data once at startup, right after the mines world loads.

---

**Q: Part of my mine is pitch black.**

Carving a mine out of solid terrain turns blocks into air without moving the stored light, so the area keeps the darkness it had while it was solid — and packet ore, having no light of its own, is drawn black over it. Fixed in 2026.3.0.13: the mining area is relit after every region change. Run `/pmine fixblocks` on a mine that is already dark, and see `relight-after-region-change` in [config.yml](config.yml#mine-lighting).

---

**Q: Can I pre-generate mines so players get them instantly?**

Yes:

```
/pmine pregen <schematic_name> <amount>
```

Pre-generated mines are assigned instantly to the next player who runs `/pmine create`. Stop an active pregen with `/pmine pregenstop`. Check progress with `/pmine status`.

---

**Q: Can players change what block fills their mine?**

Yes. Players click the Change Mine Block button in the `/pmine` GUI. The available blocks are configured in `config.yml` under `gui.blocks`. You can restrict specific blocks using `xprivatemines.block.[MATERIAL]` permissions. By default, players can only change their block once per day (configurable via `player-cooldowns.block-change` in `config.yml`).

---

**Q: Can I use ItemsAdder, Nexo or Oraxen custom blocks in mines?**

Yes — all three are supported, and they can be installed side by side. Write the id like this:

| Provider | Id format | Example |
|---|---|---|
| [ItemsAdder](https://www.spigotmc.org/resources/73355/) | its own real namespace | `itemsadder:ruby_block` |
| [Nexo](https://nexomc.com) | `nexo:` + the bare Nexo id | `nexo:ruby_ore` |
| [Oraxen](https://oraxen.com) | `oraxen:` + the bare Oraxen id | `oraxen:ruby_ore` |

Nexo and Oraxen ids have no namespace of their own, which is why they need the provider prefix — it tells X-PrivateMines which plugin to ask.

You can use these ids in four places:

- **Mine tiers** — as block weights in `mine-tiers.yml`, e.g. `nexo:ruby_ore: 20`.
- **Block selection** — in the `gui.blocks` list in `config.yml` so players can pick them in the Block Change GUI.
- **GUI icons** — in the `material:` field of any menu in `guis.yml`.
- **Commands** — `/pmine forcesetblock <player> <id>`.

Only **"real" blocks** (blocks backed by an actual world block) are supported. These fill and reset at full speed (no per-block lag) and drop their configured items correctly when mined. Per-block permissions use the id with the separator replaced by a dot, e.g. `xprivatemines.block.nexo.ruby_ore`.

All three providers are optional — if one is not installed, its entries simply fall back to stone and your vanilla configuration is unaffected. Custom blocks resolve automatically once the provider finishes loading on startup, and are re-checked when it reloads (e.g. after `/iareload`).

---

**Q: I added a custom block but the mine fills with stone. Why?**

- Make sure the provider plugin (ItemsAdder / Nexo / Oraxen) is installed and finished loading (look for its startup messages), then `/pmine reload`.
- Check the prefix. Nexo and Oraxen ids **must** be written as `nexo:<id>` / `oraxen:<id>`; a bare `ruby_ore` is not recognised, and an id without a known prefix is treated as an ItemsAdder id.
- Double-check the id matches exactly what the provider reports.
- Confirm the block is a **"real" block** — entity/furniture-based custom blocks are not supported for mine fills.
- Check the console — X-PrivateMines logs a warning naming the provider for unknown ids.

---

**Q: How do I migrate from the old per-file format (before v2026.2.1.0)?**

```
/pmine migrate confirm
```

> ⚠️ **Make a backup first.** This converts old `/mines/*.yml` files into the unified `mines.yml` format. After a successful migration you can delete the old `/mines/` folder.

---

**Q: Can players reset their mine without opening a menu?**

Yes. Enable the reset hotkey in `config.yml` and players can reset by pressing **sneak + Q** (the drop key) while holding a pickaxe inside their own mine:

```yaml
mine-reset-hotkey:
  enabled: true
  require-sneak: true
```

It is off by default. Set `require-sneak: false` for plain Q, though sneak+Q is recommended — it prevents accidental resets and avoids clashing with other plugins that use the drop key. The hotkey uses the same `xprivatemines.command.reset` permission and the same `player-cooldowns.mine-reset` cooldown as the command and the menu button, so it cannot be used to reset more often than you allow. See [config.yml](config.yml#mine-reset-hotkey) for details.

---

**Q: I pressed Q on my pickaxe and nothing happened.**

The hotkey is deliberately narrow — all of these must be true:

- `mine-reset-hotkey.enabled` is `true` in `config.yml` (it is `false` by default), and you ran `/pmine reload` afterwards.
- You are **standing inside your own mine**. It does not fire in someone else's mine or outside.
- You are **holding a pickaxe** (any `*_PICKAXE` material).
- You are **sneaking**, unless `require-sneak` is `false`.
- You have the `xprivatemines.command.reset` permission.
- The mine-reset cooldown is not still running — if it is, you get the cooldown message instead.

If none of these explain it, another plugin may be cancelling the drop event before X-PrivateMines sees it.

---

## Permissions

**Q: How do I restrict which blocks players can use in their mine?**

Give `xprivatemines.block.[MATERIAL]` only to the ranks that should have access. Players without the permission see that block as **locked** in the block-change GUI. Blocks with no permission requirement are accessible to everyone.

**Example:**
- `xprivatemines.block.DIAMOND_ORE` — unlocks Diamond Ore for players with this perm
- `xprivatemines.block.NETHERITE_BLOCK` — unlocks Netherite Block

---

**Q: How do I restrict a schematic to VIP players only?**

In `schematic-settings.yml`, set a permission for that schematic:

```yaml
vip-mine:
  permission: xprivatemines.schematic.vip
  ...
```

Then grant `xprivatemines.schematic.vip` only to VIP ranks. Players without it cannot use `/pmine create vip-mine`.

---

## PlaceholderAPI

**Q: Placeholders are not working on my scoreboard.**

1. Ensure PlaceholderAPI is installed.
2. No `/papi ecloud download` is needed — X-PrivateMines registers placeholders internally.
3. Verify the exact spelling: e.g. `%xprivatemines_tier%` (note the underscores, not hyphens).
4. Make sure the player has a mine — most placeholders return an empty string for players without one.

---

**Q: How many placeholders does X-PrivateMines provide?**

Exactly **20 placeholders**. See [Placeholders](https://github.com/Drawethree/X-PrivateMines/wiki/Placeholders) for the full list.

---

## Still need help?

Join the [Discord server](https://discord.com/invite/ZeSkmEC6mG) and post with:
- Server version (Paper/Spigot + MC version)
- Plugin version (`/pmine status` shows it)
- Relevant console errors or stack traces
