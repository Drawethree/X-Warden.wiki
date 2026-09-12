# FAQ & Troubleshooting

### Nothing is appearing in chat

**Run `/xwarden status` first.** It answers all three of the questions below at once, and it works
from the console as well as in game.

Three things, in order:

1. **Does anybody hold `xwarden.alerts`?** It defaults to op, so a non-op moderator rank has to be
   granted it explicitly. Without it, findings are recorded and visible in `/xwarden flags` but
   nobody is told.
2. **Are you bypassed?** `/lp user <you> permission check xwarden.bypass`. A wildcard `*` on an owner
   rank grants it, and a bypassed player is never reported — which looks exactly like the plugin
   being broken while you test it.
3. **Has the check reached its violation threshold?** Statistical checks log until the level builds.
   `/xwarden flags` shows everything, including what never reached chat.
4. **Have you quietened them yourself?** `/xwarden alerts` toggles your own alerts, and `status`
   says which way it is set.

Violation levels survive a restart: they are written through on every change and restored before
the modules start, less the decay the downtime is worth. `/xwarden vl <player>` shows where somebody
stands right now.

### A duplicate was found but nobody was reported

Every holder of the item is exempt. X-Warden says so in your console rather than staying silent.

### I duplicated an item and it was not detected

Only unstackable items carry an identity, and an item is stamped the first time X-Warden sees it in
a real container — so copy something that has already been in an inventory, not one just spawned
with `/give`. Two copies also have to be readable at the same moment: an offline player's inventory
and an unloaded chunk are looked at again when they can be, never inferred. Creative mode is
ignored on purpose. And a plugin that stores items in its own storage is a blind spot until it
registers a container source. See [Anti-Dupe](Anti-Dupe).

### A normal player is being flagged for automation

Run [Calibration](Calibration). The shipped thresholds are a guess about somebody else's server, and
that is the intended fix rather than turning the check off.

If it is one specific player, open their report and look at *which* signals fired. A high score built
entirely from `Unbroken session` is a person who mines for a long time, not a macro.

### My players all mine at maximum speed. Will they be flagged?

No. Below `tick-floor-millis` the timing signals report nothing at all, because the server is setting
the pace and not the player. See [Automation](Automation).

### Does it work without X-Prison?

Yes. Automation, duplicate detection and quarantine, cheat client detection, punishments, the
vulnerability finder, `/xwarden sus` and linked accounts all work standalone. The economy module
needs X-Prison or Vault, and the full economy feature set needs X-Prison. See [Home](Home).

### Does it support Folia?

No. `folia-supported: false` is declared rather than left to fail at runtime.

### Discord stopped receiving anything

Warden throttles repeat posts about the same player and the same check for `webhook.throttle-seconds`
(30 by default), because Discord rate-limits each webhook and one determined macro used to be enough
to reach that limit — at which point *nothing* gets through, not just the repeats.

It also only posts findings at `webhook.min-action` or above, `ALERT` by default. A finding whose
action was downgraded to `LOG` because the violation level is not there yet no longer reaches
Discord, which matches what your staff see in chat.

And the url has to be `https://`. Anything else is refused rather than sent in the clear; the console
says so once, and `/xwarden status` says so every time.

### How do I keep a case after the flag is pruned?

`/xwarden export <player> [days]` writes the whole thing — findings with their readings, the ledger
window, linked accounts, violation levels — to a plain text file in `plugins/X-Warden/reports/`.
Flags are deleted on `violation-retention-days`; a case you have to argue over usually outlives that.

### Does it phone home?

No. The only outbound connection X-Warden ever makes is the Discord webhook you configure yourself.
No telemetry, no update check, no metrics.

### `/xwarden reload` said it failed

A config file did not parse. X-Warden kept the settings already in force rather than silently
reverting everything to defaults — read the console line, fix the YAML, and reload again.

### Can I undo a rollback?

A rollback writes its own ledger row, so re-running one over the same window will not double-count.
There is no single undo button. Preview first — `--apply` is refused unless you previewed the same
player and window in the last two minutes.

### It found bugs in my other plugins

That is normal and expected on an established server. A malformed amount is reported as a defect in
whatever produced it, never as an accusation against the player who happened to be standing there.
