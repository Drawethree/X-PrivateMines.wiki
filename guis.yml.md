# guis.yml

Controls all inventory GUIs in the plugin. Located at `/plugins/XPrivateMines/guis.yml`.

All text supports MiniMessage formatting. After editing, run `/pmine reload`.

> **Italics.** Minecraft renders item names and lore in italics unless a plugin explicitly turns that off. As of 2026.3.0.9 the plugin does, so your text renders upright — write `<i>text</i>` (or `<italic>`) around anything you *do* want italic. On earlier versions with `use-minimessage: true`, all menu text came out italic and there was no way to switch it off.

---

## GUIs Overview

| GUI Key | Opened By | Description |
|---|---|---|
| `private-mine-gui` | `/pmine` (no args) | Main mine management panel |
| `private-mine-settings-gui` | Settings button in main GUI | Access, tax, fee, and reset controls |
| `block-change-gui` | Change Block button in main GUI | Block type selector |
| `private-mine-banned-players-gui` | Manage Bans in settings GUI | View and unban players |
| `afk-block-gui` | `/afkblock` | [AFK Block](AFK-Block) teleport and upgrades |

---

## private-mine-gui

Opened by `/pmine`. Contains 7 action buttons in a 3-row inventory.

| Slot | Key | Material | Action |
|---|---|---|---|
| 10 | `teleport` | ENDER_PEARL | Teleport to your mine |
| 11 | `change-block` | DIAMOND_ORE | Open block selection GUI |
| 12 | `claim-tax` | GOLD_INGOT | Claim accumulated tax earnings |
| 13 | `settings` | COMPARATOR | Open settings GUI |
| 14 | `upgrade` | NETHER_STAR | Upgrade mine to next tier |
| 15 | `expand` | NETHER_STAR | Expand mine size |
| 16 | `reset` | BARRIER | Manually reset mine |

**Lore placeholders:**
- `%upgrade_level%` — Current tier name
- `%upgrade_cost%` — Cost of next upgrade
- `%expand_level%` — Current expansion level
- `%expand_cost%` — Cost of next expansion

---

## private-mine-settings-gui

7 controls in a 3-row inventory.

