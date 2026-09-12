# Installation

1. Drop `X-Warden-1.1.0.jar` into `plugins/`.
2. Start the server.
3. Type `/xwarden`.

There is no step four. There are **no required dependencies** — X-Prison, Vault and PlaceholderAPI
are all optional, and X-Warden works out what is present and says so in your console.

Already running 1.0.0? See [Upgrading](Upgrading) — drop the new jar in and start; your settings
are kept and every change the upgrade makes is named in the console.

## Requirements

| | |
|---|---|
| Server | Paper or Spigot 1.21.8. H2 and the connection pool are fetched through the server's `libraries:` block, so the machine needs to reach Maven Central the first time it starts |
| Java | 21, which is what Minecraft 1.21 itself requires |
| Folia | **not supported** — `folia-supported: false` is declared, rather than left to fail at runtime |
| Database | its own H2 file by default. MySQL (one server per database) with one setting, or X-Prison's own database with `storage.type: auto` when the core is installed |

## What it writes

On first start, into `plugins/X-Warden/`:

| File | What it is |
|---|---|
| `warden.yml` | modules, thresholds, actions, storage, webhook |
| `warden-gui.yml` | the staff menus, and every line they write into lore |
| `warden-messages.yml` | every line staff or players see, including the guidance text |
| `warden-punishments.yml` | the punishment presets and their ladders |
| `client-signatures.yml` | what marks a client as a cheat, a mod, or harmless |
| `vulnerabilities.yml` | plugin versions with a known dupe or money exploit |
| `anticheats.yml` | the other anticheats whose flags `/xwarden sus` collects |
| `presets/` | `balanced.yml`, `lenient.yml`, `strict.yml`, and any preset you drop in |
| `network-salt.txt` | the salt used to hash connection addresses; never leaves your server |
| `warden.mv.db` | the database, unless you configured MySQL |
| `logs/` | X-Warden's own log, rotated |
| `backups/` | a copy of a config file taken before the first write of each run |
| `reports/` | case files written by `/xwarden export` |
| `addons/` | jars X-Warden loads alongside itself, such as the dashboard |

> ⚠️ **`warden.mv.db` is the ledger, the violation history, the fingerprints and the sessions.**
> Back it up. To regenerate a default config, delete the individual `.yml` file — never the folder.

When an update adds a setting, it is written into your `warden.yml` **with its comment**, at the
end of its section, on the next start — nothing else in the file moves. A value you have already
set is never changed by an update, with one exception the [Upgrading](Upgrading) page describes:
a pairing an earlier version shipped broken.

## Reading the startup banner

The banner is the whole install report. A healthy start on a server with X-Prison looks like this:

```
Storing Warden's data separately from X-Prison, because storage.type is h2 rather than auto.
X-Prison found. Using its text renderer and pickaxe identity, and watching its currency events directly.
Running on X-Prison, storing data in its own database.
Economy data comes from X-Prison.
Sell prices look sane.
Module economy enabled.
Every unstackable item carries an identity; duplicates are found as they move and the copy is quarantined.
Module integrity enabled.
Module automation enabled.
Module network enabled.
Client detection: 6 probe signatures, probe on.
Module client enabled.

X-Warden v1.1.0 enabled
 │ Platform  X-Prison
 │ Database  its own (h2)
 │ Economy   X-Prison
 │ Modules   5/5
 │ Preset    balanced
 │ Config    plugins\X-Warden
 │ Startup   2655ms
 └ Start with /xwarden
```

A few seconds later, once the other plugins have finished loading:

```
No installed plugin matches a known vulnerability (33 entries checked).
```

Lines worth acting on if you see them:

- **"No economy is available, so economy checks are off."** Expected on a server with neither
  X-Prison nor Vault. Install one to unlock the economy module; mining automation, item duplication,
  linked accounts and client detection are unaffected.
- **"[tuning] ... can never alert"** — a threshold you changed cannot be reached at that check's
  reporting rate. The line says which check and what the arithmetic is; see
  [Configuration](Configuration).
- **"[vulnerability] ..."** — an installed plugin's version is listed with a known dupe or money
  exploit, with the source link. See [Plugin Vulnerabilities](Plugin-Vulnerabilities).
- **"warden.yml upgrade: ..."** — one line per change an upgrade made to your file. See
  [Upgrading](Upgrading).

## Upgrading from the X-Prison addon

X-Warden used to ship as an X-Prison addon. If you ran that build:

1. Delete `plugins/X-Prison/addons/X-Prison-Warden-*.jar` — otherwise both load.
2. Your old `xprison.warden.*` permissions keep working wherever you actually granted them.
3. Your old config folder at `plugins/X-Prison/addons/Warden/` is **not** read. Copy across anything
   you had tuned, and keep `network-salt.txt` if you want stored account links to stay comparable.

## Giving staff access

Nothing appears in chat until somebody holds the alerts permission:

```
/lp group mod permission set xwarden.admin true
/lp group mod permission set xwarden.alerts true
```

See [Commands & Permissions](Commands-&-Permissions) for the full list, and give `xwarden.bypass` to
staff and build accounts so their own testing never lands in the inbox.
