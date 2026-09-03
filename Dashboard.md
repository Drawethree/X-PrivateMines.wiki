# Dashboard Addon

The Dashboard is an optional premium add-on for X-PrivateMines that gives you a full web admin panel
in any browser. The HTTP server runs embedded inside your Minecraft server process — no external
hosting, no reverse proxy, nothing else to install.

---

## What changed in 1.2.0

The X-Prison dashboard received an interface rebuild that this panel never got, so the two had
drifted apart. This release closes the gap. No features were removed and nothing about accounts,
permissions or settings changed.

- **Every dialog is now a real dialog.** Add and edit tier, staff accounts, schematic upload, the
  two-factor setup and recovery codes, change credentials, kick and message were all floating
  panels: keyboard focus walked out of them into the page behind, Escape did not close them, the
  page underneath still scrolled, and a screen reader was never told a dialog had opened.
- **Number settings were being submitted as text** in every field that takes one.
- **An expired session left the username, role and permissions in the browser** after clearing the
  token. The whole session is dropped now, and the login page says the session expired.
- **The panel now shows which version it is running**, alongside the plugin's, in the sidebar.
- **Demo mode fills in both credentials** on the login page, not just the username. They are only
  sent while demo mode is on; `config.yml` warns that the demo password becomes public.
- **Requests for the tab icon answered with an error.**
- The panel is drawn with the same components as the X-Prison dashboard, so the two read as one
  product. The colour is still green; that is the only intended difference.
- Light mode was fixed in the many places where status colours were dark-mode shades, empty lists
  say they are empty, long block and flag lists are searchable menus, and the panel honours the
  system "reduce motion" setting.
- Each page names itself in the tab, a mistyped address gets a real not-found page, and a page that
  fails to load offers a retry.

---

## Requirements

| Requirement | Notes |
|---|---|
| **X-PrivateMines** | `2026.4.0.0` or newer — the release that exposed blocks, packet mines, auto expand/upgrade and exact currency to addons. On an older plugin the addon still loads, but pages that read those APIs report themselves as unavailable |
| **Java 17+** | Required |
| **Paper / Spigot** | 1.13 – latest |

---

## Installation

1. Download `X-PrivateMines-Dashboard-*.jar` from your purchase platform.
2. Drop the JAR into `plugins/XPrivateMines/addons/`.
3. Restart the server.
4. Open `http://<your-server-ip>:8090` and sign in.

On first start the addon writes `plugins/XPrivateMines/addons/Dashboard/config.yml`, creates its own
SQLite database for accounts, and generates a JWT secret.

> ⚠ **Change the default password before exposing the panel.** The superuser ships as
> `admin` / `changeme`, and the plain-text password in `config.yml` is only read once, on first
> start, to create the bcrypt hash.

---

## Configuration

`plugins/XPrivateMines/addons/Dashboard/config.yml`:

```yaml
# Port the embedded web server listens on.
port: 8090
# Bind address. Empty binds every interface; set a private IP to keep the panel off the internet.
host: ""

# Created on first start only. The password is hashed with bcrypt and the hash is what is stored.
superuser:
  username: admin
  password: changeme

jwt:
  # Auto-generated on first start. Anyone who knows it can forge a login - keep it private.
  secret: ""
  expiry-hours: 24

cors:
  # Set this to your panel's own domain in production.
  allowed-origins: "*"

# Read-only account for letting people try the panel. While this is on, its username and
# password are shown on the login page and filled in for the visitor - that is the point of it,
# so do not reuse a password here that means anything anywhere else.
demo:
  enabled: false
  username: demo
  password: demo
```

> For anything reachable from the internet, bind `host` to a private interface and terminate TLS in
> front of the panel. The addon speaks plain HTTP by design — it is not a public web server.

---

## Pages

Only the pages your account has permission to see appear in the sidebar.

**Colours are rendered, not printed.** Anything the plugin owns and the panel only displays — mine
display names, tier names — is rendered as MiniMessage, the way the server renders it in-game.
Fields you can *edit* deliberately show the raw tags instead, with a live preview beside them,
because a config editor has to let you change the tags.

### Dashboard (Home)

Live overview: mine count, how many are open, players online, and server TPS, plus a list of online
players linking through to their profiles.

### Private Mines

