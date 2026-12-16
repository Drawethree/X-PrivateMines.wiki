# Changelog

All notable changes to X-PrivateMines are listed here, newest first.

---

## [2026.4.2.0] — 2026-12-16 — AFK Block ⛏

Drop-in over 2026.4.1.3. Adds `afk-block.yml`; `messages.yml` and `guis.yml` gain new entries and
are updated automatically. Needs X-Prison 2026.3.0.0 or newer for the AFK Block (2026.3.1.0+ for
Nuke and other whole-mine enchants).

### New Features

**AFK Block.** Every private mine can have an AFK Block: a spot with a hologram where players stand
with their pickaxe to keep mining while AFK. Each block is a real mining event for X-Prison, so
autosell, enchants (including Explosive, Layer and Nuke), pickaxe exp, quests and the owner's tax
all work like mining by hand. The blocks come from an invisible copy of the mine (same size, same
blocks) below the plot, so the real mine and its resets are never touched. A title shows the speed
and blocks broken.

- **`/afkblock`** opens a menu to teleport to your AFK Block and buy faster tiers (blocks per
  second). Tiers belong to the player; six are included, from 1.0 to 4.0 BPS.
- **Permission bonuses** add extra speed for ranks (`xprivatemines.afkblock.bonus.vip` /
  `.mvp` by default).
- **Visitors** can use the AFK Block of an open mine; the owner's tax applies.
- **Placing it:** `afk-block: x;y;z` on a schematic covers all its mines, old and new.
  `/pmine setafk` lets owners move theirs, `/pmine forcesetafk <player>` does it for admins, and the
  in-game schematic creator has a new optional **AFK Block** step (`/pmine schematic afk`).
- **Placeholders:** `%xprivatemines_afk_tier%`, `_max_tier`, `_is_max_tier`, `_bps`, `_next_bps`,
  `_next_cost`, `_active` and `_session_blocks`.
- `/afkblock settier <player> <tier>` for admins.
- AFK Block messages, title and menu come translated into German, Spanish, French and Brazilian
  Portuguese and follow each player's X-Prison language (X-Prison 2026.3.15.1+).

See the [AFK Block](AFK-Block) wiki page.

### Configuration Changes

- New **`afk-block.yml`**: activation radius, speed limits, tiers and their costs (each tier can use
  its own currency), permission bonuses, hologram text and the title / action bar.
- `schematic-settings.yml`: optional `afk-block: x;y;z` per schematic.
- `messages.yml`: new `afk-block-*` messages and the `titles.afk-block` title.
- `guis.yml`: new `afk-block-gui` menu.
- New permissions: `xprivatemines.afkblock.use` (default true), `xprivatemines.afkblock.admin` (OP),
  `xprivatemines.command.setafk` (true), `xprivatemines.command.forcesetafk` (OP).

---

## [2026.4.1.3] — 2026-11-23 — Legacy colours in menus 🎨

Drop-in over 2026.4.1.2. No config changes.

### Bug Fixes

**`&` colour codes now work in menus with `use-minimessage: false`.** Chat and titles already
showed them, but menu item names and lore printed the codes as plain text (`&aClaim`). Menus now
colour text exactly like chat does in that mode, hex colours included.

---

## [2026.4.1.2] — 2026-11-23 — Chat messages on 26.x 💬

Drop-in over 2026.4.1.1. No config changes.

### Bug Fixes

**Chat messages show again with `use-minimessage: true` on Minecraft 26.x.** Menus were fixed in
2026.4.1.1, but every chat message (`/pmine help`, `tax`, `claim`, …), title and console output
from Private Mines was still silently dropped - the actions themselves worked. Messages now go
through Paper's built-in text support, the same path the menus already used.

**`/pmine help` no longer lists commands twice or three times.** Commands with aliases (`create` /
`new`, `tp` / `teleport` / `go`) were listed once per alias. Tab completion had the same duplicates.

## [2026.4.1.1] — 2026-11-17 — Colours on 26.x 🎨

Drop-in over 2026.4.1.0. No config changes.

### Bug Fixes

**Colours work again on Minecraft 26.x.** Private Mines misread calendar versions such as `26.2` as
an ancient 1.x release. Because of that, `&` colour codes and `#rrggbb` hex colours were never
translated (menu item names showed raw codes like `&c&l`), and with `use-minimessage: true`
messages sent to players did not show at all. Version detection now understands both the classic
`1.x` scheme and the newer `26.x` versions.

## [2026.4.1.0] — 2026-11-01 — Every player's language 🌍

Drop-in over 2026.4.0.5. `guis.yml` gains two sections; your existing file is updated automatically.

