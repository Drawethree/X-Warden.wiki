# Changelog

## Unreleased

**One cheater no longer buries the flag list**
- Repeats of the same check on the same player are one row in `/xwarden flags`, carrying a count and
  how long it has been going. Marking that row handled deals with every repeat behind it.
- `alerts.throttle-seconds` now counts per player per **module** and defaults to 60 rather than 5. A
  live macro trips four automation checks every analysis window; they arrive as one alert, and the
  next one that gets through says how many were held back. A duplicated item or a money finding on
  that same player is a different module and still comes straight through.
- Nothing is flagged less often. Violation levels build exactly as before.

**Getting from an alert to a decision**
- Alerts carry the finding's id, and `[ Open this finding ]` opens its evidence screen directly
  instead of the player report. New command `/xwarden flag <id>`.
- Chat alerts now show what ordinary players look like on the same measurement, which until now only
  reached the evidence screen.
- `/xwarden flags --text` prints what each finding actually found, not just its check id.
- Back returns where you came from instead of always to the hub, and stepping through findings
  survives a trip to the player report.
- The hub and the player report are laid out with the panels you read above the buttons that change
  something, separated by a blank row.

**Action required — detection is slightly more sensitive**
- `presets/balanced.yml` set the automation `score-threshold` to 70 while `warden.yml` documented 60,
  and the preset was what actually ran. It is 60 on both now, as the documentation always said. A
  macro that randomises inside a fixed loop scores 69 and was being missed. If your server was quiet
  at 70 and you would rather keep it there, set `modules.automation.score-threshold: 70` in your own
  `warden.yml`.

**Action required on an existing install — the new alert throttle is not picked up for you**
- Your own `warden.yml` already holds the old `alerts.throttle-seconds: 5`, and a value you hold
  always outranks a new default; that is what stops an upgrade overwriting your settings. Set it to
  60 and run `/xwarden reload`. The flag list groups repeats either way.

**Fixes**
- The evidence screen printed a literal `%player%` in the guidance for `multiplier-mismatch`.
- `/xwarden unfreeze` did not check `xwarden.freeze`, so anyone with admin could undo a freeze they
  had no permission to create.
- `/xwarden help` is answered for anybody, so a moderator holding only `xwarden.alerts` who clicks an
  alert has a route forward instead of a bare refusal.
- Clearing violation levels asks before it does it, on both screens that offer it.
- A frozen player walking into a wall is told once, not once per tick.
- `/xwarden resolve <TAB>` offers ids again after a restart.
- The linked-accounts row reaches both accounts; the report's linked-accounts panel opens.
- Currency lists past fourteen currencies are reachable.
- Player heads show the player's own face, the currency screens no longer show a wall of panes named
  "Gray Stained Glass Pane", and page arrows say which way they go.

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
