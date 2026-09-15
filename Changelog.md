# Changelog

## 1.1.0

The headline features, then everything else that arrived since 1.0.0. Already on 1.0.0? See
[Upgrading](Upgrading).

- **Real-time anti-dupe with quarantine.** Every unstackable item gets an identity the first time
  X-Warden sees it in a real container — a player's inventory, an ender chest, a chest, a hopper, a
  shulker box's contents — and the same identity in two places at once is caught the moment it
  happens, not at the next sweep. The copy that should not exist is taken into quarantine, stored
  in full, never deleted, and handed back with a click or `/xwarden quarantine restore` - a prison
  pickaxe comes back with a fresh identity too. Two holders of one identity look exactly like a
  dupe handed to a friend and are treated as one; a third makes it look like a kit, shop or crate
  template, and also like a duper selling copies, so X-Warden pauses on that identity and asks:
  `/xwarden template confirm` withdraws the findings, hands the copies back and ignores it for good
  (then `/xwarden unstamp` fixes the template), `reject` keeps treating it as a dupe. Linked accounts
  count as one holder. A conflict waiting on an offline player or an unloaded chunk survives a
  restart; a copy in a chunk nobody is near is waited on, not written off; cancelled inventory
  events and commands are read too, so a kit item is stamped the moment it arrives. The relog
  dupe, overstacked stacks and operator-only contraband are caught too, and a carry review flags
  wealth out of proportion to time online. See [Anti-Dupe](Anti-Dupe).
- **A punishment system with escalating presets.** `/xwarden punish`, a button on every player
  report and evidence screen, and `warden-punishments.yml`: named ladders for ban, IP-ban, mute,
  IP-mute, warn and kick, with full history and staff notes. It runs your ban plugin's commands
  where you configure them and applies timed bans and mutes itself where you do not. X-Warden never
  picks a preset for you — staff decide. See [Punishments](Punishments).
- **Cheat client detection.** As a player joins, X-Warden reads the client brand, the plugin
  channels it registers, and — on Java clients — briefly asks the client to resolve a key only a
  particular cheat mod defines. Meteor, Wurst and LiquidBounce ship; the list is yours to edit in
  `client-signatures.yml`. A confirmed cheat client is kicked by default. Bedrock players are never
  probed. See [Client Detection](Client-Detection).
- **A plugin vulnerability finder.** Installed plugins are checked against `vulnerabilities.yml` on
  every start; a version with a known dupe or money exploit is named in the console, in
  `/xwarden status` and on Discord, with the source link behind the claim. The list ships with
  33 entries across 21 plugins - X-Prison, EssentialsX, QuickShop-Hikari, Towny, BentoBox and the
  trade, auction, ender chest, grave, crate and skyblock plugins that had a dupe on record - each
  resting on the developer's own release notes. See [Plugin Vulnerabilities](Plugin-Vulnerabilities).
- **One place for every anticheat.** `/xwarden sus` lists what Grim, Vulcan, Matrix or Spartan
  flagged a player for, beside X-Warden's own findings. X-Warden never acts on another anticheat's
  flag. See [External Anticheats](External-Anticheats).
- **Discord posts for punishments and vulnerabilities**, each its own editable embed.
- **Violation levels survive a restart.** The level that decides when a check escalates is written
  through on every change and restored before any module starts, so a nightly restart no longer
  hands every cheater a clean slate.
- **Upgrading keeps every setting you chose.** `warden.yml` is brought up to date one line at a
  time: new keys go in with their comment at the end of their section, nine threshold pairings 1.0.0
  shipped unreachable are corrected where a file still carries exactly that pairing, every change is
  named in the console, and the original is copied to `backups/` first. See [Upgrading](Upgrading).
