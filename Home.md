![X-PrivateMines Banner](https://i.imgur.com/REo8eQK.png)

# X-PrivateMines

[![Discord](https://img.shields.io/discord/1387881708581290257?label=Discord&logo=Discord)](https://discord.com/invite/ZeSkmEC6mG)

**X-PrivateMines** is a feature-rich private mine plugin for Paper/Spigot servers. Each player can own their own mine, customize its block composition, upgrade it through tiers, expand its size, control access with entry fees and taxes, and earn income from other players mining there.

---

## ✨ Features

| Feature | Description |
|---|---|
| **Private Mines** | Every player gets their own isolated mine in a dedicated world |
| **Mine Tiers** | Upgrade mines through configurable tiers with different block compositions |
| **Mine Expansion** | Expand the mine area up to a configurable maximum |
| **Entry Fee** | Charge visitors a one-time fee to enter your mine |
| **Tax System** | Earn a percentage of blocks broken by visitors |
| **Open / Close** | Toggle whether your mine is publicly accessible |
| **Block Customization** | Choose what block fills your mine from a configurable list |
| **Custom Block Support** | Use ItemsAdder, Nexo or Oraxen custom blocks in tiers, block selection, and GUI icons |
| **Auto-Reset** | Mine auto-resets when a configurable percentage of blocks are mined |
| **AFK Block** | Stand at your mine's AFK Block to keep mining while AFK, with X-Prison enchants, autosell and upgradable speed |
| **Player Ban/Kick** | Ban or kick players from your mine |
| **PlaceholderAPI** | Full PAPI support with 20 placeholders |
| **Multiple Economies** | Vault, X-Prison, ExcellentEconomy, PlayerPoints |
| **Schematic Support** | FAWE-based schematic templates for mine layout |
| **Pregen System** | Pre-generate mines in bulk for instant player delivery |
| **Addon System** | Extensible addon API for custom functionality |
| **GUI-Driven** | Fully configurable inventory GUIs for all interactions |

---

## 📋 Requirements

| Dependency | Type | Notes |
|---|---|---|
| [Paper](https://papermc.io) / [Spigot](https://www.spigotmc.org) 1.13+ | **Required** | Paper recommended, Spigot supported |
| Java 17+ | **Required** | Must be installed on the server JVM |
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | **Required** | Economy bridge |
| [FastAsyncWorldEdit (FAWE)](https://www.spigotmc.org/resources/fastasyncworldedit.13932/) | **Required** | Schematic pasting and block fills |
| [WorldGuard](https://dev.bukkit.org/projects/worldguard) | **Required** | Region protection per mine |
| [helper](https://github.com/lucko/helper) | **Required** | Internal utility library (lucko/helper) |
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | Optional | Enables PAPI placeholders |
| [X-Prison](https://www.spigotmc.org/resources/x-prison.90490/) | Optional | X-Prison token economy support; required for the [AFK Block](AFK-Block) (2026.3.0.0+) |
| [ExcellentEconomy / CoinsEngine](https://www.spigotmc.org/resources/) | Optional | CoinsEngine currency support |
| [PlayerPoints](https://www.spigotmc.org/resources/playerpoints.80745/) | Optional | PlayerPoints support |
| [Multiverse-Core](https://www.spigotmc.org/resources/multiverse-core.390/) | Optional | Recommended for world management |
| [ItemsAdder](https://www.spigotmc.org/resources/73355/) | Optional | Use custom blocks in mine tiers, block selection, and GUI icons |
| [Nexo](https://nexomc.com) | Optional | Use custom blocks in mine tiers, block selection, and GUI icons |
| [Oraxen](https://oraxen.com) | Optional | Use custom blocks in mine tiers, block selection, and GUI icons |

---

## 📚 Wiki Pages

### General
* [Home](https://github.com/Drawethree/X-PrivateMines/wiki) — You are here
* [Setup](https://github.com/Drawethree/X-PrivateMines/wiki/Setup) — Installation & first-time configuration
* [Custom Schematic Setup](https://github.com/Drawethree/X-PrivateMines/wiki/Custom-Schematic-Setup) — Step-by-step guide to adding a custom mine schematic
* [Commands & Permissions](https://github.com/Drawethree/X-PrivateMines/wiki/Commands-&-Permissions) — Full command and permission reference
* [Placeholders](https://github.com/Drawethree/X-PrivateMines/wiki/Placeholders) — PlaceholderAPI variables
* [AFK Block](https://github.com/Drawethree/X-PrivateMines/wiki/AFK-Block) — Mine while AFK at your mine's AFK Block

### Configuration Files
* [config.yml](https://github.com/Drawethree/X-PrivateMines/wiki/config.yml) — Main plugin settings
* [messages.yml](https://github.com/Drawethree/X-PrivateMines/wiki/messages.yml) — All player-facing messages
* [mine-tiers.yml](https://github.com/Drawethree/X-PrivateMines/wiki/mine-tiers.yml) — Mine tier definitions & block compositions
* [schematic-settings.yml](https://github.com/Drawethree/X-PrivateMines/wiki/schematic-settings.yml) — Schematic templates & region settings
* [guis.yml](https://github.com/Drawethree/X-PrivateMines/wiki/guis.yml) — GUI layout & item customization
* [afk-block.yml](https://github.com/Drawethree/X-PrivateMines/wiki/afk-block.yml) — AFK Block settings, tiers & hologram

### Support
* [FAQ](https://github.com/Drawethree/X-PrivateMines/wiki/Frequently-Asked-Questions) — Frequently asked questions
* [Changelog](https://github.com/Drawethree/X-PrivateMines/wiki/Changelog) — Release notes

### For Developers
* [Developer API](https://github.com/Drawethree/X-PrivateMinesAPI) — X-PrivateMinesAPI repository

---

## 🔗 Links

* [SpigotMC Page](https://www.spigotmc.org/resources/x-privatemines.126985/)
* [Discord Support](https://discord.com/invite/ZeSkmEC6mG)
* [Developer API Repository](https://github.com/Drawethree/X-PrivateMinesAPI)
