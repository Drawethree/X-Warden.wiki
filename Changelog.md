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
- Five staff menus, fifteen commands, six placeholders, three presets, a Discord webhook, and every
  line staff see configurable.
- Duplicate detection covers only unstackable items, because an identity lives in the item's
  metadata and splitting a stamped stack would report a duplicate nobody created.
- No telemetry of any kind.