- **Private Mines speaks each player's own X-Prison language** (needs X-Prison 2026.3.15.1). Every
  message, title, menu, the visit list, the leaderboards and the tier names follow the language the
  player picked with `/xprison language`. German, Spanish, French and Brazilian Portuguese are
  included. See [Setup](Setup#languages).
- Your own edits always win. Override any line in
  `plugins/X-Prison/lang/addons/X-PrivateMines/<language>/<file>.yml`.
- **New in `guis.yml`:** `labels:` (OPEN / CLOSED / MAX / ENABLED / DISABLED, page buttons, Unknown,
  N/A) and `visit-gui:` for the `/pmine visit` list - both were hard-coded before. See
  [guis.yml](guis.yml#labels-and-the-visit-list).
- Admin tools (admin panel, delete confirmation, admin command usage) stay in English.

## [2026.4.0.5] — 2026-10-21 — Per-pickaxe mine-reset hotkey 🎯

Drop-in over 2026.4.0.4. No config changes are required.

### New

- **Players can turn the drop-key mine reset off for their pickaxe.** X-Prison 2026.3.11.1 adds a **Reset Mine on Pickaxe Drop** toggle to its Pickaxe Settings menu. With it off, pressing Q with that pickaxe inside the player's mine drops it normally instead of resetting the mine. `mine-reset-hotkey.enabled`, the sneak requirement, the `xprivatemines.command.reset` permission and the cooldown all work as before. With an older X-Prison, or without X-Prison, the hotkey behaves exactly as in 2026.4.0.4. See [config.yml](config.yml#mine-reset-hotkey).

### Updated

- Built against X-PrisonAPI 1.10.

---

## [2026.4.0.4] — 2026-10-03 — Minecraft 26.3 support 🆕

Compatibility release for Paper 26.3. No config changes. Drop-in over 2026.4.0.3.

### Bug Fixes

**X-PrivateMines starts on Minecraft 26.3.** On a 26.3 server the plugin failed to load at all
(`NMS_ITEM_STACK_CLASS is null`): Paper 26.3 removed the internal item-copy method that the
bundled packet library looked up. The bundled packetevents is updated to 2.14.0, which supports
26.3. Packet mines, the X-Prison virtual-blocks bridge and every mine tier load as before.

**Custom heads work on Minecraft 26.3.** Mojang renamed parts of its login library in 26.3, and the
bundled head library still asked for the old names, so any menu item with a custom head texture
(such as the "Need more help?" head in the addon manager) failed to build. Heads now work on 26.3
and on every older version.

### Updated

- Bundled packetevents 2.13.0 → 2.14.0.
- Bundled XSeries updated for Minecraft 26.3.

---

## [2026.4.0.3] — 2026-09-19 — Deleted mines come back whole 🧱

Delete/recycle fixes, a WorldGuard data-safety fix, one new admin command and a tidier startup
banner. No config changes. Drop-in over 2026.4.0.2.

### Bug Fixes

**Deleting an expanded mine now restores it from its schematic.** A deleted mine is not pasted
again - it goes back into the pool and the next player is handed the one that is already standing
there. Delete only shrank the mining region back to size and refilled it, and a refill fills the
mining cuboid and nothing else. So every block the schematic itself supplied that an expanded mine
had grown over - the bedrock walls and floor built into the `.schem`, decoration, anything on the
island - was gone for good, and the next owner got a mine with air where its walls used to be.

Delete now clears the mine at its current, expanded size and re-pastes the schematic over it before
refilling, so a recycled mine is identical to a freshly generated one. Anything the previous owner
built on the island is reverted with it.

**Delete no longer races itself into an empty mine.** The clear that delete ran was asynchronous and
nothing waited for it. The refill started at the same moment, on a second thread, and because the
clear covered the larger (expanded) volume it usually finished last - wiping the ore and the bedrock
walls the refill had just placed, and leaving a mine that was entirely air until someone reset it by
hand. Every step of a delete is sequenced now: evacuate, clear, paste, rebuild the region, refill.

**Bedrock walls are cleared correctly on schematics with a wall gap.** With `wall-gap` above 0 the
shell sits `wall-gap + 1` blocks outside the mining area, but the clear only ever reached 1 block
out, so expanding or deleting such a mine left the old walls standing inside the new one. The clear
now reaches exactly as far as the walls are placed.

**A boot without X-Prison no longer corrupts the mines world's WorldGuard regions.** The
`upc-enchants` and `mine-bombs` flags belong to X-Prison. When X-Prison is missing at startup,
WorldGuard still loads them from `regions.yml`, as nameless placeholders, and the wrapper library
hands those placeholders back as if they were real state flags. Applying the schematic's flags
then wrote a raw Java enum through the placeholder, WorldGuard saved it as a YAML tag
(`!!com.sk89q...StateFlag$State 'ALLOW'`), and SnakeYAML 2 refuses to read that tag back: from
the next boot on, WorldGuard silently kept **no** region data for the mines world. Every mine then
loaded with "no mining region", flags NPE'd at startup, and every reset, expand or delete failed
with `Failed to create region`.

The plugin now only writes a state flag when WorldGuard knows it as a real state flag, and reports
a placeholder once (`Skipping region flag 'mine-bombs': ... X-Prison is probably not loaded`).

If you already hit this, open `plugins/WorldGuard/worlds/<mines-world>/regions.yml` with the
server stopped and replace every `!!com.sk89q.worldguard.protection.flags.StateFlag$State
'ALLOW'` with `allow` (and `'DENY'` with `deny`). Nothing else in the file is affected.

**Mine-region flags were re-applied to the wrong region.** Re-creating an inner region that
already existed applied the *mine* flags to the *outer* island region.

### New Command

**`/pmine repair [player|unowned|all]`** re-pastes mines from their schematic and refills them -
the recovery path for mines already damaged by the delete bug above, which are sitting in the pool
where the fixed delete cannot reach them. Run `/pmine repair unowned` once after updating to clean
the pool, or `/pmine repair all` to also reset owned mines' islands to pristine. Mines are repaired
one at a time; players inside are sent to spawn first. Permission: `xprivatemines.command.repair`.

Not the same as `/pmine fixblocks`, which only clears real blocks left inside the mining area -
it cannot restore anything the schematic supplied.

### Diagnostics

**WorldGuard region loss is reported once, at startup.** When WorldGuard has no region data for
the mines world the plugin now logs one error right after the world loads, naming the file to
look at, instead of a warning per mine plus a stack trace per reset. `Failed to create region`
and the per-mine "no region" warning also say so when that is the cause, and a mine whose regions
could not be found no longer NPEs while its flags are applied.

**Startup banner.** The console banner is drawn in the same block font and style as X-Prison's,
with the version, author, website and Discord on their own lines - and without the raw
`<white>`/`<yellow>` tags the old one printed on Paper.

---

## [2026.4.0.2] — 2026-09-17 — One click, one mine 🔒

One fix, no config changes. Drop-in over 2026.4.0.1.

- **Spamming create no longer produces several mines.** When no pre-generated mine was waiting, a
  new mine only became the player's once its schematic finished pasting. Until then the plugin still
  thought they had no mine, so re-running `/pmine create` (or clicking a menu button) in that window
  started one more paste per click and left the player owning a row of mines, only the last one
  reachable. The plugin now claims the player the moment the first paste starts; repeated
  `/pmine create` and `/pmine forcecreate` get a "still being generated, please wait" reply, and the
  same guard sits behind the API so addon menus are covered. The claim is released when the paste
  finishes *or fails*, so a broken paste never blocks a retry. Pre-generated mines are unaffected.
- New message key `mine-generation-in-progress` (added automatically on first start).

---

## [2026.4.0.1] — 2026-09-14 — Auto-progress buys the tier first 🔧

Two fixes, **no config changes**. Drop-in over 2026.4.0.0.

### Auto Upgrade before Auto Expand

Auto-progress charged the expand first and priced the upgrade against what was left, so an owner who could afford only one of the two always got the expand. On a long tier ladder that is the wrong way round: the mine grows into a large cuboid of the cheapest block and the owner's income never moves.

The tier upgrade is charged first now. The mine only widens on a pass that actually gained a tier, or once it is already at max tier so it can still finish expanding. With Auto Upgrade off, Auto Expand behaves exactly as before. See [config.yml](config.yml#auto-expand--auto-upgrade).

### Menu clicks no longer trip X-Prison addons

X-PrivateMines and X-Prison both tracked "which menu is open" under the same key on the player, so with X-Prison's Crystals or Attachments installed every click inside a `/pmine` menu printed a `ClassCastException` to the console. The keys are namespaced now. The fix is on both sides — pair this with **X-Prison 2026.3.9.1** or newer.

---

## [Dashboard 1.2.0] — 2026-09-03 — One Product, Two Panels 🎨

Requires **X-PrivateMines 2026.4.0.0**. See [Dashboard](Dashboard) for the full page reference.

- **Every dialog is a real dialog now.** All eleven were floating panels — focus walked out of them
  into the page behind, Escape did nothing, the page underneath still scrolled, and a screen reader
  was never told one had opened.
- **Number settings were being sent as text**, in every field that takes one.
- **An expired session left your username, role and permissions in the browser** after clearing the
  token. The session is dropped whole now, and the login page explains why you are back there.
- **The panel says which version it is**, next to the plugin's, in the sidebar.
- **Demo mode fills in both credentials** on the login page, not just the username.
- The interface is drawn with the same components as the X-Prison dashboard, so the two read as one
  product — same spacing, same dialogs, same behaviour. Green is still green.
- Light mode was fixed where status colours had been dark-mode shades; empty lists say so; block and
  flag pickers are searchable; the panel honours "reduce motion".
- Pages name themselves in the tab, a mistyped address gets a real not-found page, and a page that
  fails to load offers a retry rather than a placeholder that never resolves.

---

## [Dashboard 1.1.0] — 2026-09-03 — Core Parity & MiniMessage 🖥️

Requires **X-PrivateMines 2026.4.0.0**. See [Dashboard](Dashboard) for the full page reference.

- **The panel caught up with the plugin.** Everything added across 2026.3.x lived on internal classes
  an addon could not legally reach, which is how the dashboard fell two months behind. With the
  API 1.4 surface in 2026.4.0.0 it can finally see custom blocks, packet mines, auto expand/upgrade
  and exact currency.
- **Colours render instead of printing their tags.** Mine display names and tier names are shown the
  way the server renders them in-game rather than as raw `<gradient:…>` text. Fields you can *edit*
  still show the raw tags, now with a live preview beside them — a config editor has to let you
  change the tags. The broadcast box in Danger Zone previews real MiniMessage too.
- **The mines list is paged, and searched on the server.** The panel used to serialise every mine on
  the server into one response, which is the heaviest thing it did. It now pages 25 at a time, and
  the search box, the open/closed filter and the sort all run server-side — paging a list the browser
  then filtered would only ever have filtered the page you were looking at. The count in the header
  is the whole result set. Schematics are paged too.
- **Fixed: the settings toggles were drawn wrong.** The knob had no horizontal anchor, so it fell
  back to its static position at the right of the track: an *off* toggle looked on, and an *on*
  toggle pushed its knob outside the track entirely.
- A **Discord link** in the sidebar footer.

---

## [2026.4.0.0] — 2026-09-02 — API 1.4 for Addons 🔌

An addon-facing release. **Nothing changes for players, and no config key changes** — this opens up parts of the plugin that addons previously could not reach, so companion tools such as the web dashboard can see the features added across 2026.3.x.

Addons built against API 1.3 keep working. Nothing was removed and no signature changed.

### What addons can now do

- **Read and set custom blocks.** A new `MineBlockRef` describes any mine block — vanilla, ItemsAdder, Nexo or Oraxen — with its id, display name, provider, icon and underlying material. `MineBlockCatalogue` lists the selectable [gui.blocks](config.yml) list, all vanilla blocks and everything a loaded provider registers, and validates an id before it is used.
- **Read and toggle Auto Expand and Auto Upgrade** on a mine.
- **Inspect packet mines** — whether the engine is running, how many mines it tracks, whether the X-Prison bridge is connected, and per mine the exact remaining block count and whether it has finished preparing. See [Packet Mines](Packet-Mines).
- **Handle large balances exactly.** Every economy operation gained a `BigDecimal` form. Prison balances exceed what a `double` can hold, and the old accessors silently rounded them.
- **Run `/pmine fixblocks`**, clear a mine's block override, reload schematics, and look one up by name.
- **Detect what they are running against.** `getApiRevision()` returns `14` on this build, so an addon on an older server can disable itself with a clear message instead of failing part-way through an operation.

### Deprecated — these never worked from an addon

The plugin bundles the API and relocates two libraries inside it, so a handful of methods resolve to different types at runtime than an addon compiles against. Calling them from a jar in the `addons/` folder has always failed. They still work inside the plugin, and each now names its replacement: `Mine#getRegion()`, `SchematicSettings#getRegionFlags()`, `MineTier#getBlockWeights()` and `PrivateMinesManager#setBlock(mine, XMaterial)`.

`Mine#getSelectedMaterial()` is deprecated too: it returns nothing for a custom-block mine, which cannot be told apart from a mine using its tier's composition. Use `getSelectedBlock()` instead.

### Note for tier configs

`MineTier#getBlockComposition()` reports the **complete** composition. The older `getBlockWeights()` omits custom blocks, so a tier that is half `nexo:ruby_ore` reported weights accounting for only half the mine. Tier files themselves are unchanged — see [mine-tiers.yml](mine-tiers.yml).

---

## [2026.3.0.13] — 2026-09-01 — Mine Lighting & Clipboard Fixes 💡

- **Pasted schematics are released again — no more clipboard files piling up.** Creating a mine reads its schematic into a FastAsyncWorldEdit clipboard, and that clipboard was never closed. With FAWE's default `clipboard-on-disk` every one of them owns a memory-mapped file in `plugins/FastAsyncWorldEdit/clipboard/`, so each new mine left an open file handle behind and an orphaned `<uuid>.bd` file on disk — for a large schematic that is tens of megabytes per mine, and FAWE only clears them at startup once `clipboard.delete-after-days` has passed. Clipboards are now closed and their backing file removed as soon as the paste finishes, including when it fails. The in-game schematic creator (`/pmine schematic`, see [Custom Schematic Setup](Custom-Schematic-Setup)) did the same thing when saving and is fixed too. Files left behind by earlier versions are safe to delete from `plugins/FastAsyncWorldEdit/clipboard/` while the server is stopped.
- **`/pmine pregen` reads the schematic once per run instead of once per mine.** Pre-generating 500 mines decoded the same schematic file 500 times and built a fresh clipboard each round. The schematic is now loaded once when the run starts, reused for every mine in it, and released when the run ends or is stopped. The pacing between mines and between batches is unchanged, so a large pregen still takes its time — this removes the repeated file work, not the deliberate throttling. See [Commands & Permissions](Commands-&-Permissions).
- **Pre-generation no longer stalls silently when a mine fails.** If any mine in a `/pmine pregen` run failed, the run stopped scheduling work but stayed marked as running, so `/pmine pregen` refused to start again and the only way out was `/pmine pregenstop`. The failure is now reported and the run ends cleanly.
- **Packet mines: no more pitch-black patches after a mine grows.** Carving a mine out of solid schematic terrain turns those blocks into air, but nothing recomputed the light for them — FAWE does not relight unless it is asked to — so the section kept the zero skylight it had while it was solid. Packet ore is a client-side overlay with no light of its own, so it was drawn black over that stale darkness; reloading the chunk fixed it by accident, which is why it came and went. The mining cuboid (plus its wall gap) is now relit right after the real-block clear, and after any expand/shrink clear in real-block mode too. `/pmine fixblocks` relights as well, so it repairs mines that are already dark. The relight runs once per region change (never per reset), off the main thread, over the mining area only, in FAWE's `OPTIMAL` mode, and can be turned off with the new `relight-after-region-change` option in [config.yml](config.yml).

---

## [2026.3.0.12] — 2026-08-31 — Packet Mine Block Fixes 🧱

- **Packet mines: no more real blocks under the ore overlay after an expand.** A schematic whose plot floor is real bedrock — or that carves its mining pit out of a solid block, which is the usual way to build one — left those blocks in place when the mining region grew over them. The client was shown the tier's ore, but server-side the block was still bedrock, so anything resolving blocks from the world (X-Prison's area enchants and autosell among them) treated it as a real bedrock break and paid out for it — which is how bedrock ends up in a player's inventory. The interior air-clear that removes those blocks already ran on every region change, but it is FAWE volume work on a throttled queue while the packet repaint was instant, so for the moments in between the mine was live over blocks that were still really there. A mine's virtual store now stays hidden until its real-world prep has actually finished: the region is not repainted, digs are not accepted, and other plugins asking whether a position is virtual are told no. Non-packet mines were never affected — their refill pastes the tier over the whole region. See [Packet Mines](Packet-Mines).
- **Packet mines: the mine no longer blinks out until the next reset after an expand or upgrade.** Same cause, other symptom: the region was repainted around a store whose world had not been prepared yet, so the ore could vanish and only come back on the following refill. A tier upgrade also no longer rebuilds the mining region at all — a tier change does not move a single boundary, only the block composition — so upgrading is now a repaint and nothing else.
- **New command: `/pmine fixblocks [player|all]`** (permission `xprivatemines.command.fixblocks`, OP by default) — removes real blocks left inside a mine's mining area and refills it. The interior clear normally runs once per region change and never again, so a mine that kept real blocks from an earlier build had no way back short of recreating it. Run it once after updating if players have been getting the schematic's blocks out of their mines. See [Commands & Permissions](Commands-&-Permissions).
- **New: bedrock walls can leave a walkable gap.** `wall-gap` in [schematic-settings.yml](schematic-settings.yml) leaves N air blocks between the ore and the bedrock wall — `1` gives a one-block shaft down every side, so players drop to the bottom and mine upward instead of tunnelling down through the ore. `0` (default) keeps flush walls. Works the same on real-block and packet mines.

---

## [2026.3.0.11] — 2026-08-31 — Auto Expand & Auto Upgrade Fixes 🔧

- **Tier upgrades are saved again.** Upgrading a mine — through Auto Upgrade, the upgrade button, `/pmine upgrade` or `/pmine forceupgrade` — changed the tier in memory but never marked the mine as modified, so the auto-save task skipped it and `mines.yml` kept the old tier. The mine dropped back to its previous tier on the next restart or reload. Expand levels were always saved, which is why expanding looked like it worked and upgrading did not.
- **Auto Expand / Auto Upgrade now run on their own repeating task** instead of on mine reset. An owner who has the currency gets the next expand level / tier on the next check, rather than waiting for their mine to hit the reset threshold. The interval is the new `auto-progress-check-interval-seconds` in [config.yml](config.yml#auto-expand--auto-upgrade) (default `10`).
- **Each check now buys everything the owner can afford at once** — every affordable expand level and every affordable tier, instead of a single step per check. Expand is charged first and the upgrade is then priced against the remaining balance, so an owner who can only pay for the expand still gets it.
- **Fixed the TPS drop caused by Auto Expand / Auto Upgrade.** Each individual step used to rebuild the mine's WorldGuard region and repaint the whole mine, so a rich owner triggered a full region rebuild plus a full refill over and over — with packet mines that also meant tearing down the virtual store, clearing the old footprint on the client and resending the entire region every time. The whole jump is now applied as one region rebuild and one refill; a tier upgrade recreates nothing at all; and mines already at max expand and max tier are skipped before any economy or scheduler work happens.
- Debug logging (`enable-debug: true`) now reports what each check bought, or why it bought nothing — max expand level, max tier, or not enough currency including the cost that was missed.

---

## [2026.3.0.10] — 2026-08-31 — Auto Expand & Auto Upgrade ⚙️

- **Auto Expand.** A new per-mine setting in the mine settings menu. When it is on, the mine buys its next expand level automatically every time it resets — as soon as the owner can afford it, at the normal expand cost, exactly as if they had clicked the Expand button. No more sitting in the menu clicking expand between resets.
- **Auto Upgrade.** The same thing for tiers: the mine moves itself to the next tier on reset the moment the owner can pay the upgrade cost.
- Both are saved per mine in `mines.yml` and survive restarts. **At most one step is bought per reset** — one expand level *or* one tier, expand first — so a wealthy player levels up gradually across resets rather than jumping straight to max in one tick. The owner has to be online for either to fire, and they get the usual expand/upgrade title, sound and message when it does. When they cannot afford the next step, nothing happens — no error, no spam.
- Server owners control both from [config.yml](config.yml): `auto-expand.enabled` / `auto-upgrade.enabled` turn the feature on server-wide (`false` hides the menu button and leaves already-saved mines dormant), and `default-for-new-mines` decides whether freshly created mines start with it on. Full reference on the **[config.yml](config.yml#auto-expand--auto-upgrade)** page.
- The two menu buttons live in [guis.yml](guis.yml) as `private-mine-settings-gui.items.toggle-auto-expand` and `toggle-auto-upgrade` (slots 12 and 14) and can be restyled or disabled like any other menu item. Four new messages were added to [messages.yml](messages.yml), plus two new placeholders — `%xprivatemines_auto_expand%` and `%xprivatemines_auto_upgrade%` (see [Placeholders](Placeholders)).

---

## [2026.3.0.9] — 2026-08-07 — Menu & Reset Hotkey Fixes 🧰

- **Menu names and lore are no longer italic.** On servers with `use-minimessage: true` every item in every menu rendered in italics. Minecraft italicises item text unless explicitly told not to, and unlike the older `&`-code format, MiniMessage text does not imply it. Text in [guis.yml](guis.yml) now renders upright — write `<i>` (or `<italic>`) around anything you *do* want italic.
- **No more blank menu after teleporting.** Using the teleport button in `/pmine` while already in the mines world left an empty menu open on screen. Menus are emptied when their player is teleported, but only a teleport that *crosses worlds* closed the window as well — which is why it looked fine from any other world. Any menu open when its player is teleported now closes properly.
- **The Q reset hotkey now works from anywhere in your mine.** It only counted the mining area itself, so pressing Q while standing on top of the ore — where players mine down from — did nothing.
- **The Q reset hotkey now works for players who cannot drop their pickaxe.** X-Prison's "you can't drop your pickaxe" protection (and any other plugin that blocks pickaxe drops) swallowed the keypress before this plugin saw it, so the hotkey appeared to work only for staff, who bypass that protection. The keypress is now read before any such protection runs. Clearing the leftover message on a successful reset also needs X-Prison 2026.3.2.x or newer.
- **A missing permission is no longer silent.** Pressing Q in your own mine with a pickaxe while lacking `xprivatemines.command.reset` now sends the usual no-permission message instead of looking like a broken feature.
- **New `%currency%` placeholder for messages.** Works in every message in [messages.yml](messages.yml) and is replaced with the display name of whichever currency the plugin charges in — X-Prison tokens or gems, an ExcellentEconomy currency, PlayerPoints, or Vault's currency name. The shipped `no-money` message now uses it, so a server charging in tokens no longer tells players they are short on "money". **Existing installs keep their current wording** — edit `messages.yml` and swap "money" for `%currency%` where you want it.

---

## [2026.3.0.8] — 2026-08-04 — X-Prison Compatibility Pass 🔗

Brings the plugin fully in line with the current X-Prison Core (2026.3.2.x / API 1.9). Mines that use X-Prison's area enchants, bombs or custom blocks reset at exactly the right time again.

- **Mines with area enchants (Explosive, Nuke, Layer, Laser Beam) reset on time again.** X-Prison's rewritten area-break pipeline no longer includes the block the player actually mined in the list it reports, so this plugin was one block short on every proc. Over thousands of procs a mine's remaining-block count drifted far enough that automatic resets happened late — or, on busy mines, effectively stopped. Breaks are now tracked per block position instead of by arithmetic, which is exact no matter which blocks X-Prison reports.
- **Bombs no longer count twice.** X-Prison announces a bomb's blocks a second time after this plugin has already accounted for them, which made a bombed mine look far emptier than it was and triggered early resets. The second announcement is now recognised and ignored.
- **Custom blocks (ItemsAdder, Nexo, Oraxen) broken in a mine now count toward its reset.** Those break through their own plugin's event rather than a normal block-break event, and were previously invisible to the mine's counter.
- **Mine tax keeps full precision.** The owner's cut of a visitor's mining income is taken using X-Prison's exact (arbitrary-precision) payout amount instead of rounding the visitor's entire payout to a double first — noticeable where mining income runs into very large numbers.
- **Whole-mine enchants can no longer miss a packet mine.** Enchants that clear an entire region (Nuke) resolved the mine from a single point in the middle of the WorldGuard region carrying X-Prison's enchants flag. If that flag sat on a region that does not line up with the mining area, the enchant silently did nothing; the mine is now matched by overlap.
- **X-Prison running without its Blocks or Currency module no longer breaks the hook.** Both are now treated as optional, exactly as X-Prison's own code does.

**Startup check:** X-Prison only announces an area enchant's break when the enchant has `"countBlocksBroken": true` (or uses per-block events), and its shipped `explosive.json`, `nuke.json`, `layer.json` and `laserbeam.json` all default to `false`. With that default nothing — this plugin included — can see those blocks disappear, so mines never reset from area mining. Affected enchants are now listed in the console on startup together with the fix: set `"countBlocksBroken": true` in `plugins/X-Prison/enchants/*.json`. Packet mines count blocks themselves and are unaffected.

---

## [2026.3.0.7] — 2026-07-24 — Teleport to Existing Mine on Create 🚀

- **Running `/pmine create` when you already own a mine now teleports you to it.** Previously the command just told you "You already have a private mine!" and left you standing where you were. Now the same message shows and you are taken straight to your mine, so `/pmine create` doubles as a quick way back. Controlled by the new `teleport-existing-on-create` option in [config.yml](config.yml) (default `true`) — set it to `false` to keep the message-only behavior.

---

## [2026.3.0.6] — 2026-07-21 — Teleport on Mine Creation 🚀

- **Players are now teleported into their mine the moment it is created.** Previously this only happened when a player was assigned a recycled mine; a brand-new mine left the player standing wherever they were. Both paths now behave the same. Controlled by the new `teleport-on-create` option in [config.yml](config.yml) (default `true`) — set it to `false` to keep the old "stay put" behavior.

---

## [2026.3.0.5] — 2026-07-21 — Packet-Mine Custom Schematic Fix 🧱

- **Fixed: custom schematics with solid mining areas now work in packet mode.** If a custom schematic had real blocks inside its mining area (for example a mine carved out of bedrock, or filled with a placeholder block), players in a packet mine could see the correct ore overlay but were unable to actually mine — the real block underneath showed through and the area behaved as if it were still solid. This was especially noticeable after expanding or upgrading such a mine.

  Packet mines render their ore as a client-side overlay on top of empty (air) space, so any real block left in the mining area breaks that illusion. The mine's real interior is now automatically cleared to air whenever the mine is created, expanded, or upgraded, so the overlay and mining always line up. Bedrock walls (when enabled) are unaffected.

  Already-affected mines heal the next time they change size or tier — run `/pmine forceexpand` or `/pmine forceupgrade` once on an affected mine to fix it immediately.

- **New `packet-mines-settings.clear-real-interior`** in [config.yml](config.yml) (default `true`): controls the interior clearing above. Leave it on unless every one of your packet-mine schematics is guaranteed to have an empty (air) mining area, in which case you can set it to `false` to skip the clear. Only affects packet (virtual) mines.

---

## [2026.3.0.4] — 2026-07-21 — Packet-Mine Flood Protection 🛡️

Two safety nets for packet-based mines so a modified client cannot spike tick time or memory by flooding dig packets. Both are sized far above any legitimate mining rate and are pure protection — they never reject or punish a real dig, and normal play never touches them. Configured under `packet-mines-settings` in [config.yml](config.yml).

- **`max-digs-per-tick`** now defaults to `2000` (was unlimited). This only *spreads* an extreme burst across ticks; any excess rolls to the next tick, so nothing is lost. Only one dig is queued per block a player actually clicks — an area enchant that clears thousands of blocks is still a single dig here — so at ~20 blocks/sec per miner this comfortably covers well over a thousand players mining at once. Raise it for very large servers, or set `0` for unlimited.
- **New `max-queued-digs`** (default `20000`): a hard cap on pending dig packets. Only reachable under a genuine packet flood, at which point the oldest pending digs are dropped so memory stays bounded — the affected client simply re-syncs. Set `0` for unbounded.

See the **[Packet Mines](Packet-Mines)** page for the full setting reference.

---

## [2026.3.0.3] — 2026-07-20 — Mine Reset Hotkey ⛏️

- **Reset your mine with the drop key.** Press **Q** while holding a pickaxe to reset your mine without opening a menu — a user suggestion. Disabled by default; enable it under the new `mine-reset-hotkey` block in [config.yml](config.yml).

  It is deliberately narrow so it cannot get in anyone's way:
  - Only fires **inside your own mine** — dropping a pickaxe anywhere else behaves exactly as before.
  - Defaults to **sneak + Q** (`require-sneak: true`), which avoids accidental resets and clashes with other plugins that use the drop key. Set it to `false` for plain Q.
  - Uses the existing `xprivatemines.command.reset` permission — nothing new to set up.
  - Shares the `player-cooldowns.mine-reset` cooldown with `/pmine reset` and the menu button, so the three triggers cannot be alternated to reset faster than the cooldown allows.

  With `packet-mines` disabled every reset is a FastAsyncWorldEdit paste, so keep a sensible cooldown if you enable this on a busy server.

- **Fixed: cooldown changes now apply on `/pmine reload`.** `player-cooldowns.mine-reset` and `player-cooldowns.block-change` were read only once at startup, so edited values silently kept their old timings until the server was restarted. Any cooldown already running is cleared on reload, since the duration it started with no longer applies.

---

## [2026.3.0.2] — 2026-07-19 — Nexo & Oraxen Support 🧱

- **Nexo and Oraxen custom blocks.** Custom blocks from [Nexo](https://nexomc.com) and [Oraxen](https://oraxen.com) can now be used everywhere vanilla blocks are accepted — tier compositions in [mine-tiers.yml](mine-tiers.yml), the selectable block list in [config.yml](config.yml), GUI icons in [guis.yml](guis.yml), and `/pmine forcesetblock`. This joins the existing ItemsAdder integration; all three can run side by side.

  Nexo and Oraxen ids carry no namespace of their own, so write them with a provider prefix:

  ```yaml
  blocks:
    - itemsadder:ruby_block   # ItemsAdder (real namespaced id)
    - nexo:ruby_ore           # Nexo
    - oraxen:ruby_ore         # Oraxen
  ```

  Per-block permissions follow the existing rule — separator becomes a dot, e.g. `xprivatemines.block.nexo.ruby_ore`.

  All three are optional (soft) dependencies. If a provider is not installed its entries fall back to stone with a clear console warning, and the rest of your configuration is unaffected. Ids resolve automatically once the provider finishes loading and are re-checked when it reloads.

- **Fixed a startup failure when a custom block was listed in `gui.blocks`.** That list is parsed before the custom-block providers were registered, so affected servers failed to enable. The provider registry is now built before any configuration is read.

---

## [2026.3.0.1] — 2026-07-19 — Packet-Mine Hardening ⚙️

- **Tick safety cap for block breaks.** Every packet-mine break now goes through a single ordered dig queue, and the new `max-digs-per-tick` option caps how many are processed per server tick. Under an extreme burst of simultaneous miners the excess simply rolls to the next tick instead of spiking tick time. Defaults to `0` (unlimited), so existing servers behave exactly as before.
- **Requires X-Prison 2026.3.0.1** for the matching area-enchant work: Nuke and the other whole-region enchants now resolve a packet mine's contents in one bulk call from the mine's in-memory store, instead of walking the region block-by-block. On a large mine that removes well over a hundred thousand world lookups per activation.
- **Parity with normal mines.** Area enchants, autosell, block counters and pickaxe exp produce identical results whether a mine is packet-based or a real world mine.
- Store, break dispatcher, overlay listener and X-Prison bridge updated to match, with new queue and load tests covering burst and ordering behaviour.

---

## [2026.3.0.0] — 2026-07-17 — Packet-Based Mines ⚡

- **Packet-based (virtual) mines.** Set `packet-mines: true` in `config.yml` and the ore inside every mining region becomes fully virtual — blocks exist only on players' clients and in an in-memory store, never in the server world:
  - **Instant, lag-free resets** — an in-memory refill plus a packet update to nearby players. No FastAsyncWorldEdit job, no chunk writes, no TPS impact, even with hundreds of mines resetting at once.
  - **Exact block counts** — remaining-block placeholders and the auto-reset threshold are exact instead of estimated.
  - **Full X-Prison support** (X-Prison 2026.3.0.0+) — autosell with visitor tax, pickaxe exp and block counters, all area enchants (Explosive, Layer, Nuke, Laser Beam), bombs, quests and lucky blocks all work on virtual blocks exactly like real ones.
  - **Safe to toggle** — the classic real-block reset stays the default (`packet-mines: false`); switching either direction self-heals on the next restart.

  Supported on **Spigot or Paper 1.20+** (including the 26.x builds); older versions automatically fall back to the classic reset. **Requires `allow-flight=true`** in `server.properties` (players stand on client-side blocks). Mined-out progress is memory-only — mines render full again after a restart. PacketEvents is bundled inside the jar, so there is nothing extra to install. See the **[Packet Mines](Packet-Mines)** page for full setup, requirements and limitations.

- **Instant break option.** New `packet-mines-settings.instant-break` — set it to `true` for one-click mining of every block regardless of pickaxe tier or hardness (the OP-prison feel). Defaults to `false` (vanilla break speed: tool tier, Efficiency, Haste).
- **No more break flicker.** Fixed the broken block briefly flashing back before disappearing on the miner's own screen (a block-change acknowledgement ordering issue on 1.19+ clients).
- **Performance.** "Which mine is at this location" now resolves through a chunk index (O(1)) instead of scanning every mine on each block break — a large win for servers with many mines and players (both packet and classic mode benefit).

---

## [2026.2.4.0] — 2026-07-03

### New Features

- **In-game schematic creator (selection wand + setup GUI).** Build a brand-new mine schematic entirely in-game — no FastAsyncWorldEdit `//copy`, no copying `.schem` files by hand, no measuring coordinates with F3, and no hand-editing `schematic-settings.yml`.

  Run `/pmine schematic` to open a guided setup board that always shows what's captured and what's still missing:
  - **Selection wand** — left-click a block for corner 1, right-click for corner 2 (WorldEdit-style). The wand never actually breaks blocks.
  - **Capture slots** — click **Build** (the whole structure that becomes the `.schem`), **Mine** (the hollow inner area that fills with ore), and **Protection** (the guarded outer zone) to save your selection into each. Stand where players should land and click **Spawn** (and optionally **Reset**).
  - **Region flags** — a built-in editor toggles common WorldGuard flags (`block-break`, `build`, `pvp`, `mob-spawning`, `tnt`, and more) for the mine and protection regions, cycling **ALLOW → DENY → NONE**. New schematics start from your default schematic's flags automatically.
  - **Create** — once everything required is captured, click **Create** and type a name. The plugin saves the `.schem`, writes the full `schematic-settings.yml` entry (working out the mine size for you), and reloads the schematic so players can immediately use `/pmine create <name>`.

  Every step also has a command equivalent: `/pmine schematic wand | build | mine | region | spawn | reset | flags | status | create <name> | cancel` (alias `/pmine sch`). Gated by the new `xprivatemines.command.schematic` permission (OP by default). See [Custom Schematic Setup](https://github.com/Drawethree/X-PrivateMines/wiki/Custom-Schematic-Setup) for the full guide.

### Improvements

- **`/pmine reload` now reloads schematics.** Edits to `schematic-settings.yml` and newly added `.schem` files are picked up on reload instead of only after a full server restart.

### Permissions

- New: `xprivatemines.command.schematic` — access to the in-game schematic creator (default OP).

---

## [2026.2.3.0] — 2026-06-26

### New Features

- **Full ItemsAdder support.** ItemsAdder custom blocks can now be used everywhere vanilla blocks are used:
  - **Mine tiers** — add custom block ids to any tier in `mine-tiers.yml` (e.g. `itemsadder:ruby_block: 20`).
  - **Block selection** — list custom block ids under `gui.blocks` in `config.yml` so players can pick them from the Block Change GUI. Each is gated by `xprivatemines.block.<namespace>.<id>`.
  - **GUI icons** — use a custom item id in the `material:` field of any menu in `guis.yml`.
  - `/pmine forcesetblock <player> <id>` accepts ItemsAdder ids too.

  ItemsAdder is an optional (soft) dependency — nothing changes if it is not installed, and existing vanilla configs keep working unchanged. Supported type: ItemsAdder **"real" blocks**, which fill/reset at full speed and drop correctly when mined. Custom blocks resolve automatically once ItemsAdder finishes loading and are re-checked after `/iareload`.

---

## [2026.2.2.4] — 2026-06-03

### New Features

- **Custom mine names.** Mine owners can give their mine a personal display name with `/pmine setname <name>`. The name appears in the public mines list and in the `%xprivatemines_name%` placeholder. Run `/pmine setname clear` to revert to the default ("OwnerName's Mine").

- **Mine MOTD.** Owners can set a welcome message shown to every player who enters their mine with `/pmine setmotd <message>`. Run `/pmine setmotd clear` to remove it. Whether the owner themselves sees the MOTD is controlled by `mine-motd.show-to-owner` in `config.yml`.

- **Leaderboards.** `/pmine top [category]` opens a paginated GUI ranking all mines. Four built-in categories: `tier`, `size`, `tax`, and `fee`. Players can click any entry to visit that mine (entry fee and ban rules still apply). Everything shown in the GUI — title, item name, and lore — is configurable per category in `config.yml`.

### For Developers & Dashboard

- `PrivateMine` interface now exposes `getMineName()`, `setMineName()`, `getMineMotd()`, `setMineMotd()`, and `getDisplayName()`.
- Dashboard mine endpoints now include `mineName`, `displayName`, and `mineMotd` fields.
- New dashboard endpoints: `PUT /api/mines/{uuid}/name`, `PUT /api/mines/{uuid}/motd`.
- Three new leaderboard endpoints: `/api/leaderboards/largest-mines`, `/highest-fee`, `/highest-tax`.

### New PlaceholderAPI Placeholders

| Placeholder | Description |
|---|---|
| `%xprivatemines_name%` | Mine display name (custom name if set, otherwise "OwnerName's Mine") |
| `%xprivatemines_motd%` | Mine MOTD (empty string if not set) |
| `%xprivatemines_top_<category>_<rank>_name%` | Display name of the mine at leaderboard rank N |
| `%xprivatemines_top_<category>_<rank>_owner%` | Owner name of the mine at leaderboard rank N |
| `%xprivatemines_top_<category>_<rank>_value%` | Sort-field value for the mine at rank N |

### Configuration Changes

- `config.yml` — New `mine-name` section (`max-length: 32`).
- `config.yml` — New `mine-motd` section (`max-length: 128`, `show-to-owner: false`).
- `config.yml` — New `leaderboard.categories` section with four configurable categories (`tier`, `size`, `tax`, `fee`). Each category accepts `enabled`, `display-name`, `gui-title`, `item-name`, and `item-lore`.
- `messages.yml` — Nine new keys: `mine-name-set`, `mine-name-cleared`, `mine-name-too-long`, `your-mine-name`, `mine-motd-set`, `mine-motd-cleared`, `mine-motd-too-long`, `your-mine-motd`, `mine-motd-header`, `leaderboard-invalid-category`.

---

## [2026.2.2.3] — 2026-05-27

### Performance

- **Servers with many mines start up noticeably faster.** Mines are now loaded in parallel at startup instead of one by one, cutting load times significantly on large servers.
- **Removed a hidden per-mine block scan on startup.** Previously, the plugin scanned every block inside each mine region when the server started — on large mines this could add seconds of startup time per mine. This scan has been replaced with a lightweight counter that stays accurate in real time.

### Bug Fixes

- **Mines with a missing WorldGuard region no longer cause issues on startup.** If a mine's region was manually deleted from WorldGuard, the plugin would silently fail to load that mine correctly. It now detects the missing region, skips the affected mine, and logs a clear warning instead.
- **Kicking a player from their mine now always works.** If your server does not have a `/spawn` command, kicked players are now sent to the mine's reset location as a fallback rather than staying put.

### For Addon Developers

- **Addons can now manage other addons via the API.** `XPrivateMinesAPI` has four new methods for listing, enabling, disabling, and loading addons at runtime.
- **New `MineBlockBreakEvent`.** Fired every time a player breaks a block inside a mine. Addons and other plugins can now listen to or cancel these events.
- **Economy operations are now accessible via the API** through the `MineEconomyProvider` interface.
- **New API methods on `PrivateMinesManager`:** look up mines by UUID or owner, list all schematics, reassign a mine to another player, and read pregen progress counters.
- **Addons can now safely use the API in their `onEnable`.** The API is initialised before any addons are loaded, and addons are reloaded automatically when `/pmine reload` is run.

---

## [2026.2.2.2] — 2026-05-26

### Bug Fixes

- **Fixed server error when force-upgrading an offline player's mine.** Running `/pmine forceupgrade` on a player who is not currently online no longer causes a console error.
- **Fixed `/pmine claim` depositing $0.** Claiming tax earnings when nothing has been earned now shows a proper "no earnings" message instead of claiming $0.
- **Fixed `/pmine open` and `/pmine close` not checking current state.** Both commands now inform the player if their mine is already in the requested state, instead of silently repeating the action.
- **Fixed back-navigation breaking after banning a player.** After banning someone via the Manage Bans menu, closing the ban list now correctly returns to the Mine Settings GUI as expected.

### New Features

- **Block change cooldown is now enforced.** Players can only change their mine block once per day (default 86400 seconds, configurable via `player-cooldowns.block-change` in `config.yml`). The `cant-change-block` message in `messages.yml` was previously defined but never actually sent — it is now.
- **Back button in Block Selection GUI.** A Barrier button at the bottom-right of the block picker now returns players to the main mine GUI without having to close the inventory.
- **Three new PlaceholderAPI placeholders:**
  - `%xprivatemines_entry_fee%` — Entry fee (formatted by economy provider)
  - `%xprivatemines_unclaimed_money%` — Unclaimed tax earnings (formatted by economy provider)
  - `%xprivatemines_reset_progress%` — Current mine fill percentage (e.g. `75.00%`)

### Configuration

`config.yml` — new key under `player-cooldowns`:
```yaml
player-cooldowns:
  mine-reset: 10
  block-change: 86400   # NEW — seconds between block changes (default: 1 day)
```

`messages.yml` — three new keys:
```yaml
no-unclaimed-money: ...   # Shown when /pmine claim is run with no earnings
mine-already-open: ...    # Shown when /pmine open is run on an already-open mine
mine-already-closed: ...  # Shown when /pmine close is run on an already-closed mine
```

---

## [2026.2.2.1-BETA]

### New Features

- **Bedrock walls** — Each schematic can now be configured to surround the mine with bedrock walls and floor on every reset. Enable per schematic in `schematic-settings.yml` with `bedrock-walls: true`.

### Bug Fixes

- Fixed orphaned bedrock blocks remaining after `/pmine forceexpand` shrinks a mine to a smaller size.

---

## [2026.2.2.0-BETA]

- Updated to support Minecraft 1.26.x.

---

## [2026.2.1.0]

- Improved mine loading efficiency by 10×.
- All mine data is now stored in a single `mines.yml` file instead of individual files per mine.
- One-time migration command: `/pmine migrate confirm`. See [Setup](https://github.com/Drawethree/X-PrivateMines/wiki/Setup) for instructions.
- Unclaimed (pre-generated) mines are now visible in `/pmine adminlist`.

---

## [2026.2.0.8]

- Fixed issues with `/pmine list`.
- Min/max tax percentage limits now also enforced in GUI edits.
