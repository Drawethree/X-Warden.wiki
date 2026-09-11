# Changelog

## Unreleased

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
  itself. Nine areas — findings, ledger, economy, item integrity, linked accounts, automation,
  modules, staff actions and configuration — and a version number, so an addon built against a newer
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
