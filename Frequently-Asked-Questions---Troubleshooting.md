# FAQ & Troubleshooting

### Nothing is appearing in chat

Three things, in order:

1. **Does anybody hold `xwarden.alerts`?** It defaults to op, so a non-op moderator rank has to be
   granted it explicitly. Without it, findings are recorded and visible in `/xwarden flags` but
   nobody is told.
2. **Are you bypassed?** `/lp user <you> permission check xwarden.bypass`. A wildcard `*` on an owner
   rank grants it, and a bypassed player is never reported — which looks exactly like the plugin
   being broken while you test it.
3. **Has the check reached its violation threshold?** Statistical checks log until the level builds.
   `/xwarden flags` shows everything, including what never reached chat.

### A duplicate was found but nobody was reported

Every holder of the item is exempt. X-Warden says so in your console rather than staying silent.

### I duplicated an item and it was not detected

Only items that carry an identity can be detected. Prison pickaxes always do; everything else has to
be named in `custom-materials`, and **stamped by a sweep before you copy it**. See
[Integrity](Integrity).

Also check the copy is somewhere X-Warden looks: not on an offline player, not inside a shulker box,
not in a chest in the world.

### A normal player is being flagged for automation

Run [Calibration](Calibration). The shipped thresholds are a guess about somebody else's server, and
that is the intended fix rather than turning the check off.

If it is one specific player, open their report and look at *which* signals fired. A high score built
entirely from `Unbroken session` is a person who mines for a long time, not a macro.

### My players all mine at maximum speed. Will they be flagged?

No. Below `tick-floor-millis` the timing signals report nothing at all, because the server is setting
the pace and not the player. See [Automation](Automation).

### Does it work without X-Prison?

Yes. Automation, duplicate detection and linked accounts all work standalone. The economy module needs
X-Prison or Vault, and the full economy feature set needs X-Prison. See [Home](Home).

### Does it support Folia?

No. `folia-supported: false` is declared rather than left to fail at runtime.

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
