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
  tradesystem-third-party-dupe:
    plugin: "TradeSystem"
    affected: "<2.6.3"
    fixed-in: "2.6.3"
    title: "A dupe glitch with third-party plugins during a trade"
    severity: high
    source: "https://github.com/erikzimmermann/TradeSystem/releases/tag/v2.6.3"
    notes: ""
  tradesystem-money-dupe:
    plugin: "TradeSystem"
    affected: "<2.5.3"
    fixed-in: "2.5.3"
    title: "A money dupe glitch caused by a specific input, and dupes when a dependency stopped mid-trade"
    severity: high
    source: "https://github.com/erikzimmermann/TradeSystem/releases/tag/v2.5.3"
    notes: "Earlier releases fixed further trade dupes (2.5.1, 2.5.2, 2.3.1); anything this old should be updated regardless."
  tradeplus-merchant-dupe:
    plugin: "tradeplus"
    affected: "<1.5.2"
    fixed-in: "1.5.2"
    title: "Item duplication via the merchant"
    severity: high
    source: "https://modrinth.com/plugin/tradeplus/version/1.5.2"
    notes: ""
  axtrade-exploit:
    plugin: "AxTrade"
    affected: "<1.10.0"
    fixed-in: "1.10.0"
    title: "An exploit that can be abused on some servers; the release notes say to update as soon as possible"
    severity: high
    source: "https://github.com/Artillex-Studios/AxTrade/releases/tag/1.10.0"
    notes: ""
  playerauctions-double-purchase-dupe:
    plugin: "PlayerAuctions"
    affected: "<2.5.2"
    fixed-in: "2.5.2"
    title: "Several players buying the same auction item at once duplicated it and charged them all"
    severity: critical
    source: "https://modrinth.com/plugin/playerauctions/version/2.5.2"
    notes: "The release notes call for an immediate update."
  zauctionhouse-multi-server-dupe:
    plugin: "zAuctionHouse"
    affected: "<4.0.1.0"
    fixed-in: "4.0.1.0"
    title: "Item duplication across servers sharing one auction house over Redis - a sold or removed item could be claimed again elsewhere"
    severity: critical
    source: "https://modrinth.com/plugin/zauctionhouse/version/4.0.1.0"
    notes: "Three separate fixes, in 4.0.0.6, 4.0.0.8 and 4.0.1.0. Only multi-server (Redis) setups are affected."
  crazyauctions-macro-dupe:
    plugin: "CrazyAuctions"
    affected: "<1.2.19"
    fixed-in: "1.2.19"
    title: "A macro dupe bug with the inventories"
    severity: high
    source: "https://modrinth.com/plugin/crazyauctions/version/1.2.19"
    notes: ""
  enderchest-reopen-dupe:
    plugin: "EnderChest"
    affected: "<2.3.0"
    fixed-in: "2.3.0"
    title: "Items could be taken out twice by reopening the ender chest GUI"
    severity: critical
    source: "https://modrinth.com/plugin/enderchest/version/2.3.0"
    notes: "A reopen cooldown used to mask it; servers with the cooldown at 0 were open to it."
  enderchest-page-dupes:
    plugin: "EnderChest"
    affected: "<2.2.2"
    fixed-in: "2.2.2"
    title: "Two item duplication exploits in the page system, through ordinary page switching"
    severity: critical
    source: "https://modrinth.com/plugin/enderchest/version/2.2.2"
    notes: "Earlier releases (2.1.0, 2.1.2, 1.9 to 1.9.2, 1.8.1, 1.3) each fixed a further dupe; anything this old should be updated regardless."
  gravesx-max-graves-dupe:
    plugin: "GravesX"
    affected: "<4.9.10.5"
    fixed-in: "4.9.10.5"
    title: "A duplication exploit when reaching the maximum number of graves"
    severity: high
    source: "https://modrinth.com/plugin/gravesx/version/4.9.10.5"
    notes: ""
  gravesx-expiration-dupe:
    plugin: "GravesX"
    affected: ">=4.9.9.1, <4.9.10.2"
    fixed-in: "4.9.10.2"
    title: "An item dupe exploit on grave expiration"
    severity: high
    source: "https://modrinth.com/plugin/gravesx/version/4.9.10.2"
    notes: "The release notes trace it back to 4.9.9.1."
  gravesx-shutdown-dupe:
    plugin: "GravesX"
    affected: "<4.9.8.1"
    fixed-in: "4.9.8.1"
    title: "Grave items duplicated on server shutdown"
    severity: high
    source: "https://modrinth.com/plugin/gravesx/version/4.9.8.1"
    notes: ""
  oraxen-soulbound-keepinventory-dupe:
    plugin: "Oraxen"
    affected: "<1.214.0"
    fixed-in: "1.214.0"
    title: "Soulbound items duplicated on death when another plugin keeps the inventory"
    severity: high
    source: "https://github.com/oraxen/oraxen/releases/tag/v1.214.0"
    notes: ""
  oraxen-furniture-storage-dupe:
    plugin: "Oraxen"
    affected: "<1.209.0"
    fixed-in: "1.209.0"
    title: "Furniture storage duplicated items when several viewers had it open at once"
    severity: high
    source: "https://github.com/oraxen/oraxen/releases/tag/v1.209.0"
    notes: ""
  oraxen-backpack-drop-dupe:
    plugin: "Oraxen"
    affected: "<1.204.0"
    fixed-in: "1.204.0"
    title: "Dropping a backpack while its GUI was open duplicated it"
    severity: high
    source: "https://github.com/oraxen/oraxen/releases/tag/1.204.0"
    notes: ""
  itemjoin-sorting-dupe:
    plugin: "ItemJoin"
    affected: "<6.1.0"
    fixed-in: "6.1.0"
    title: "Custom items with the stackable itemflag duplicated when sorting"
    severity: medium
    source: "https://modrinth.com/plugin/itemjoin/version/6.1.0"
    notes: ""
  itemjoin-disposable-dupe:
    plugin: "ItemJoin"
    affected: "<6.0.6"
    fixed-in: "6.0.6"
    title: "Items with the disposable itemflag but no item-store flag duplicated when stored in chests"
    severity: medium
    source: "https://modrinth.com/plugin/itemjoin/version/6.0.6"
    notes: ""
  excellentenchants-soulbound-dupe:
    plugin: "ExcellentEnchants"
    affected: "<5.3.0"
    fixed-in: "5.3.0"
    title: "A duplication bug in the Soulbound and Nimble enchantments"
    severity: high
    source: "https://modrinth.com/plugin/excellentenchants/version/5.3.0"
    notes: ""
  rosestacker-golem-block-dupe:
    plugin: "RoseStacker"
    affected: "<1.5.39"
    fixed-in: "1.5.39"
    title: "Copper golem stacking and the stacked block GUI could each duplicate"
    severity: medium
    source: "https://modrinth.com/plugin/rosestacker/version/1.5.39"
    notes: "Only with copper golem stacking, or block stacking with its GUI, enabled."
  rosestacker-block-gui-dupe:
    plugin: "RoseStacker"
    affected: "<1.5.34"
    fixed-in: "1.5.34"
    title: "Dropping items inside the stacked block GUI duplicated them with some skyblock plugins, and entity equipment duplicated on 1.21.5 with SIMPLE storage"
    severity: medium
    source: "https://modrinth.com/plugin/rosestacker/version/1.5.34"
    notes: ""
  auraskills-legacy-convert-dupe:
    plugin: "AuraSkills"
    affected: "<2.3.1"
    fixed-in: "2.3.1"
    title: "Item duplication when auto_convert_from_legacy is on"
    severity: medium
    source: "https://modrinth.com/plugin/auraskills/version/2.3.1"
    notes: "Only with auto_convert_from_legacy enabled."
  quests-rewards-dupe:
    plugin: "Quests"
    affected: "<3.15.1"
    fixed-in: "3.15.1"
    title: "Rewards could be duplicated on quest completion"
    severity: medium
    source: "https://github.com/LMBishop/Quests/releases/tag/v3.15.1"
    notes: "The release notes call it almost unreproducible. 3.13.3 fixed a duplication glitch in the crafting task type."
  iridiumskyblock-island-rewards-dupe:
    plugin: "IridiumSkyblock"
    affected: "<4.1.2"
    fixed-in: "4.1.2"
    title: "Redeeming island rewards could be exploited to duplicate them"
    severity: medium
    source: "https://modrinth.com/plugin/iridiumskyblock/version/4.1.2"
    notes: ""
  elitemobs-treasure-chest-exploit:
    plugin: "EliteMobs"
    affected: "<9.6.1"
    fixed-in: "9.6.1"
    title: "A chest exploit let treasure chests drop infinite loot"
    severity: high
    source: "https://modrinth.com/plugin/elitemobs/version/9.6.1"
    notes: "The release notes mark it a critical fix."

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