| Slot | Key | Material | Action |
|---|---|---|---|
| 10 | `toggle-open` | IRON_DOOR | Toggle public/private access |
| 11 | `manage-bans` | PLAYER_HEAD | Open banned players GUI |
| 12 | `toggle-auto-expand` | PISTON | Toggle [Auto Expand](config.yml#auto-expand--auto-upgrade) |
| 13 | `set-reset-percentage` | CLOCK | Set auto-reset threshold |
| 14 | `toggle-auto-upgrade` | NETHER_STAR | Toggle [Auto Upgrade](config.yml#auto-expand--auto-upgrade) |
| 15 | `set-tax` | GOLD_INGOT | Set tax percentage |
| 16 | `set-entry-fee` | EMERALD | Set entry fee |

**Lore placeholders:** `%status%`, `%tax%`, `%fee%`, `%reset%`, `%expand_level%`, `%expand_cost%`, `%tier%`, `%upgrade_cost%`, `%auto_expand%`, `%auto_upgrade%`

`%auto_expand%` and `%auto_upgrade%` render as `ENABLED` / `DISABLED`. The two toggle buttons are hidden automatically when the matching feature is switched off server-wide in [config.yml](config.yml) — setting `enabled: false` on the item here hides it regardless.

---

## block-change-gui

5-row inventory. Blocks come from the `gui.blocks` list in `config.yml`.

**Lore states:**
- `selected-lore` — shown on the currently active block
- `unlocked-lore` — blocks the player can select; `%block%` = material name
- `locked-lore` — blocks requiring a permission the player lacks; `%perm%` = permission suffix

---

## private-mine-banned-players-gui

5-row inventory for ban management.

- **Ban button** (slot 44): Click to type a player name in chat to ban them
- **Banned player skulls**: Click any skull to unban

---

## Labels and the visit list

`labels:` holds the words the menus fill in themselves, and `visit-gui:` the `/pmine visit` list
(2026.4.1.0+). Both are translated for each player like the rest of the file.

```yaml
labels:
  open: "&a&lOPEN"            # %status% in the settings menu
  closed: "&c&lCLOSED"
  max: "&c&lMAX"              # a maxed expand level or tier cost
  enabled: "&a&lENABLED"      # %auto_expand% / %auto_upgrade%
  disabled: "&c&lDISABLED"
  next-page: "&aNext Page"    # visit list and leaderboards
  previous-page: "&cPrevious Page"
  unknown-player: "Unknown"   # a leaderboard owner without a name
  no-tier: "N/A"

visit-gui:
  title: "&2&lPrivate Mines &7- &a&lVisit"
  item-name: "&e&l%mine_name%"
  item-lore:                  # %miners%, %fee% and %tax% (with its % sign)
    - " "
    - "&7* Miners: &c%miners%"
    - " "
    - "&7* Entry Fee: &c%fee%"
    - "&7* Miner Tax: &c%tax%"
    - " "
    - "&e> Click to teleport"
```

## afk-block-gui

The `/afkblock` menu of the [AFK Block](AFK-Block) (2026.4.2.0+). `upgrade` is shown until the
player reaches the highest tier, then `upgrade-maxed` takes its place (both use slot 15).

Placeholders in names and lore: `%tier%`, `%max_tier%`, `%bps%` (bonuses included), `%tier_bps%`,
`%bonus_bps%`, `%next_tier%`, `%next_bps%`, `%cost%`, `%session_blocks%`.

```yaml
afk-block-gui:
  title: <dark_gray>» <gradient:#FF5555:#AA0000><bold>AFK Block</bold></gradient> <dark_gray>«
  rows: 3
  items:
    teleport:
      enabled: true
      slot: 11
      material: ENDER_PEARL
      name: <gradient:#FFD700:#FFA500><bold>Go to AFK Block</bold></gradient>
      lore:
        - ''
        - <gray>Teleport to the AFK Block area.</gray>
        - ''
        - <yellow><italic>Click to teleport.</italic></yellow>
    upgrade:
      enabled: true
      slot: 15
      material: NETHERITE_BLOCK
      name: <gradient:#FFD700:#FFA500><bold>AFK Block</bold></gradient> <gray>(</gray><yellow>Tier %tier%</yellow><gray>)</gray>
      lore:
        - ''
        - '<gold><bold>Information:</bold></gold>'
        - '<yellow>+</yellow> <white>Current Tier: <gold>%tier%</gold>'
        - '<yellow>+</yellow> <white>Current BPS: <gold>%bps%</gold>'
        - ''
        - '<gold><bold>Next Upgrade:</bold></gold>'
        - '<yellow>+</yellow> <white>Tier: <gold>%next_tier%</gold>'
        - '<yellow>+</yellow> <white>BPS: <gold>%next_bps%</gold>'
        - '<yellow>+</yellow> <white>Cost: <gold>%cost%</gold>'
        - ''
        - <yellow><italic>Click to upgrade.</italic></yellow>
    upgrade-maxed:
      enabled: true
      slot: 15
      material: NETHERITE_BLOCK
      name: <gradient:#FFD700:#FFA500><bold>AFK Block</bold></gradient> <gray>(</gray><green><bold>MAXED</bold></green><gray>)</gray>
      lore:
        - <gray>Maxed Upgrade</gray>
        - ''
        - '<gold><bold>Information:</bold></gold>'
        - '<yellow>+</yellow> <white>Current Tier: <gold>%tier%</gold>'
        - '<yellow>+</yellow> <white>Current BPS: <gold>%bps%</gold>'
        - ''
        - <green><bold>UPGRADE MAXED</bold></green>
```

---

## Full Default File

```yaml
private-mine-gui:
  title: "<dark_gray>» <gradient:#FFD700:#FFA500><bold>Your Private Mine</bold></gradient> <dark_gray>«"
  rows: 3
  items:
    teleport:
      enabled: true
      slot: 10
      material: ENDER_PEARL
      name: "<gradient:#00FF7F:#32CD32>✦ <bold>Teleport to Mine</bold></gradient>"
      lore:
        - ''
        - "<gray>Instantly warp to your</gray>"
        - "<gray>personal mining zone.</gray>"
        - ''
        - "<yellow><italic>Click to teleport.</italic></yellow>"
    change-block:
      enabled: true
      slot: 11
      material: DIAMOND_ORE
      name: "<gradient:#00E5FF:#00BFFF>⛏ <bold>Change Mine Block</bold></gradient>"
      lore:
        - ''
        - "<gray>Select what block</gray>"
        - "<gray>your mine regenerates with.</gray>"
        - ''
        - "<yellow><italic>Click to change.</italic></yellow>"
    claim-tax:
      enabled: true
      slot: 12
      material: GOLD_INGOT
      name: "<gradient:#FFD700:#FFA500>💰 <bold>Claim Tax Rewards</bold></gradient>"
      lore:
        - ''
        - "<gray>Collect earnings from</gray>"
        - "<gray>others mining in your plot.</gray>"
        - ''
        - "<yellow><italic>Click to claim money.</italic></yellow>"
    settings:
      enabled: true
      slot: 13
      material: COMPARATOR
      name: "<gradient:#1E90FF:#4169E1>⚙ <bold>Settings</bold></gradient>"
      lore:
        - ''
        - "<gray>Adjust access, tax, and visibility</gray>"
        - "<gray>for your private mine.</gray>"
        - ''
        - "<yellow><italic>Click to open settings.</italic></yellow>"
    upgrade:
      enabled: true
      slot: 14
      material: NETHER_STAR
      name: "<gradient:#FF77FF:#DA70D6>⬛ <bold>Upgrade Mine</bold></gradient>"
      lore:
        - ''
        - "<gray>Upgrade your mine to the next tier.</gray>"
        - ''
        - "<white>Current Tier:</white> <green>%upgrade_level%</green>"
        - "<white>Next Tier Cost:</white> <gold>%upgrade_cost%</gold>"
        - ''
        - "<yellow><italic>Click to upgrade.</italic></yellow>"
    expand:
      enabled: true
      slot: 15
      material: NETHER_STAR
      name: "<gradient:#FF77FF:#DA70D6>⬛ <bold>Expand Mine</bold></gradient>"
      lore:
        - ''
        - "<gray>Increase the size of your mine</gray>"
        - "<gray>for more mining space.</gray>"
        - ''
        - "<white>Current Level:</white> <green>%expand_level%</green>"
        - "<white>Next Upgrade Cost:</white> <gold>%expand_cost%</gold>"
        - ''
        - "<yellow><italic>Click to expand.</italic></yellow>"
    reset:
      enabled: true
      slot: 16
      material: BARRIER
      name: "<gradient:#FF5555:#FF0000>♻ <bold>Reset Mine</bold></gradient>"
      lore:
        - ''
        - "<gray>Regenerate your mine</gray>"
        - "<gray>with your current block settings.</gray>"
        - ''
        - "<yellow><italic>Click to reset.</italic></yellow>"

private-mine-settings-gui:
  title: "<dark_gray>» <gradient:#FFD700:#FFA500><bold>Mine Settings</bold></gradient> <dark_gray>«"
  rows: 3
  items:
    toggle-open:
      enabled: true
      slot: 10
      material: IRON_DOOR
      name: "<gradient:#FFD700:#FFA500>🚪 <bold>Mine Status:</bold> <green>%status%</green></gradient>"
      lore:
        - ''
        - "<gray>Toggle your mine between:</gray>"
        - "<white>- <green>Open to Public</green></white>"
        - "<white>- <red>Private</red></white>"
        - ''
        - "<yellow><italic>Click to toggle.</italic></yellow>"
    manage-bans:
      enabled: true
      slot: 11
      material: PLAYER_HEAD
      name: "<gradient:#FF5555:#B22222>🚫 <bold>Manage Banned Players</bold></gradient>"
      lore:
        - ''
        - "<gray>View or unban players</gray>"
        - "<gray>from your private mine.</gray>"
        - ''
        - "<yellow><italic>Click to manage bans.</italic></yellow>"
    toggle-auto-expand:
      enabled: true
      slot: 12
      material: PISTON
      name: "<gradient:#FF77FF:#DA70D6>⬛ <bold>Auto Expand:</bold> %auto_expand%</gradient>"
      lore:
        - ''
        - "<gray>Automatically buy the next</gray>"
        - "<gray>expand level whenever your mine</gray>"
        - "<gray>resets and you can afford it.</gray>"
        - ''
        - "<white>Current Level:</white> <green>%expand_level%</green>"
        - "<white>Next Level Cost:</white> <gold>%expand_cost%</gold>"
        - ''
        - "<yellow><italic>Click to toggle.</italic></yellow>"
    toggle-auto-upgrade:
      enabled: true
      slot: 14
      material: NETHER_STAR
      name: "<gradient:#FF77FF:#DA70D6>⬛ <bold>Auto Upgrade:</bold> %auto_upgrade%</gradient>"
      lore:
        - ''
        - "<gray>Automatically buy the next</gray>"
        - "<gray>tier whenever your mine</gray>"
        - "<gray>resets and you can afford it.</gray>"
        - ''
        - "<white>Current Tier:</white> <green>%tier%</green>"
        - "<white>Next Tier Cost:</white> <gold>%upgrade_cost%</gold>"
        - ''
        - "<yellow><italic>Click to toggle.</italic></yellow>"
    set-tax:
      enabled: true
      slot: 15
      material: GOLD_INGOT
      name: "<gradient:#FFD700:#FFA500>📊 <bold>Set Tax Rate</bold></gradient>"
      lore:
        - ''
        - "<gray>Current Rate:</gray> <white>%tax%%</white>"
        - ''
        - "<gray>Control how much you earn</gray>"
        - "<gray>from other players mining.</gray>"
        - ''
        - "<yellow><italic>Click to change.</italic></yellow>"
    set-entry-fee:
      enabled: true
      slot: 16
      material: EMERALD
      name: "<gradient:#00FF7F:#32CD32>💵 <bold>Set Entry Fee</bold></gradient>"
      lore:
        - ''
        - "<gray>Current Fee:</gray> <white>%fee%</white>"
        - ''
        - "<gray>Charge visitors to access your mine.</gray>"
        - ''
        - "<yellow><italic>Click to set fee.</italic></yellow>"
    set-reset-percentage:
      enabled: true
      slot: 13
      material: CLOCK
      name: "<gradient:#00E5FF:#00BFFF>♻ <bold>Set Reset Percentage</bold></gradient>"
      lore:
        - ''
        - "<gray>Current Value:</gray> <white>%reset%%</white>"
        - ''
        - "<gray>Controls how much must be</gray>"
        - "<gray>mined before auto-reset.</gray>"
        - ''
        - "<yellow><italic>Click to change.</italic></yellow>"

block-change-gui:
  title: "<dark_gray>» <gradient:#FFD700:#FFA500><bold>Block Selection</bold></gradient> <gray>|</gray> <white>Private Mine</white> <dark_gray>«"
  rows: 5
  selected-lore:
    - ''
    - "<gradient:#00FF7F:#32CD32>✅ <bold>CURRENTLY SELECTED</bold></gradient>"
  unlocked-lore:
    - ''
    - "<gray>Set your mine block to:</gray>"
    - "<white>%block%</white>"
    - ''
    - "<yellow><italic>Click to change.</italic></yellow>"
  locked-lore:
    - ''
    - "<gradient:#FF5555:#B22222>⛔ Locked Block</gradient>"
    - "<dark_gray>Requires permission:</dark_gray>"
    - "<gray>xprivatemines.block.%perm%</gray>"

private-mine-banned-players-gui:
  title: "<dark_gray>» <gradient:#FF5555:#B22222><bold>Banned Players</bold></gradient> <dark_gray>«"
  rows: 5
  ban-button:
    enabled: true
    material: ANVIL
    name: "<gradient:#FFD700:#FFA500>✋ <bold>Ban a Player</bold></gradient>"
    lore:
      - ''
      - "<gray>Manually enter a player name</gray>"
      - "<gray>to ban from your mine.</gray>"
      - ''
      - "<yellow><italic>Click to type a name.</italic></yellow>"
    slot: 44
  banned-player:
    name: "<gradient:#FF5555:#B22222>%player%</gradient>"
    lore:
      - "<gray>Click to unban this player.</gray>"
```

---

## Customization Tips

- **Slot numbers** are 0-indexed. For a 3-row GUI (27 slots): slot 0 = top-left, slot 26 = bottom-right.
- Set `enabled: false` on any item to hide it.
- Any valid [Bukkit Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) name works for `material`. With [ItemsAdder](https://www.spigotmc.org/resources/73355/), [Nexo](https://nexomc.com) or [Oraxen](https://oraxen.com) installed you can also use a custom item id here — e.g. `material: itemsadder:ruby`, `material: nexo:ruby`, or `material: oraxen:ruby`.
- Empty lore lines use `''` (two single quotes).
- All text supports full MiniMessage: gradients, colors, bold, italic, etc.
