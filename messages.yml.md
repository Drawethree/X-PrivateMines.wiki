# messages.yml

All player-facing messages are defined here. Located at `/plugins/XPrivateMines/messages.yml`.

All text supports **MiniMessage** formatting (enabled by default). After editing, run `/pmine reload`.

> MiniMessage reference: https://docs.advntr.dev/minimessage/format.html

---

## Global placeholder: `%currency%`

*Since 2026.3.0.9.* Usable in **any** message on this page, and replaced with the display name of whichever currency the plugin charges in, as configured under `economy` in [config.yml](config.yml):

| `economy.type` | `%currency%` becomes |
|---|---|
| `X-Prison` | the currency's display name — e.g. `Tokens`, `Gems` |
| `ExcellentEconomy` | the currency's name |
| `PlayerPoints` | `points` |
| `Vault` | the economy plugin's currency name (plural, else singular) |

Falls back to `money` if the economy is not set up. Servers upgrading from an earlier version keep their existing wording — put `%currency%` into `messages.yml` yourself where you want it, most usefully in `no-money`:

```yaml
  no-money: "<red>💸 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You do not have enough %currency%!"
```

---

## Message Keys & Placeholders

| Key | Description | Placeholders |
|---|---|---|
| `no-perm` | Shown when a player lacks permission | — |
| `no-mine` | Player has no private mine | — |
| `no-money` | Player cannot afford the action | `%currency%` |
| `mine-generation-started` | Mine paste has begun | — |
| `mine-generation-in-progress` | Player re-ran create while their mine is still being pasted *(2026.4.0.2)* | — |
| `mine-created` | Mine successfully created | — |
| `mine-exists` | Player already has a mine | — |
| `mine-expand-success` | Mine successfully expanded | — |
| `mine-expand-failed-max-level` | Mine is at max expansion | — |
| `mine-upgrade-success` | Mine upgraded | `%tier%` |
| `mine-upgrade-failed-max-tier` | Mine is at highest tier | — |
| `auto-expand-enabled` | Owner switched Auto Expand on | — |
| `auto-expand-disabled` | Owner switched Auto Expand off | — |
| `auto-upgrade-enabled` | Owner switched Auto Upgrade on | — |
| `auto-upgrade-disabled` | Owner switched Auto Upgrade off | — |
| `mine-full` | Mine has no room for more players | — |
| `mine-close` | Mine closed | — |
| `mine-open` | Mine opened | — |
| `mine-block-changed` | Mine block changed | `%block%` |
| `mine-refill` | Mine reset/refilled | — |
| `mine-invalid-schematic` | Unknown schematic name | `%name%` |
| `mine-reset-cooldown` | Reset on cooldown | `%time%` |
| `remove-player` | Player removed from mine | `%player%` |
| `teleport-admin` | Admin teleported to player mine | `%player%` |
| `delete-admin` | Admin deleted a mine | `%player%` |
| `player-already-banned` | Target already banned | — |
| `player-not-online` | Target not online | — |
| `player-not-banned` | Target is not banned | — |
| `player-banned` | Player banned | `%player%` |
| `player-unbanned` | Player unbanned | `%player%` |
| `cant-ban-yourself` | Tried to ban self | — |
| `cant-unban-yourself` | Tried to unban self | — |
| `cant-kick-yourself` | Tried to kick self | — |
| `player-not-in-mine` | Target not in your mine | — |
| `player-kicked` | Player kicked | `%player%` |
| `cant-change-block` | Block change on cooldown (once/day) | — |
| `no-unclaimed-money` | No tax earnings to claim | — |
| `mine-already-open` | `/pmine open` used on an already-open mine | — |
| `mine-already-closed` | `/pmine close` used on an already-closed mine | — |
| `mine-name-set` | Custom mine name saved | `%name%` |
| `mine-name-cleared` | Custom mine name removed | — |
| `mine-name-too-long` | Name exceeds max length | `%max%` |
| `your-mine-name` | Displays current mine name | `%name%` |
| `mine-motd-set` | MOTD saved | — |
| `mine-motd-cleared` | MOTD removed | — |
| `mine-motd-too-long` | MOTD exceeds max length | `%max%` |
| `your-mine-motd` | Displays current MOTD | `%motd%` |
| `mine-motd-header` | Prefix prepended to the MOTD message on entry | — |
| `leaderboard-invalid-category` | Unknown leaderboard category entered | `%categories%` |
| `your-tax` | Displays current tax | `%tax%` |
| `tax-set` | Tax changed | `%tax%` |
| `invalid-tax` | Tax value out of range | — |
| `your-entry-fee` | Displays current entry fee | `%fee%` |
| `fee-set` | Entry fee changed | `%fee%` |
| `invalid-fee` | Fee value out of range | — |
| `you-banned` | Player tried to enter a mine they are banned from | — |
| `mine-claimed` | Tax earnings claimed | `%money%` |
| `invalid-reset-percentage` | Reset percentage out of range | — |
| `reset-percentage-set` | Reset percentage changed | `%reset%` |

