```yaml
# =============================================================================
#  X-Warden - plugin vulnerabilities
# =============================================================================
#
#  Plugin versions with a known item-duplication or money exploit. On every
#  start, on /xwarden reload and on /xwarden vulns, Warden compares the plugins
#  this server runs against the entries below and names every match in the
#  console, in /xwarden status, to staff as they join, and on the Discord
#  webhook once per start.
#
#  Warden ships a copy of this file inside the jar and reads both: an entry in
#  this file with the same id as a bundled one replaces it, so you can correct
#  or silence a bundled entry here without editing the jar. Delete an entry
#  from this file and the bundled one is back on the next start; set its
#  affected range to "" here to silence it for good.
#
#  EVERY ENTRY NEEDS A SOURCE. A claim about somebody else's plugin has to
#  point at a changelog, an advisory, or a bug report anybody can read. An
#  entry without one is skipped, and says so in the console.
#
#  FORMAT
#
#  entries:
#    <id>:
#      plugin:    the name exactly as the plugin's plugin.yml spells it
#      affected:  a version range. Clauses joined by commas must all hold;
#                 alternatives are separated by "|":
#                   ">=2.19, <2.20.1"      every 2.19.x and 2.20.0
#                   "<=1.4"                anything up to 1.4
#                   "1.7.3"                exactly that version
#                   ">=3.0, <3.2 | 3.4.1"  two separate windows
#                 A snapshot, beta or build orders below the release it
#                 leads to, so "<2.20.1" includes 2.20.1-SNAPSHOT.
#      fixed-in:  the first version without it, shown to staff (optional)
#      title:     one line saying what the exploit does
#      severity:  critical | high | medium
#      source:    the link the claim rests on (required)
#      notes:     anything else staff should know (optional)
#
#  An entry whose affected range still says TODO is ignored, so the template
#  below is harmless until you fill it in.
#
# =============================================================================

entries: {}

# --- Your own plugins ----------------------------------------------------------
#
# X-Prison and its addons: fill these in for the versions you know had a dupe
# or a money exploit, and remove the TODO so Warden reads them.
#
#  x-prison-example:
#    plugin: "X-Prison"
#    affected: "TODO"
#    fixed-in: ""
#    title: "Describe the exploit here"
#    severity: high
#    source: "https://github.com/Drawethree/X-Prison/wiki/Changelog"
#    notes: ""
#
# --- Worked example -----------------------------------------------------------
#
#  some-vaults-plugin-relog-dupe:
#    plugin: "SomeVaults"
#    affected: ">=4.0, <4.3.2"
#    fixed-in: "4.3.2"
#    title: "Items removed from a vault right before a restart are saved in both places"
#    severity: critical
#    source: "https://example.invalid/somevaults/releases/4.3.2"
#    notes: "Update. Until then, restart only after a /vaults save-all."
```
