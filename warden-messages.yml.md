```yaml
# =============================================================================
#  X-Warden messages
#
#  This file, with every key explained, is also on the wiki:
#  https://github.com/Drawethree/X-Warden/wiki/warden-messages.yml
# =============================================================================
#  Every line is MiniMessage: https://docs.advntr.dev/minimessage/format.html
#  Set a line to "" to silence it completely - an empty line sends nothing at
#  all, not a bare prefix.
#
#  The "guidance" block near the bottom is what staff read when they open a
#  finding. It tells a moderator what to do next. It deliberately never tells
#  them to punish anybody: Warden reports, staff decide.
# =============================================================================

prefix: "<dark_red><bold>X-WARDEN <dark_gray>| <gray>"

no-permission: "<red>You do not have permission to do that."
players-only: "<red>Only a player can use that."
unknown-player: "<red>No player named <white>%player%</white> has ever joined."
player-offline: "<red><white>%player%</white> is not online."
module-off: "<red>The <white>%module%</white> module is switched off in warden.yml."
reloaded: "<green>Configuration reloaded."
reload-failed: "<red>Reload failed. Check the console."
bad-duration: "<red>'<white>%input%</white>' is not a duration. Try 30m, 2h or 1d."
teleported: "<green>Teleported to <white>%player%</white>."

# --- how serious a finding is ------------------------------------------------
#  Shown next to every finding so that a number reads as a judgement rather than
#  as a licence. Confidence 85+ is critical, 70+ strong, 50+ worth a look.
severity:
  critical: "near certain"
  strong: "strong"
  worth-a-look: "worth a look"
  weak: "weak"

# --- readings ----------------------------------------------------------------
#  The word a menu or a text report shows next to a measurement. The key is the
#  token X-Warden stores with the finding and never changes; only how it reads
#  is yours. %verdict% in "other" is a token the shipped checks do not produce.
verdict:
  machine-like: "<dark_red>machine-like"
  unusual: "<red>unusual"
  borderline: "<gold>borderline"
  normal: "<green>normal"
  not-measured: "<dark_gray>not measured"
  other: "<gray>%verdict%"
#  The colour a reading's label takes, by the same token.
verdict-colour:
  machine-like: "<dark_red>"
  unusual: "<red>"
  borderline: "<gold>"
  normal: "<green>"
  not-measured: "<dark_gray>"
  other: "<gray>"
#  The overall mining score in words: 85 and above, 70, 50, and everything below.
composite-verdict:
  certain: "Almost certainly automated"
  likely: "Looks automated"
  watching: "Worth watching"
  person: "Looks like a person"
#  The line above the signals. %colour% and %symbol% come from the severity band
#  the score falls in, %verdict% from composite-verdict, %score% is 0 to 100.
composite-line: "%colour%%symbol% %verdict% <dark_gray>(%score%/100)"
#  How a signal's bar and label are coloured, by its score: 0.85 and above, 0.6,
#  0.35, everything below, and one that could not be measured.
signal-colour:
  strong: "<dark_red>"
  high: "<red>"
  mid: "<gold>"
  low: "<green>"
  unmeasured: "<dark_gray>"
#  What stands in for a name X-Warden never learned.
player-name-unknown: "unknown"

# --- alerts ------------------------------------------------------------------
#  Sent to anyone holding xprison.warden.alerts. Kept to four short lines,
#  because staff read this in a busy chat window.
alert-header: "%severity_colour%%severity_symbol% <white><bold>%player%</bold> <dark_gray>| <gray>%check% <dark_gray>(%severity%, %confidence%% sure) #%id%"
alert-bug-header: "<dark_red>⚑ <white><bold>Warden found a bug</bold> <dark_gray>| <gray>%check%"
alert-summary: "<dark_gray>  <gray>%summary%"
# %typical% is what ordinary players on this server produce on the same
# measurement. A reading without it is a number nobody can act on: "0.4%
# variation" means nothing, "0.4%, people are usually above 15%" does.
alert-reading: "<dark_gray>   • <gray>%label%: <white>%value% <dark_gray>- %verdict% <dark_gray>(people: %typical%)"
alert-fact: "<dark_gray>   • <gray>%label%: <white>%value%"
alert-more: "<dark_gray>   • <gray>and <white>%count%</white> more - open the report to see them all"
# The hover text carries no tags of its own on purpose. X-Prison's renderer ends a
# tag at the first '>' without regard for quotes, so a nested tag inside a quoted
# argument makes the whole line arrive as literal text.
alert-open: "<dark_gray>  <yellow><click:run_command:'/xwarden flag %id%'><hover:show_text:'Open the evidence for this finding'>[ Open this finding ]</hover></click> <dark_gray>| <yellow><click:run_command:'/xwarden report %player%'><hover:show_text:'Open the full report for %player%'>[ Whole player ]</hover></click>"
# Sent under the next alert that gets through, when alerts.throttle-seconds held
# some back. Without it a moderator cannot tell a player who stopped from a
# player the throttle is quietly swallowing.
alert-suppressed: "<dark_gray>   • <gray>and <white>%count%</white> more %module% finding(s) on %player% since"

frozen: "<red>You have been frozen by staff. Wait where you are."
# Shown instead when actions.freeze-minutes is set, so the player knows it ends by itself.
frozen-timed: "<red>You have been frozen for <white>%minutes%</white> minutes. Wait where you are."
unfrozen: "<green>You are free to move again."
# Shown when --apply is used before a preview of the same player and window.
rollback-preview-first: "<red>Preview it first: <white>/xwarden rollback %player% %minutes%m</white>, then repeat with <white>--apply</white>."
rollback-working: "<gray>Working out what <white>%player%</white> was paid..."
rollback-applied: "<green>Rollback applied to <white>%player%</white>. It is recorded in the ledger."
preset-write-failed: "<red>Could not write <white>%preset%</white> into warden.yml. Check the file is not read-only."
unknown-subcommand: "<red>There is no <white>%input%</white> command."
unknown-module: "<red>There is no module called <white>%module%</white>. Try: <white>%modules%</white>."
scan-is-server-wide: "<gray>A scan covers everybody, so <white>%input%</white> was ignored."
verify-nothing-pending: "<gray>Nothing is waiting on a code from you right now."
# What Warden did about a finding, in words rather than as the internal name.
action:
  log: "recorded it only"
  alert: "told staff"
  command: "ran the configured commands"
  punish: "applied a punishment preset"
  freeze: "froze them"
  kick: "removed them"
  ban: "banned them"

# --- punishments ---------------------------------------------------------------
# The presets, their ladders and the command templates live in
# warden-punishments.yml. These are the lines staff see around them.
punish-type:
  ban: "ban"
  ip-ban: "IP ban"
  mute: "mute"
  ip-mute: "IP mute"
  warn: "warning"
  kick: "kick"
usage-punish: "<gray>Usage: <white>/xwarden punish <player> <preset> [reason]</white>. Presets: <white>%presets%</white>. Or open <white>/xwarden report <player></white> and press Punish."
usage-unpunish: "<gray>Usage: <white>/xwarden unpunish <id> [reason]</white>. The id is in <white>/xwarden history <player></white>."
usage-history: "<gray>Usage: <white>/xwarden history <player></white>."
usage-note: "<gray>Usage: <white>/xwarden note <player> <text></white>."
punish-disabled: "<red>Punishments are switched off in warden-punishments.yml."
punish-unknown-preset: "<red>There is no preset called <white>%preset%</white>. Presets: <white>%presets%</white>."
punish-needs-online: "<red>That step needs <white>%player%</white>'s address, and they are offline. It applies the next time they are on."
punish-vetoed: "<red>Another plugin refused that punishment."
punish-failed: "<red>The punishment could not be recorded, so nothing was applied. The console says why."
punish-applied: "<green>Applied a <white>%punishment%</white> to <white>%player%</white> <dark_gray>(#%id%, %preset% step %step%)<green>."
punish-applied-broadcast: "<gold>%staff% <gray>gave <white>%player%</white> a <white>%punishment%</white> <dark_gray>- <gray>%reason% <dark_gray>(#%id%)"
punish-lifted: "<green>Lifted #%id%."
punish-lifted-broadcast: "<gold>%staff% <gray>lifted <white>%player%</white>'s <white>%punishment%</white> <dark_gray>(#%id%)"
punish-lift-failed: "<red>#%id% could not be lifted: it does not exist, was lifted already, or is not the kind that can be."
punish-no-presets: "<red>warden-punishments.yml defines no presets."
punish-menu-step: "<gray>Next step: <white>%next%</white> <dark_gray>(applied %prior% times before)"
punish-menu-ladder-line: "<dark_gray>  %marker% <gray>%step%"
punish-ladder-current: "<yellow>>"
punish-ladder-other: "<dark_gray>-"
note-added: "<green>Note added on <white>%player%</white>."
history-header: "<red>Punishments <dark_gray>| <white>%player%"
history-line: "<dark_gray>#%id% <white>%punishment% <dark_gray>- <gray>%reason% <dark_gray>by %staff%, %when% %state%"
history-state-active: "<red>(active)"
history-state-lifted: "<dark_gray>(lifted by %by%)"
history-state-expired: "<dark_gray>(expired)"
history-state-done: ""
history-none: "<gray>No punishments on record."
history-notes-header: "<gold>Notes"
history-note-line: "<dark_gray>- <gray>%note% <dark_gray>(%staff%, %when%)"
history-notes-none: "<gray>No staff notes."
history-menu-lift: "<yellow>Click once to check, again to lift it."

# --- quarantine ----------------------------------------------------------------
quarantine-taken: "<red>X-Warden took <white>%item%</white> out of your inventory <dark_gray>(%reason%, #%id%)<red>. Staff can return it if it was yours."
quarantine-restored-player: "<green>Staff returned <white>%item%</white> to you <dark_gray>(#%id%)<green>."
usage-quarantine: "<gray>Usage: <white>/xwarden quarantine [player]</white> lists what was taken; <white>/xwarden quarantine restore <id></white> hands it back."
quarantine-header: "<red>Quarantine <dark_gray>| <white>%player%"
quarantine-anybody: "everybody, newest first"
quarantine-line: "<dark_gray>#%id% <white>%item% <dark_gray>- <gray>%reason%, %where% <dark_gray>%when% %state%"
quarantine-state-restored: "<dark_gray>(restored by %by%)"
quarantine-state-held: "<red>(held)"
quarantine-none: "<gray>Nothing in quarantine."
quarantine-restored: "<green>#%id% handed back."
quarantine-restore-not-found: "<red>There is no quarantined item #%id%."
quarantine-restore-already: "<red>#%id% was already handed back."
quarantine-restore-offline: "<red>The player #%id% was taken from is offline. Try again when they are on - there is no offline inventory to put it in."
quarantine-restore-unreadable: "<red>#%id% could not be read back into an item. It stays in quarantine; the console has the stored copy."
usage-unstamp: "<gray>Hold the item and run <white>/xwarden unstamp</white>."
unstamp-done: "<green>Removed X-Warden's identity from the item in your hand. Save the kit, shop entry or crate reward again now."
unstamp-nothing: "<gray>The item in your hand carries no identity of X-Warden's."
usage-template: "<gray>Usage: <white>/xwarden template list</white> shows identities waiting for a verdict and confirmed templates; <white>/xwarden template confirm|reject|forget <uid></white> gives one or takes it back."
template-header: "<red>Templates <dark_gray>| <white>waiting for a verdict, then confirmed"
template-line: "%state% <white>%uid% <dark_gray>- <gray>%class%, last with %holder%, %where% <dark_gray>%when%"
template-state-waiting: "<yellow>(waiting)"
template-state-confirmed: "<green>(template)"
template-nobody: "nobody"
template-none: "<gray>Nothing is waiting for a verdict and no template is on record."
template-confirmed: "<green>%uid% is a template. Its findings are withdrawn, every copy taken for it is being handed back, and it is ignored from now on. Hold the template, run /xwarden unstamp, then save it again."
template-rejected: "<green>%uid% is treated as a duplicate again."
template-forgotten: "<green>%uid% is no longer a template. It is tracked again from its next sighting."
template-not-suspected: "<red>%uid% is not waiting for a verdict, and X-Warden holds no finding of its own about it."
template-not-a-template: "<red>%uid% is not a template."

# --- vulnerabilities -----------------------------------------------------------
vulns-header: "<red>Known vulnerabilities <dark_gray>| <white>%count% match"
vulns-line: "<dark_gray>- <white>%plugin% %version% <dark_gray>- <gray>%title% <dark_gray>(%severity%%fixed%)"
vulns-fixed-in: ", fixed in %version%"
vulns-none: "<green>No installed plugin matches a known vulnerability <dark_gray>(%entries% entries checked)<green>."
vulns-empty-list: "<gray>vulnerabilities.yml has no entries yet. Add the plugin versions you know had a dupe."
status-vulnerable: "%plugin% %version% has a known exploit: %title%. See /xwarden vulns."

# --- other anticheats -----------------------------------------------------------
usage-sus: "<gray>Usage: <white>/xwarden sus <player></white> - what other anticheats have flagged them for."
sus-header: "<red>Other anticheats on <white>%player%"
sus-line: "<dark_gray>#%id% <white>%check% <dark_gray>- <gray>%summary% <dark_gray>%when%"
sus-none: "<gray>Nothing from other anticheats. They are listened to through anticheats.yml."

# --- the multiplier audit breakdown -------------------------------------------
# The stages a payout passes through, in the order they are applied.
audit:
  base: "Base amount"
  low-band: "After enchant rewards"
  high-band: "After skins, quality and multipliers"
  effective: "Multipliers module reports"
  residual: "Unexplained residual"
  total: "Total factor"
  credited: "Credited"
  not-measured: "not measured"

# --- rollback wording ---------------------------------------------------------
# Everything the rollback preview and the applied rollback say about themselves.
rollback:
  note-skipped-earlier: "Skipped an earlier rollback entry of %amount% %currency%."
  note-from-memory: "%minutes% minutes of mining income came from memory and are exact."
  note-from-hourly: "The window reaches back before %count% hourly summaries, so that part is accurate to the hour, not to the payout. Mining income from before the last restart is only present if persist-hourly-income was on."
  note-balances-only: "This reverses balances only. Anything already bought with the money stays bought."
  outcome-no-economy: "This economy cannot be adjusted from here; nothing was changed."
  outcome-removed: "Removed %amount% %currency%."
  outcome-returned: "Returned %amount% %currency%."
  outcome-remove-failed: "Could not remove %amount% %currency%."
  outcome-return-failed: "Could not return %amount% %currency%."
  outcome-nothing: "Nothing to reverse in that window."

# Sent to staff after a scheduled sweep. See integrity.scan.announce in warden.yml.
scan-announce-clean: "<dark_gray>[<gray>sweep<dark_gray>] <gray>%items% tracked items, nothing duplicated."
scan-announce-found: "<red>[sweep] <white>%duplicates%</white> duplicated item(s) across <white>%copies%</white> places. <yellow>/xwarden flags integrity"

# --- calibrate ---------------------------------------------------------------
calibrate-started: "<green>Measuring your players for the next <white>%until%</white>. Check in with <white>/xwarden calibrate</white>."
calibrate-stopped: "<gray>Calibration stopped. Nothing was changed."
calibrate-idle: "<gray>Not calibrating. Start with <white>/xwarden calibrate start 1d</white> and let people mine normally."
calibrate-header: "<gray>Calibration: <white>%players%</white> players so far, <white>%remaining%</white> to go."
calibrate-line: "<gray>  %baseline%<dark_gray>: <white>%current%</white> <dark_gray>-> <white>%suggested%</white> <dark_gray>(%samples% readings) %verdict%"
calibrate-not-enough: "<gray>Not enough yet. Needs at least <white>%players%</white> different players before it will suggest anything."
calibrate-verdict-changed: "<yellow>worth changing"
calibrate-verdict-close: "<green>close enough"
calibrate-apply-hint: "<gray>Happy with those? <white>/xwarden calibrate apply</white> writes them into warden.yml."
calibrate-applied: "<green>Wrote <white>%count%</white> baselines and reloaded. Watch your scores for a day."
calibrate-write-failed: "<red>Could not write the baselines into warden.yml. Check the file is not read-only."
usage-unfreeze: "<gray>Usage: <white>/xwarden unfreeze <player>"
unfreeze-done: "<green>Released the freeze on <white>%player%</white>."
unfreeze-not-frozen: "<gray><white>%player%</white> is not frozen."
# Sent to staff holding the alerts permission when they log in, so findings raised
# while nobody was online are not left sitting in a list nobody opens. Set it to ""
# to switch the notice off.
staff-join-summary: "<gray>Warden has <white>%open%</white> finding(s) waiting<gray>, <white>%recent%</white> from the last day. <yellow><click:run_command:'/xwarden flags'><hover:show_text:'Open the flag list'>[ Open the list ]</hover></click>"
# The words on the inbox filter buttons.
# /xwarden status - what Warden can see on this server right now. This is the
# first thing to read when something looks like it is not working.
# The flag list and the player report as text, for the console and for anybody who
# wants a block they can paste into Discord. Players get the menus instead unless
# they ask for --text.
flags-text-header: "<red>Open findings <dark_gray>(%filter%)<gray>: <white>%count%"
flags-text-line: "%severity_colour%%severity_symbol% <dark_gray>#%id% <white>%player% <dark_gray>| <gray>%check% <dark_gray>| <gray>%confidence%% <dark_gray>| %time%"
# The sentence saying what actually happened. Set it to "" to get the one-line
# list back. Without it the console and Discord form names a check id and never
# says what it found.
flags-text-summary: "<dark_gray>     <gray>%summary%"
flags-text-none: "<gray>Nothing is flagged under that filter."
flags-text-footer: "<dark_gray>Showing %shown% of %count%. <white>/xwarden resolve <id></white> marks one handled."
report-text-header: "<red>Warden on <white>%player% <dark_gray>(%uuid%)"
report-text-line: "<dark_gray> - <gray>%label%<dark_gray>: <white>%value%"
report-text-footer: "<dark_gray>Open <white>/xwarden report %player%</white> in game for the full screen."
# The rows of the text report, and how the mining score reads on it.
report-text:
  automation: "Automation"
  level: "Level, %module%"
  findings: "Findings"
  findings-value: "%recorded% recorded, %open% open"
  links: "Linked accounts"
  frozen: "Frozen"
  frozen-yes: "yes"
  frozen-no: "no"
  # %score% %verdict% %samples%
  score: "%score%/100 - %verdict% (%samples% blocks)"
  score-not-measured: "not measured"
  # The last recorded score once they have logged out: %score% %ago%
  score-recorded: "%score%, last seen %ago%"
  score-last-flagged: "last flagged %ago%"
# The inbox title's filter: %player% %module%
inbox-filter-all: "all"
inbox-filter-player: "%player% - %module%"
# /xwarden export - the whole case on one player, as a file in plugins/X-Warden/reports/.
usage-export: "<gray>Usage: <white>/xwarden export <player> [days]</white>. Counted in DAYS here, not minutes: <white>7</white> and <white>7d</white> both mean a week. Thirty days if you do not say."
export-working: "<gray>Writing the case file on <white>%player%</white>..."
export-done: "<green>Wrote <white>%file%</white> - <white>%player%</white> over the last <white>%days%</white> days. <dark_gray>plugins/X-Warden/reports/"
export-failed: "<red>Could not write the case file for <white>%player%</white>. The console says why."
status-header: "<dark_red><bold>X-WARDEN <dark_gray>| <gray>status"
status-line: "<dark_gray> - <gray>%label%<dark_gray>: <white>%value%"
status-warn: "<dark_gray> - <red>%text%"

# /xwarden addons - what is running alongside Warden in plugins/X-Warden/addons/.
addons-header: "<gray>Addons: <white>%count%"
addons-line: "<dark_gray> - <white>%addon% <dark_gray>v<gray>%version% <dark_gray>by <gray>%author% <dark_gray>| %state%"
addons-none: "<gray>No addons are installed. Drop a jar into <white>plugins/X-Warden/addons/</white> and restart."
addon-state-running: "<green>running"
addon-state-stopped: "<red>stopped"
addon-enabled: "<green>Started <white>%addon%</white>."
addon-disabled: "<gray>Stopped <white>%addon%</white>."
addon-loaded: "<green>Loaded <white>%addon%</white>."
addon-load-failed: "<red>Could not load <white>%addon%</white>. Check the console for the reason."
# Unload lets go of the jar, which stop does not: a stopped addon still holds the file open, so
# replacing it and starting it again runs the code it started with. Unload, replace the jar, load.
addon-unloaded: "<gray>Unloaded <white>%addon%</white>. Its jar can be replaced now, then loaded with <white>/xwarden addons load <file></white>."
addon-unload-failed: "<red>Could not unload <white>%addon%</white>. It may not be installed, or another addon may depend on it - the console says which."
addon-unchanged: "<gray>Nothing to do - <white>%addon%</white> is already in that state, or is not installed."
addon-usage: "<red>Try <white>/xwarden addons</white>, or <white>/xwarden addons enable|disable|unload <name></white>, or <white>/xwarden addons load <file></white>."
status-footer: "<dark_gray>Run <white>/xwarden help</white> for what you can ask it."
status-database-xprison: "X-Prison's"
status-database-own: "its own (%type%)"
status-economy-none: "none - economy checks are off"
status:
  platform: "Platform"
  database: "Database"
  economy: "Economy"
  missing: "It cannot provide"
  modules: "Modules running"
  preset: "Preset"
  flags: "Open findings"
  alerts: "Staff online hearing alerts"
  bypass: "You are exempt from checks"
  sweep: "Last duplicate sweep"
  ledger-queue: "Ledger rows waiting"
  income-window: "Income window entries"
  calibration: "Calibration"
  never: "never run"
  none: "none"
  module-off: "module is off"
  running: "running"
  idle: "not running"
# Each of these means somebody will report Warden as broken. Say so first.
status-nobody-hears: "Nobody online holds the alerts permission, so findings reach no one in chat."
status-you-are-bypassed: "You hold xwarden.bypass, so nothing you do is ever reported."
status-webhook-bad-url: "The Discord webhook is on but its url is not https, so nothing is sent."
# /xwarden webhook [player] - posts a sample finding to Discord so the embed can be
# seen without waiting for a real one. It skips the filters and the throttle.
usage-webhook: "<gray>Usage: <white>/xwarden webhook <player></white>. Posts a sample finding about that player to Discord."
webhook-off: "<red>The Discord webhook is off. Set <white>webhook.enabled</white> and <white>webhook.url</white> in warden.yml."
webhook-bad-url: "<red>The Discord webhook is on but <white>webhook.url</white> is not an https address, so nothing can be sent."
webhook-sending: "<gray>Posting a sample finding about <white>%player%</white> to Discord..."
webhook-sent: "<green>Discord accepted it <dark_gray>(HTTP %status%)<green>. Have a look at the channel."
webhook-refused: "<red>Discord refused it <dark_gray>(HTTP %status%)<red>. A 400 means it did not like the embed - check the urls under <white>webhook.embed</white>. A 404 means the webhook was deleted."
webhook-unreachable: "<red>Could not reach Discord. The console says why."
# What the sample finding says. Written so nobody mistakes it for a real one.
webhook-sample:
  summary: "A sample finding posted by /xwarden webhook. Nothing was detected - this is what a real one looks like."
  reading-label: "Break interval"
  reading-value: "0.4% variation"
  reading-typical: "above 15%"
status-nothing-to-fingerprint: "Duplicate detection has nothing to watch - name materials under integrity.fingerprint."
# On an inbox row. The checks that report again while somebody is still doing it
# raise a finding every analysis window, so one macro miner is hundreds of rows.
# They are shown as one row carrying the count instead.
flag-repeat-many: "<red>x%count% <dark_gray>- first seen %first%, still happening (%last%)"
flag-repeat-once: "<dark_gray>Seen once, %last%"
# On the filter button, when there are more groups than the inbox will read.
flags-truncated: "<red>Showing the worst %shown% of %count%"
flags-not-truncated: "<dark_gray>Showing all %count%"
showing-open: "open only"
showing-all: "open and resolved"
sort:
  severity: "worst first"
  newest: "newest first"
  player: "by player"
alerts-on: "<green>Warden alerts are on for you again."
alerts-off: "<gray>Warden alerts are off for you until you log out or turn them back on. <dark_gray>Findings are still recorded."
usage-alerts: "<gray>Usage: <white>/xwarden alerts [on|off]"
watch-header: "<red>Being watched right now:"
watch-line: "<gray>- <white>%player%"
watch-none: "<gray>Nobody is being watched. <dark_gray>/xwarden watch <player> starts one."
watch-footer: "<dark_gray>Watching ends when they log out."
usage-freeze: "<gray>Usage: <white>/xwarden freeze <player> [duration]</white>. Without a duration it uses actions.freeze-minutes."
freeze-done: "<green>Froze <white>%player%</white> for <white>%duration%</white>."
freeze-done-open-ended: "<green>Froze <white>%player%</white> until somebody releases them."
freeze-already: "<gray><white>%player%</white> is already frozen. <dark_gray>%remaining% left."
frozen-header: "<red>Frozen right now:"
frozen-line: "<gray>- <white>%player% <dark_gray>(%remaining%)"
frozen-none: "<gray>Nobody is frozen."
# How long is left on a freeze that only staff can lift.
frozen-open-ended: "until released"
frozen-footer: "<dark_gray>A freeze also ends when they quit."
# The freeze button on the evidence and report screens.
freeze-button-freeze: "Freeze"
freeze-button-release: "Release"
freeze-state-frozen: "Frozen right now <dark_gray>- %remaining% left"
freeze-state-free: "Not frozen"
freeze-state-offline: "Offline, so there is nothing to freeze"
# The two-click confirm on "mark everything handled".
resolve-all-confirm: "<gray>That will mark <white>%open%</white> open finding(s) on <white>%player%</white> as handled. <yellow>Click again to confirm."
resolve-all-done: "<green>Marked <white>%count%</white> finding(s) on <white>%player%</white> as handled."
resolve-all-none: "<gray><white>%player%</white> has nothing open to handle."
usage-resolve-all: "<gray>Usage: <white>/xwarden resolve <player> all"
kick-reason: "<red>Removed by X-Warden<newline><gray>Check: <white>%check%"
ban-reason: "<red>Banned by X-Warden<newline><gray>Check: <white>%check%"

# --- verification challenge --------------------------------------------------
challenge-issued: "<yellow>Quick check: type <white>/xwarden verify %code%</white> within <white>%seconds%</white> seconds to carry on mining."
challenge-passed: "<green>Thanks. Carry on."
challenge-wrong: "<red>That code does not match. Look again."

# --- watch -------------------------------------------------------------------
watch-on: "<green>Now watching <white>%player%</white>. Every payout of theirs is audited in full."
watch-off: "<gray>No longer watching <white>%player%</white>."

# --- audit -------------------------------------------------------------------
audit-header: "<gold>Multiplier chain for <white>%player%</white> <dark_gray>(<white>%currency%</white>)"
audit-line: "<dark_gray> - <gray>%label%: <white>%value%"
audit-footer: "<dark_gray>The skins, quality and multipliers stages share an event priority in the core, so they are measured together and cannot be told apart."
audit-unavailable: "<gray>Payouts cannot be measured through <white>%economy%</white>. Install X-Prison for full multiplier auditing."
audit-pending: "<gray>Nothing measured for <white>%player%</white> yet. Their next payout will be, so run this again once they have mined."

# --- scan --------------------------------------------------------------------
scan-started: "<gray>Scanning every inventory and registered container..."
scan-finished: "<green>Scan complete. <white>%items%</white> tracked items, <white>%duplicates%</white> duplicated across <white>%copies%</white> places."

# --- violation levels --------------------------------------------------------
vl-header: "<gold>Violation levels for <white>%player%</white>"
vl-line: "<dark_gray> - <gray>%module%: <white>%vl%"
# Clearing a level cannot be undone, so the button asks first.
vl-reset-confirm: "<gray>That will clear every violation level on <white>%player%</white>, so old findings stop counting towards the next one. <yellow>Click again to confirm."
vl-reset: "<green>Cleared every violation level for <white>%player%</white>."
# On a button that is waiting for its second click.
confirm-armed: "<yellow>Click again to confirm"
confirm-ready: "<yellow>Click to do it"

# --- resolving findings ------------------------------------------------------
flag-resolved: "<green>Flag <white>#%id%</white> on <white>%player%</white> marked as handled."
flag-already-resolved: "<gray>Flag <white>#%id%</white> was already handled by somebody else."
# One inbox row can stand for many repeats of the same check, and resolving it handles all of them.
flag-group-resolved: "<green>Marked <white>%count%</white> <white>%check%</white> finding(s) on <white>%player%</white> as handled."
flag-not-found: "<red>There is no flag with id <white>%id%</white>."
usage-resolve: "<gray>Usage: <white>/xwarden resolve <id></white>, or <white>/xwarden resolve <player> all</white>. The id is on the finding in <white>/xwarden flags</white>."

# --- linked accounts ---------------------------------------------------------
links-header: "<gold>Accounts possibly linked to <white>%player%</white>"
links-line: "<dark_gray> - <white>%player% <dark_gray>(<white>%confidence%%</white>) <gray>%signals%"
links-footer: "<yellow>This is for a person to judge. Warden never acts on it."
links-none: "<gray>Nothing linked to <white>%player%</white> above the confidence floor."

# --- rollback ----------------------------------------------------------------
rollback-preview: "<gold>Rollback preview for <white>%player%</white>, last <white>%minutes%</white> minutes. <gray>Nothing has been changed."
rollback-applying: "<red>Applying rollback for <white>%player%</white>, last <white>%minutes%</white> minutes."
rollback-line: "<dark_gray> - <gray>%direction% <white>%amount% %currency%"
rollback-counts: "<dark_gray> - <gray>from <white>%rows%</white> transactions and <white>%buckets%</white> mining summaries"
rollback-note: "<dark_gray> ! <gray>%note%"
rollback-dry-run: "<yellow>Add <white>--apply</white> to actually make these changes."
rollback-nothing: "<gray>Nothing to reverse in that window."
rollback-disabled: "<red>Rollback is switched off in warden.yml."
rollback-too-long: "<red>That window is longer than the configured maximum of <white>%max%</white> minutes."

# --- presets -----------------------------------------------------------------
preset-current: "<gray>Running the <white>%preset%</white> preset. Available: <white>%presets%</white>."
preset-changed: "<green>Switched to the <white>%preset%</white> preset and reloaded."
preset-unknown: "<red>There is no preset called <white>%preset%</white>. Available: <white>%presets%</white>."

# --- usage -------------------------------------------------------------------
usage-report: "<red>Usage: <white>/xwarden report [player]"
usage-audit: "<red>Usage: <white>/xwarden audit [player]"
usage-rollback: "<red>Usage: <white>/xwarden rollback [player] [duration] [--apply]"
usage-vl: "<red>Usage: <white>/xwarden vl [player] [reset]"
usage-flag: "<red>Usage: <white>/xwarden flag <id></white>. The id is the number on the alert and on the inbox row."
usage-verify: "<red>Usage: <white>/xwarden verify [code]"

help:
  - "<dark_gray><strikethrough>                                        "
  - "<red><bold>X-WARDEN <gray>- what you can ask it"
  - "<gray>/xwarden <dark_gray>- <white>the hub menu"
  - "<gray>/xwarden flags [module] [--text] <dark_gray>- <white>everything flagged, worst first"
  - "<gray>/xwarden flag <id> <dark_gray>- <white>open one finding and what to do about it"
  - "<gray>/xwarden report <player> [--text] <dark_gray>- <white>one screen on one player"
  - "<gray>/xwarden watch [player] <dark_gray>- <white>audit every payout of theirs, live"
  - "<gray>/xwarden audit <player> <dark_gray>- <white>where their last payout came from"
  - "<gray>/xwarden scan <dark_gray>- <white>sweep every inventory for duplicates now"
  - "<gray>/xwarden rollback <player> <time> [--apply] <dark_gray>- <white>preview a balance reversal, then commit it"
  - "<gray>/xwarden links [player] <dark_gray>- <white>accounts that look related"
  - "<gray>/xwarden vl <player> [reset] <dark_gray>- <white>violation levels"
  - "<gray>/xwarden freeze <player> [duration] <dark_gray>- <white>hold a player still while you walk over"
  - "<gray>/xwarden unfreeze <player> <dark_gray>- <white>let a frozen player go"
  - "<gray>/xwarden frozen <dark_gray>- <white>who is frozen right now"
  - "<gray>/xwarden resolve <id|player all> <dark_gray>- <white>mark findings as handled"
  - "<gray>/xwarden calibrate [start|status|apply|stop] <dark_gray>- <white>measure your own players"
  - "<gray>/xwarden preset [name] <dark_gray>- <white>switch preset and reload"
  - "<gray>/xwarden alerts [on|off] <dark_gray>- <white>quieten your own alerts"
  - "<gray>/xwarden status <dark_gray>- <white>what Warden can see on this server"
  - "<gray>/xwarden webhook [player] <dark_gray>- <white>post a sample finding to Discord"
  - "<gray>/xwarden punish <player> <preset> [reason] <dark_gray>- <white>apply a punishment preset"
  - "<gray>/xwarden unpunish <id> [reason] <dark_gray>- <white>lift a punishment early"
  - "<gray>/xwarden history <player> <dark_gray>- <white>punishments and staff notes"
  - "<gray>/xwarden note <player> <text> <dark_gray>- <white>write a staff note"
  - "<gray>/xwarden quarantine [player|restore <id>] <dark_gray>- <white>items taken out of play"
  - "<gray>/xwarden unstamp <dark_gray>- <white>strip Warden's identity off a template in your hand"
  - "<gray>/xwarden template [list|confirm|reject|forget <uid>] <dark_gray>- <white>identities that look like a kit template"
  - "<gray>/xwarden vulns <dark_gray>- <white>installed plugins with known exploits"
  - "<gray>/xwarden sus <player> <dark_gray>- <white>what other anticheats flagged them for"
  - "<gray>/xwarden addons <dark_gray>- <white>what is running alongside Warden"
  - "<gray>/xwarden export <player> [days] <dark_gray>- <white>write the whole case to a file"
  - "<gray>/xwarden reload <dark_gray>- <white>reload the configuration"
  - "<gray>/xwarden verify <code> <dark_gray>- <white>answer a verification prompt"
  - "<gray>/xwarden help [page] <dark_gray>- <white>this list, a page at a time"
  - "<dark_gray>Only the commands your rank can run are listed."
  - "<dark_gray><strikethrough>                                        "

# The help list is shown a page at a time (/xwarden help, /xwarden help 2, ...).
# These footer lines carry the page number. %page% %pages% %next%
help-page-more: "<dark_gray>Page <white>%page%<dark_gray>/<white>%pages%<dark_gray> - <yellow>/xwarden help %next%<dark_gray> for more"
help-page-last: "<dark_gray>Page <white>%page%<dark_gray>/<white>%pages%<dark_gray> - that is everything"

# =============================================================================
#  WHAT TO DO
# =============================================================================
#  Shown on the evidence screen under each finding. Written for a moderator who
#  has never heard of a coefficient of variation.
#
#  These deliberately never say "ban them". A statistical check is not entitled
#  to an opinion on somebody's account, and a line that says otherwise is the
#  line a refund request will quote back at you. If you want yours to be more
#  decisive, that is your call to make here.
# =============================================================================

guidance:
  overstacked-item:
    - "<gray>A stack larger than the game allows. If a plugin of yours hands these out on purpose, name the material under overstack.ignore-materials."
    - "<gray>Otherwise ask where it came from. The game itself never makes one."
  contraband-item:
    - "<gray>An operator-only item in ordinary hands. If it was taken it is in /xwarden quarantine."
    - "<gray>Ask how they got it. A staff account testing in survival should hold xwarden.bypass.integrity."
  container-relog:
    - "<gray>Repeated relogs with a container open. Look at the gaps between the quits in the readings."
    - "<gray>Then open /xwarden report and look for a duplicate finding on the same player - the two together are the dupe."
  carry-review:
    - "<gray>A pile of value out of proportion to time online. Statistics, not proof."
    - "<gray>Ask where it came from before anything else; a gift or a sale explains most of these."
  cheat-client:
    - "<gray>The client answered for itself. Read the Probe line: that key or text exists only in the named client."
    - "<gray>A brand or channel match without a probe hit is weaker - check client-signatures.yml before acting."
  modded-client:
    - "<gray>A modded client with nothing cheat-specific. Recorded so you know; most are performance mods."

  default:
    - "<yellow><bold>What to do"
    - "<gray>Read the measurements above before acting."
    - "<gray>Warden reports; the decision is yours."

  # --- automation ---
  composite-score:
    - "<yellow><bold>What to do"
    - "<gray>Watch them for five minutes before acting."
    - "<gray>Speak to them. If the camera reading jumps"
    - "<gray>the moment you do, it was a person who was"
    - "<gray>concentrating, not a macro."
    - ""
    - "<gray>A hardware clicker cannot be proven from"
    - "<gray>timing alone. The readings that matter are"
    - "<gray>camera movement and unbroken session."

  challenge-failed:
    - "<yellow><bold>What to do"
    - "<gray>They did not answer a prompt while mining."
    - "<gray>Somebody who walked away fails this exactly"
    - "<gray>like a macro does, so check whether they had"
    - "<gray>chat hidden before you read anything into it."

  break-speed:
    - "<yellow><bold>What to do"
    - "<gray>They asked the server for more swings than it"
    - "<gray>can hand out. Area enchants are not counted"
    - "<gray>here, so a good pickaxe does not cause this."
    - ""
    - "<gray>Check your TPS first: a server catching up"
    - "<gray>after a lag spike delivers breaks in bursts."

  interval-variance:
    - "<yellow><bold>What to do"
    - "<gray>The gap between their breaks barely changes."
    - "<gray>This flagged on its own, without the other"
    - "<gray>signals agreeing, so read them before acting."
    - ""
    - "<gray>A very stable connection on one uniform block"
    - "<gray>type varies less than most. If the camera and"
    - "<gray>movement rows look human, this is a person."

  periodicity:
    - "<yellow><bold>What to do"
    - "<gray>Their timing repeats on a fixed cycle. This is"
    - "<gray>the macro that randomises inside a loop - the"
    - "<gray>loop is what gives it away, not the jitter."
    - ""
    - "<gray>A mine resetting on a timer gives everybody in"
    - "<gray>it the same cycle. Check whether other players"
    - "<gray>show the same length before acting on one."

  # --- integrity ---
  duplicate-item:
    - "<yellow><bold>What to do"
    - "<gray>This one is proof, not a guess. The same item"
    - "<gray>cannot exist in two places by playing normally."
    - ""
    - "<gray>Remove one copy, then find out how they did it"
    - "<gray>- the method almost certainly still works."
    - "<gray>Check the locations listed above first."

  circulation-anomaly:
    - "<yellow><bold>What to do"
    - "<gray>More of this item exists than last sweep found."
    - ""
    - "<gray>Warden cannot see your give commands, crates"
    - "<gray>or kits, so those look identical to a duplicate."
    - "<gray>Rule those out before treating it as one."

  # --- economy ---
  invariant-guard:
    - "<yellow><bold>What to do"
    - "<gray>This is a defect, not a player."
    - "<gray>Something handed the economy a number it"
    - "<gray>cannot use, and Warden refused it."
    - ""
    - "<gray>Send this line to the author of whichever"
    - "<gray>plugin the cause points at."

  vanished-payout:
    - "<yellow><bold>What to do"
    - "<gray>A player earned money and received nothing."
    - "<gray>Something converted the amount through a"
    - "<gray>double and lost it on the way."
    - ""
    - "<gray>This is a defect. Nobody is cheating, and"
    - "<gray>somebody is quietly losing income."

  multiplier-mismatch:
    - "<yellow><bold>What to do"
    - "<gray>One payout was multiplied further than your"
    - "<gray>configured ceiling allows."
    - ""
    - "<gray>Run <white>/xwarden audit %player%</white> first - it shows"
    - "<gray>which stage produced the number. If it is a"
    - "<gray>legitimate stack of everything you sell, raise"
    - "<gray>the ceiling in warden.yml instead."

  income-per-block:
    - "<yellow><bold>What to do"
    - "<gray>Each block paid them far more than the same"
    - "<gray>block pays everyone else right now."
    - ""
    - "<gray>Check which mine they are in first. The only"
    - "<gray>player in a high tier mine looks exactly"
    - "<gray>like this and is doing nothing wrong."

  balance-velocity:
    - "<yellow><bold>What to do"
    - "<gray>They earned far faster than anyone else in"
    - "<gray>the last fifteen minutes."
    - ""
    - "<gray>Open their recent transactions. A single"
    - "<gray>large sale or an incoming payment explains"
    - "<gray>most of these."

  circular-payment:
    - "<yellow><bold>What to do"
    - "<gray>Money went round in a circle and came back."
    - ""
    - "<gray>That is either laundering or an alt farm"
    - "<gray>consolidating - but friends trading back and"
    - "<gray>forth produce the same shape. Check whether"
    - "<gray>the accounts are linked before deciding."

  lifetime-spike:
    - "<yellow><bold>What to do"
    - "<gray>They earned more in one window than in their"
    - "<gray>entire recorded history before it."
    - ""
    - "<gray>Every new player looks like this, and so does"
    - "<gray>everyone during your first days with Warden"
    - "<gray>installed. Check how long it has been running."

  # --- network ---
  linked-accounts:
    - "<yellow><bold>What to do"
    - "<gray>These accounts look related."
    - ""
    - "<gray>Warden will never act on this, and neither"
    - "<gray>should you on its own. Siblings share a house."
    - "<gray>Use it to decide where to look, not what to do."
```
