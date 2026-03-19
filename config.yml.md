```yaml
use-minimessage: true
# Enables using of minimessage in titles / texts / messages

enable-debug: false
# Enables extra debug logging (useful for developers)

enable-metrics: false
# Enables bStats plugin metrics (anonymous usage data)

private-mines-world: private_mines
# Name of the world where private mines are placed.

last-x: 0
last-z: 0
# Internal use only. Tracks placement coordinates for the next mine. Do not modify manually!

default-entry-fee: 500000.0
# Default entry fee players must pay to enter another player’s mine.

min-entry-fee: 0.0
max-entry-fee: 1000000.0
# Allowed range for entry fee values.

min-tax: 0.0
max-tax: 30.0
# Allowed tax percentage range players can set for their mines.

default-tax: 10
# Default tax rate applied to mine earnings.

space-between-mines: 250
# Distance in blocks between mines to avoid overlaps.

default-reset-percentage: 50
# Default percentage of blocks mined before auto-reset.

min-reset-percentage: 30
max-reset-percentage: 90
# Allowed range for configurable reset percentage.

reset-check-interval-seconds: 2
# How frequently (in seconds) to check for auto-reset conditions.

auto-save-interval-seconds: 90
# How often (in seconds) plugin saves all mine data.

economy:
  type: Vault # [Available: Vault, X-Prison, CoinsEngine, PlayerPoints]
  currency: tokens # currency name, only used for X-Prison and CoinsEngine

player-cooldowns:
  mine-reset: 10 # in seconds

main-command:
  - pmine
  - mine
  - privatemine
# Main command aliases

gui:
  blocks:
    - STONE
    - COBBLESTONE
    - COAL_ORE
    - IRON_ORE
    - DEEPSLATE_IRON_ORE
    - COPPER_ORE
    - GOLD_ORE
    - DEEPSLATE_GOLD_ORE
    - REDSTONE_ORE
    - DEEPSLATE_REDSTONE_ORE
    - LAPIS_ORE
    - DEEPSLATE_LAPIS_ORE
    - EMERALD_ORE
    - DEEPSLATE_EMERALD_ORE
    - DIAMOND_ORE
    - DEEPSLATE_DIAMOND_ORE
    - NETHER_QUARTZ_ORE
    - NETHER_GOLD_ORE
    - IRON_BLOCK
    - COPPER_BLOCK
    - GOLD_BLOCK
    - LAPIS_BLOCK
    - REDSTONE_BLOCK
    - EMERALD_BLOCK
    - DIAMOND_BLOCK
    - ANCIENT_DEBRIS
    - NETHERITE_BLOCK
# List of blocks players can choose from in the GUI to set their mine content.

sounds:
  click: UI_BUTTON_CLICK
  success: ENTITY_PLAYER_LEVELUP
  info: BLOCK_NOTE_BLOCK_PLING
  error: BLOCK_NOTE_BLOCK_BASS
  teleport: ENTITY_ENDERMAN_TELEPORT
  open: BLOCK_WOODEN_DOOR_OPEN
  close: BLOCK_WOODEN_DOOR_CLOSE
  upgrade: UI_TOAST_CHALLENGE_COMPLETE
# Sound effects used by various plugin features for feedback.

placeholders:
  xprivatemines_is_open:
    true: "✔ Open"
    false: "✖ Closed"
  xprivatemines_has:
    true: "true"
    false: "false"
# PAPI translations for placeholders
```