Every mine on the server, with owner, tier, open/closed state and its reset progress.

**Searching, filtering and sorting all happen on the server**, and the list is paged 25 at a time.
That matters on a large server: the panel used to serialise every mine on the server into a single
response. The count in the header is the whole result set, not the page you are looking at.

### Mine Detail

Everything about one mine, and the actions to change it:

- Owner, tier, world, region id and current block composition
- **Set Tier** and **Expand Level** — move the mine up its ladder
- **Mine name** and **MOTD**, both MiniMessage with a live preview as you type
- Open / close the mine to visitors
- Banned player list, with **Ban** and **Unban**
- **Delete Mine**, behind a confirmation

### Mine Tiers

The full tier ladder from [mine-tiers.yml](mine-tiers.yml) — name, upgrade cost and block
composition per tier, with a block picker that includes custom blocks from any registered provider
(Nexo, Oraxen, ItemsAdder) alongside vanilla.

### Mine Schematics

Every schematic the plugin knows about, its settings, and the WorldGuard region flags applied to
mines built from it. Paged, since a server with many schematics would otherwise render them all.

### Players

Searchable, paged list of everyone with a mine, linking to a profile showing their mine and its
current state.

### Leaderboards

Top players by mine tier and the other tracked statistics.

### Mine Pre-generation

Drives `/pmine pregen` from the browser: pick a schematic, start a run, and watch its status and
progress. Pre-generation builds mines ahead of time so a player's first `/pmine create` is instant.

### Plugin Settings

Edits [config.yml](config.yml) live — MiniMessage parsing, debug logging, bStats metrics, the
auto-save interval and the rest — without opening a file or restarting.

### Addons

Lists every loaded X-PrivateMines addon with its version and author, and lets you enable or disable
one.

### Staff Manager *(admin only)*

Create additional accounts without sharing your superuser login.

| Role | Access |
|---|---|
| **ADMIN** | Everything. The superuser from `config.yml` always has this role and cannot be edited through the UI |
| **STAFF** | Only what you grant, per permission |
| **DEMO** | Read-only. Every write is rejected at the API layer whatever the page shows |

Granular STAFF permissions: `PLAYERS_VIEW` / `PLAYERS_MANAGE`, `MINES_VIEW` / `MINES_RESET` /
`MINES_MANAGE` / `MINES_DELETE`, `TIERS_VIEW` / `TIERS_MANAGE`, `SCHEMATICS_VIEW` /
`SCHEMATICS_MANAGE`, `LEADERBOARDS_VIEW`, `SETTINGS_VIEW` / `SETTINGS_MANAGE`, `PREGEN`,
`ADDONS_VIEW`, `AUDIT_LOG`, `BROADCAST`, `MASS_DELETE`.

> **New permissions are never added to existing accounts.** After updating the addon, a staff account
> that had everything before will not see new pages until you tick the new permissions here.

### Security

Per-account two-factor authentication (TOTP), compatible with Google Authenticator, Authy,
1Password and the rest. Recovery codes are issued at enrolment and shown once.

### Audit Log

A timestamped record of every action taken through the panel — who changed what, and when.

### Danger Zone

- **Broadcast** — send a message to every online player. Raw MiniMessage, with a live preview, so a
  gradient looks like a gradient before you send it.
- **Delete all mines** — exactly what it says, behind a typed `DELETE ALL MINES` confirmation.

> ⚠ Mass deletion is permanent. Take a backup first.

---

## Authentication & Security

- **JWT** authentication; tokens expire after `jwt.expiry-hours` (default 24).
- Passwords stored as **bcrypt** hashes.
- Every `/api/*` route requires a valid token — the login page is the only public endpoint.
- Sessions are individually revocable, and every action is audit-logged.
- Two-factor authentication is available per account and is opt-in.

---

## Troubleshooting

**The panel will not load.** Check the console on startup for
`Dashboard started on port 8090`. If the port is already taken, change `port` and restart.

**"Not available on this version".** The page needs an API added in X-PrivateMines `2026.4.0.0`.
Update the plugin.

**I forgot the admin password.** Stop the server, delete the account row from the addon's SQLite
database (or delete the database to start fresh), set a new `superuser.password` in `config.yml`,
and restart.

---

Need help? [Join the Discord](https://discord.gg/ZeSkmEC6mG).