---

## AFK Block

Messages of the [AFK Block](AFK-Block) (2026.4.2.0+).

| Key | Description | Placeholders |
|---|---|---|
| `afk-block-start` | Player started AFK-mining | `%bps%` |
| `afk-block-stop` | Player left the AFK Block | `%blocks%` |
| `afk-block-no-pickaxe` | Action bar: player at the AFK Block without a pickaxe | — |
| `afk-block-preparing` | Action bar: the mine's invisible copy is being prepared | — |
| `afk-block-unavailable` | Action bar: the AFK Block cannot be used (e.g. no empty space below the plot) | — |
| `afk-block-blocked` | Another plugin cancelled 20 AFK breaks in a row | — |
| `afk-block-actionbar` | Action bar while AFK-mining (only with `display.actionbar: true`) | `%bps%`, `%blocks%`, `%tier%` |
| `afk-block-not-set` | `/afkblock tp`, but the player's mine has no AFK Block | — |
| `afk-block-teleported` | Teleported to the AFK Block | — |
| `afk-block-upgraded` | Bought the next tier | `%tier%`, `%bps%` |
| `afk-block-max-tier` | Already at the highest tier | — |
| `afk-block-not-enough` | Cannot afford the next tier | `%cost%` |
| `afk-block-economy-unavailable` | The upgrade economy is not installed | — |
| `afk-block-disabled` | `/afkblock` while the feature is off | — |
| `afk-block-usage` | Unknown `/afkblock` argument | `%command%` |
| `afk-block-player-not-found` | `/afkblock settier` with an unknown player | `%player%` |
| `afk-block-tier-set` | `/afkblock settier` done | `%player%`, `%tier%` |
| `afk-block-location-set` | `/pmine setafk` / `forcesetafk` done | — |
| `afk-block-location-cleared` | `/pmine setafk clear` / `forcesetafk <player> clear` done | — |
| `afk-block-not-in-plot` | `setafk` / `forcesetafk` used outside the mine's plot | — |

