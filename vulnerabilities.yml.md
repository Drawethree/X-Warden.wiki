```yaml
# =============================================================================
#  X-Warden - plugin vulnerabilities
#
#  This file, with every key explained, is also on the wiki:
#  https://github.com/Drawethree/X-Warden/wiki/vulnerabilities.yml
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
#  affected range to "" here to silence it for good. A new version of Warden
#  brings new bundled entries with it; nothing here has to change for that.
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

#  The entries Warden ships. Each one rests on the developer's own release notes,
#  linked as its source, and says what those notes say - no more. A plugin that
#  is not installed is never mentioned.
entries:
  x-prison-pickaxe-dupe:
    plugin: "X-Prison"
    affected: "<2026.3.1.1"
    fixed-in: "2026.3.1.1"
    title: "Switching hotbar slots during a delayed area enchant could leave a second copy of the pickaxe"
    severity: critical
    source: "https://github.com/Drawethree/X-Prison/wiki/Changelog"
    notes: "Fixed in the core; addons need no update. Warden's duplicate check finds any copies the old bug left behind."
  essentialsx-2-22-dupes:
    plugin: "Essentials"
    affected: "<2.22.0"
    fixed-in: "2.22.0"
    title: "Several item duplication and server crash exploits, including /recipe while asleep and /burn and /more integer overflow"
    severity: critical
    source: "https://github.com/EssentialsX/Essentials/releases/tag/2.22.0"
    notes: "The release notes say all users should upgrade."
  essentialsx-clearinventory-dupe:
    plugin: "Essentials"
    affected: "<2.21.0"
    fixed-in: "2.21.0"
    title: "A duplication glitch with /clearinventory"
    severity: high
    source: "https://github.com/EssentialsX/Essentials/releases/tag/2.21.0"
    notes: ""
  essentialsx-recipe-dupe:
    plugin: "Essentials"
    affected: "<2.20.0"
    fixed-in: "2.20.0"
    title: "Duplication glitches in /recipe"
    severity: high
    source: "https://github.com/EssentialsX/Essentials/releases/tag/2.20.0"
    notes: ""
  essentialsx-trade-sign-dupe:
    plugin: "Essentials"
    affected: "<2.19.3"
    fixed-in: "2.19.3"
    title: "Trade signs could be used to dupe items with a nearly full inventory"
    severity: high
    source: "https://github.com/EssentialsX/Essentials/releases/tag/2.19.3"
    notes: ""
  quickshop-hikari-gui-exploit:
    plugin: "QuickShop-Hikari"
    affected: "<6.2.0.9"
    fixed-in: "6.2.0.9"
    title: "An exploit in the shop GUI; the release notes say to update as soon as possible"
    severity: high
    source: "https://github.com/QuickShop-Community/QuickShop-Hikari/releases/tag/6.2.0.9"
    notes: ""
  quickshop-hikari-shop-item-exploit:
    plugin: "QuickShop-Hikari"
    affected: "<6.2.0.6"
    fixed-in: "6.2.0.6"
    title: "An exploit with shop items and certain functionality"
    severity: high
    source: "https://github.com/QuickShop-Community/QuickShop-Hikari/releases/tag/6.2.0.6"
    notes: ""
  towny-bank-refund-money-dupe:
    plugin: "Towny"
    affected: ">=0.100.2.4, <0.100.2.7"
    fixed-in: "0.100.2.7"
    title: "Deleted town and nation bank refunds could duplicate money"
    severity: high
    source: "https://github.com/TownyAdvanced/Towny/releases/tag/0.100.2.7"
    notes: "A regression introduced in 0.100.2.4."
  bentobox-lava-obsidian-dupe:
    plugin: "BentoBox"
    affected: "<3.12.0"
    fixed-in: "3.12.0"
    title: "Rapidly scooping lava from obsidian duplicated it"
    severity: medium
    source: "https://github.com/BentoBoxWorld/BentoBox/releases/tag/3.12.0"
    notes: "3.12.0 adds obsidianScoopingCooldown and obsidianScoopingRadius to close it."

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
