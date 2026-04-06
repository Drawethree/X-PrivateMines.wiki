***
# Commands

_[] - Required argument_
_{} - Optional argument_

## Player Commands
* **/pmine create [schematic_name]** - Creates a new private mine for given schematic
* **/pmine upgrade** - Attempt to upgrade your private mine to next tier
* **/pmine expand** - Attempt to expand your private mine by 1x1
* **/pmine reset** - Manually reset your private mine
* **/pmine open** - Opens your mine to public
* **/pmine close** - Closes your mine from public
* **/pmine entryfee [amount]** - Sets the entry fee of your mine
* **/pmine tax [amount]** - Sets tax percentage for your private mine
* **/pmine claim** - Claims earned money from mine (taxes)
* **/pmine kick [player]** - Kicks player from your private mine
* **/pmine ban [player]** - Bans a player for your private mine
* **/pmine unban [player]** - Unbans a player
* **/pmine list** - Opens a Private Mines GUI for visiting open mines

## Admin Commands
* **/pmine adminlist** - Opens GUI to manage players private mines
* **/pmine pregen [schematic] [amount]** - Pre-generates private mines.
* **/pmine pregenstop** - Stops on-going pre-generation
* **/pmine status** - Shows status (number of owned and unowned) private mines
* **/pmine forcedelete [player]** - Deletes a player's private mine
* **/pmine forcecreate [schematic] [player]** - Creates a private mine for player
* **/pmine forceupgrade [player] {tier}** - Upgrades a player's mine by 1 tier, or sets it to tier, if specified
* **/pmine forceexpand [player] {expand_level}** - Expands a player's mine by 1, or sets the expand level, if specified
* **/pmine forcesetblock [player] [MATERIAL]** - Sets player's mine block in private mine to given material
* **/pmine migrate confirm** - Migrates existing private mines from /mines folder into mines.yml (Not relevant if you did not have version 2026.2.1.0 previously on server)

* **/pmine reload** - Reloads the plugin 


# Permissions
* xprivatemines.admin - Admin permission
* xprivatemines.command.[COMMAND]- Permission to execute a command
* xprivatemines.block.[MATERIAL] - Permission to change mine blocks to respective MATERIAL in private mine