The title shown while AFK-mining is `titles.afk-block` (placeholders `%bps%`, `%blocks%`, `%tier%`).
Set `display.title: false` in [afk-block.yml](afk-block.yml#display) to turn it off.

```yaml
messages:
  afk-block-start: <green>⛏ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>You started mining while AFK at <red>%bps% BPS</red>.
  afk-block-stop: '<gray>⛏ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>You stopped AFK mining. Blocks broken: <red>%blocks%</red>.'
  afk-block-no-pickaxe: <red>Hold your pickaxe to mine while AFK!
  afk-block-preparing: <gray>Preparing your AFK Block...
  afk-block-unavailable: <red>This AFK Block is unavailable right now.
  afk-block-blocked: <red>⛔ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>Your AFK mining is being blocked by the server. Please tell a staff member.
  afk-block-actionbar: <red>AFK Block</red> <gray>|</gray> <white>%bps% BPS</white> <gray>|</gray> <white>%blocks% blocks</white>
  afk-block-not-set: <yellow>⚠ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>Your mine has no AFK Block yet.
  afk-block-teleported: <green>⛏ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>Teleported to your AFK Block.
  afk-block-upgraded: <green>⬆ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>Upgraded to tier <yellow>%tier%</yellow> (<red>%bps% BPS</red>).
  afk-block-max-tier: <yellow>⚠ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>Your AFK Block is already maxed.
  afk-block-not-enough: <red>💸 <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>You need <yellow>%cost%</yellow> to upgrade your AFK Block.
  afk-block-economy-unavailable: <red>⛔ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>AFK Block upgrades are not available right now (economy not found).
  afk-block-disabled: <red>⛔ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>The AFK Block is disabled on this server.
  afk-block-usage: <yellow>⚠ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>/%command% <gray>[upgrade|tp]</gray>
  afk-block-player-not-found: <red>⛔ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>Player <yellow>%player%</yellow> was not found.
  afk-block-tier-set: <green>✔ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>Set <yellow>%player%</yellow>'s AFK Block to tier <yellow>%tier%</yellow>.
  afk-block-location-set: <green>✔ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>The AFK Block is now where you are standing.
  afk-block-location-cleared: <green>✔ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>The AFK Block location was reset to the schematic's default.
  afk-block-not-in-plot: <red>⛔ <bold><gradient:#FF5555:#AA0000>AFK BLOCK</gradient></bold>
    » <white>Stand inside the mine's plot to place its AFK Block.

titles:
  afk-block:
    enabled: true
    title: <bold><gradient:#FF5555:#AA0000>AFK Block</gradient></bold> <gray>(</gray><red>%bps% BPS</red><gray>)</gray>
    subtitle: '<gray>Blocks Broken: <red>%blocks%</red>'
    fade-in: 0
    stay: 30
    fade-out: 10
```

---

## Title Configuration

Titles appear as fullscreen messages when players perform certain actions. Each entry under `titles:` has:

| Field | Description |
|---|---|
| `enabled` | Set `false` to disable this title entirely |
| `title` | Large text at the top |
| `subtitle` | Smaller text below the title |
| `fade-in` | Ticks to fade in (20 ticks = 1 second) |
| `stay` | Ticks to stay visible |
| `fade-out` | Ticks to fade out |

| Title Key | When Shown | Subtitle Placeholder |
|---|---|---|
| `mine-created` | After mine is created | — |
| `mine-expanded` | After mine is expanded | `%xprivatemines_size%` |
| `mine-upgraded` | After mine is upgraded | `%xprivatemines_tier%` |
| `reset-percentage` | When setting reset % in chat | — |
| `entry-fee` | When setting entry fee in chat | — |
| `tax-percentage` | When setting tax % in chat | — |
| `ban-player` | When banning a player via chat input | — |
| `afk-block` | While AFK-mining at an [AFK Block](AFK-Block), refreshed every second | `%bps%`, `%blocks%`, `%tier%` |

---

## Full Default File

```yaml
messages:
  no-perm: "<red>⛔ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You don't have permission!"
  no-mine: "<yellow>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You are not a member of any private mine!"
  no-money: "<red>💸 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You do not have enough %currency%!"
  mine-generation-started: "<gold>📦 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <gray>Generating Private Mine..."
  mine-generation-in-progress: "<gold>📦 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <gray>Your private mine is still being generated, please wait..."
  mine-created: "<gold>📦 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <green>Your private mine was created! Use <white>/pmine</white>"
  mine-exists: "<red>⛔ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You already have a private mine!"
  mine-expand-success: "<green>✔ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Your mine has been successfully expanded!"
  mine-expand-failed-max-level: "<red>⛔ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Your mine is already at the maximum expand!"
  mine-upgrade-success: "<green>✅ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Successfully upgraded your mine to <yellow>%tier%</yellow>!"
  mine-upgrade-failed-max-tier: "<red>❌ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Your mine is already at the highest tier!"
  auto-expand-enabled: "<green>✔ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Auto Expand is now <green>ENABLED</green>. Your mine will expand itself on reset."
  auto-expand-disabled: "<red>⛔ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Auto Expand is now <red>DISABLED</red>."
  auto-upgrade-enabled: "<green>✔ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Auto Upgrade is now <green>ENABLED</green>. Your mine will upgrade itself on reset."
  auto-upgrade-disabled: "<red>⛔ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Auto Upgrade is now <red>DISABLED</red>."
  mine-full: "<gold>📦 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>That mine is currently full!"
  mine-close: "<red>🔒 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You have closed your private mine."
  mine-open: "<green>🔓 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You have opened your private mine."
  remove-player: "<green>❌ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Successfully removed <yellow>%player%</yellow> from your private mine."
  teleport-admin: "<aqua>🧭 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Teleporting you to <yellow>%player%</yellow>'s <aqua>private mine."
  delete-admin: "<red>🗑 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Deleted <yellow>%player%</yellow>'s private mine. Reset to default."
  mine-block-changed: "<green>♻ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You have changed your mine blocks to <yellow>%block%</yellow>."
  mine-refill: "<green>♻ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Your mine has been refilled."
  player-already-banned: "<yellow>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>That player is already banned."
  player-not-online: "<yellow>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>That player is not online."
  player-not-banned: "<yellow>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>That player is not banned."
  player-banned: "<red>🚫 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You have banned <yellow>%player%</yellow>."
  player-unbanned: "<green>✅ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You have unbanned <yellow>%player%</yellow>."
  cant-ban-yourself: "<red>⛔ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You can't ban yourself!"
  cant-unban-yourself: "<red>⛔ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You can't unban yourself!"
  cant-kick-yourself: "<red>⛔ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You can't kick yourself!"
  player-not-in-mine: "<yellow>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>That player is not in your private mine."
  player-kicked: "<green>✅ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You have kicked <yellow>%player%</yellow> from your mine."
  cant-change-block: "<yellow>⌛ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You can only change your mine's content once a day!"
  your-tax: "<aqua>💰 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Your tax is: <yellow>%tax%%</yellow>."
  tax-set: "<green>📈 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Tax set to <yellow>%tax%%</yellow> successfully!"
  invalid-tax: "<red>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Please enter a tax between <yellow>0%</yellow> and <yellow>30%</yellow>."
  your-entry-fee: "<aqua>💵 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Your entry fee is: <yellow>%fee%</yellow>."
  fee-set: "<green>💸 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Entry fee set to <yellow>%fee%</yellow> successfully!"
  invalid-fee: "<red>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Fee must be more than <yellow>0</yellow> and at most <yellow>1,000,000</yellow>."
  you-banned: "<red>🚫 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You are banned from entering this mine."
  mine-claimed: "<green>🏆 <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You have claimed <yellow>%money%</yellow>!"
  invalid-reset-percentage: "<red>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Please enter a percentage between <yellow>30</yellow> and <yellow>90</yellow>."
  reset-percentage-set: "<green>♻ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Reset percentage set to <yellow>%reset%</yellow>."
  mine-invalid-schematic: "<red>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Invalid schematic name '<yellow>%name%</yellow>'."
  mine-reset-cooldown: "<red>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <red>Please wait <white>%time%</white> seconds before resetting your mine."
  no-unclaimed-money: "<yellow>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>You have no earnings to claim."
  mine-already-open: "<yellow>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Your mine is already open!"
  mine-already-closed: "<yellow>⚠ <bold><gradient:#FFD700:#FFA500>PRIVATE MINES</gradient></bold> » <white>Your mine is already closed!"

titles:
  reset-percentage:
    enabled: true
    title: "<gradient:#FFD700:#FFA500><bold>Reset Percentage</bold></gradient>"
    subtitle: "<gray><italic>Type percentage (e.g. 50). Type 'cancel' to abort.</italic>"
    fade-in: 10
    stay: 60
    fade-out: 15
  entry-fee:
    enabled: true
    title: "<gradient:#00FFA3:#00BFFF><bold>Entry Fee</bold></gradient>"
    subtitle: "<gray><italic>Type amount in chat. Type 'cancel' to abort.</italic>"
    fade-in: 10
    stay: 60
    fade-out: 15
  tax-percentage:
    enabled: true
    title: "<gradient:#FF7F50:#FFD700><bold>Tax Percentage</bold></gradient>"
    subtitle: "<gray><italic>Type amount in chat. Type 'cancel' to abort.</italic>"
    fade-in: 10
    stay: 60
    fade-out: 15
  ban-player:
    enabled: true
    title: "<gradient:#FF0000:#8B0000><bold>Ban Player</bold></gradient>"
    subtitle: "<gray><italic>Type player name in chat. Type 'cancel' to abort.</italic>"
    fade-in: 10
    stay: 60
    fade-out: 15
  mine-created:
    enabled: true
    title: "<gradient:#FFD700:#FFA500><bold>Mine Created</bold></gradient>"
    subtitle: "<white>Please use /pmine</white>"
    fade-in: 10
    stay: 60
    fade-out: 15
  mine-expanded:
    enabled: true
    title: "<gradient:#32CD32:#008000><bold>Mine Expanded</bold></gradient>"
    subtitle: "<white>You have expanded your mine to <yellow>%xprivatemines_size%</yellow>"
    fade-in: 10
    stay: 60
    fade-out: 15
  mine-upgraded:
    enabled: true
    title: "<gradient:#00BFFF:#1E90FF><bold>Mine Upgraded</bold></gradient>"
    subtitle: "<yellow>%xprivatemines_tier%</yellow>"
    fade-in: 10
    stay: 60
    fade-out: 15
```
