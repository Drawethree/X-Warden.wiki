# Changelog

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