- **Every word on a menu is yours to change.** Each menu in `warden-gui.yml` has a `text:` block
  for the lines it writes into lore, and `warden-messages.yml` holds the words and colours every
  reading is shown with. See [Configuration](Configuration#text).
- **A page-at-a-time `/xwarden help`**, listing every subcommand.

Also new since 1.0.0:

- **Presets are files now, and yours to edit.** `balanced`, `lenient` and `strict` are written to
  `plugins/X-Warden/presets/` on the first start, and any `.yml` in that folder is a preset from the
  next reload — edit one, copy one under a new name, or drop in one you bought. Deleting one of the
  three restores it on the next start. A preset still only moves thresholds: never an action, never
  a check switched off, never a punishment on its own. See [Configuration](Configuration#presets).
- **Three presets, sold separately.** *OP Prison* is tuned for big
  numbers, maxed pickaxes breaking a block every tick and a full server, so a prestige jump, a gang
  pooling money and a two-hour silent grind are not what gets reported. *Casual Prison* is tuned for
  human-speed mining, multipliers in the tens and a smaller crowd, so the peer checks work with
  twelve people measured and the timing signals have real data to read. *Economy Server* is for survival,
  skyblock, factions and towns — money and no prison, on X-Warden alone or beside Vault — where
  income comes from a shop rather than a pickaxe, so a big sale, a hoard cashed in and a strip miner
  in a 1x1 tunnel are not what gets reported, and the items worth duplicating on a survival server
  are named. Each is one file: drop it into `presets/` and run `/xwarden preset <name>`.
- **`sensitivity` now means what the config says, on every check.** Above `1.0` is more forgiving,
  below is stricter. The automation checks divided by it instead of multiplying, so `lenient`'s
  `1.6` on the composite score turned a threshold of 75 into 47 and lenient flagged sooner than
  balanced; the payment-ring and circulation checks scaled their confidence the wrong way; and on
  `multiplier-mismatch` and `lifetime-spike` the key did nothing at all. Every check now moves in
  the same direction, `lenient` and `strict` were retuned for it, and the build guard that proves
  each check can reach its action accounts for a sensitivity that lowers what a finding is worth.
- **The Discord embed is yours to lay out, and it shows the player's head.** Every part of the post
  is in `warden.yml`: the name and picture it appears under, the title's link, an author line, a
  footer, a thumbnail and a large image, the timestamp, and the wording of each reading. The
  thumbnail and the author icon default to the player's head from their UUID — Discord fetches the
  picture, so it costs your server nothing. Anything left `""` is left out rather than sent blank.
  The digest's body is a template too, and `/xwarden webhook <player>` posts a sample finding past
  the filters and the throttle so the layout can be checked without waiting for a real one. See
  [Configuration](Configuration#webhook).
- **Two accounts from one address are now listed.** The shared-connection signal weighs `0.60` of
  the linked-accounts confidence, up from `0.45`, so one address on its own reaches the `60` floor
  and a person's Java and Bedrock accounts show up in `/xwarden links` without also needing to pay
  each other or log in together. Nothing about this module acts on anybody. See
  [Linked Accounts](Linked-Accounts).
- **A web dashboard.** A browser panel, shipped as an [addon](Addons) — drop the jar into
  `plugins/X-Warden/addons/` and open port 8095. Findings with their evidence, player reports, the
  ledger, duplicate items, linked accounts and mining scores, plus a live feed and a settings editor.
  Staff accounts get per-page permissions and optional two-factor sign-in, and everything anyone does
  through it is recorded. See [Dashboard](Dashboard).
- **An addon system.** Any jar in `plugins/X-Warden/addons/` is loaded at startup in dependency
  order and listed by `/xwarden addons`. Addons start and stop without a restart, each gets its own
  folder for config and data, and one that fails to load says why in a sentence rather than a stack
  trace — without stopping the others. See [Addons](Addons).
- **Upgrading an addon without restarting.** `/xwarden addons unload <name>` lets go of the jar so
  the file can be replaced, then `/xwarden addons load <file>.jar` reads the new one. Stopping an
  addon is not enough by itself: a stopped addon still holds its jar open, so replacing the file and
  starting it again ran the version it started with. The [dashboard](Dashboard)'s Addons page does
  the same without the typing — every addon but itself.
- **A public API of its own.** The developer contract moved into
  [X-WardenAPI](https://github.com/Drawethree/X-WardenAPI), so nothing compiles against the plugin
  itself. Ten areas — findings, ledger, economy, item integrity, linked accounts, automation,
  modules, client detection, staff actions and configuration — and a version number, so an addon
  built against a newer
  X-Warden refuses politely instead of throwing. See [Developer API](Developer-API).
- **`/xwarden preset` no longer rewrites your config.** Most of `warden.yml` is comments explaining
  what a false positive on each check looks like, and switching preset used to re-emit the whole
  document through a YAML library, reindenting it and degrading it a little each time. Every write
  X-Warden makes now changes the one line the setting lives on and leaves every other byte alone.
  Anything it cannot place beyond doubt — a list, a nested block, a key that appears twice — it
  refuses rather than guesses, and the file is backed up before the first change of each session.

## 1.0.0

First release.

- **Automation** — six signals over the last 200 breaks, scored against what an ordinary player on
  your server produces, never against a break rate. Includes a tick floor so a maxed pickaxe is not
  mistaken for a macro, and a filter so area enchants are not mistaken for one either.
- **Economy** — an invariant guard that refuses malformed money at the boundary and reports it as a
  defect rather than an accusation, four-checkpoint multiplier auditing, peer-relative income
  anomalies, circular payment detection, a three-tier ledger and a dry-run-by-default rollback.
- **Integrity** — duplicate items proven by identity, with circulation accounting and lag correlation.
- **Linked accounts** — five behavioural signals, reported and never punished.
- **/xwarden calibrate** — measures the automation thresholds from your own players and suggests
  values, so you are not running numbers guessed for somebody else's server.
- **A flag list one determined cheater cannot bury.** The checks that catch a live macro report
  again for as long as it continues, which is what builds the violation level. Repeats of the same
  check on the same player are shown as a single row carrying the count and how long it has been
  going, and marking that row handled deals with every finding behind it. Staff chat is throttled
  the same way, per player per module, so four automation checks saying the same thing arrive as one
  alert with a count of what was held back — while a duplicated item or a money finding on that same
  player is a different module and still comes straight through.
- **An alert that leads somewhere.** Every alert carries its finding's id and opens that finding's
  evidence screen in one click: the measurements, what ordinary players produce on each of them, and
  what to do next. Never a recommended punishment — staff decide.
- Seven staff menus, twenty-one commands, twelve placeholders, three presets, a Discord webhook, and
  every line staff see configurable.
- Duplicate detection covers only unstackable items, because an identity lives in the item's
  metadata and splitting a stamped stack would report a duplicate nobody created.
- No telemetry of any kind.
