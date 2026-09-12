# Plugin Vulnerabilities

Any plugin can grow a dupe through an update. X-Warden keeps a list of plugin versions with a known
item-duplication or money exploit and checks your installed plugins against it - on every start, on
`/xwarden reload`, and on `/xwarden vulns`. A match is named in the console, in `/xwarden status`, to
staff as they join, and on the Discord webhook once per start.

## The list

`vulnerabilities.yml` ships inside the jar and is copied to your data folder, and both are read: an
entry in your file with the same id replaces the bundled one, so you can correct or silence a
bundled entry without touching the jar.

```yaml
entries:
  some-plugin-relog-dupe:
    plugin: "SomePlugin"          # the name in its plugin.yml
    affected: ">=4.0, <4.3.2"     # or an exact version, or alternatives with |
    fixed-in: "4.3.2"
    title: "Items removed right before a restart are saved in both places"
    severity: critical
    source: "https://..."         # required - the link the claim rests on
```

**Every entry needs a source.** A claim about somebody else's plugin has to point at a changelog, an
advisory or a bug report anybody can read; an entry without one is skipped and says so. Add the
versions of X-Prison, its addons, or anything else you know had a problem.

Version ranges understand dotted numbers and order a `-SNAPSHOT` or build below the release it leads
to, so `<2.20.1` includes `2.20.1-SNAPSHOT`.

## What ships

The bundled list covers 33 versions of 21 plugins. Every row rests on the developer's own release
notes or changelog; the link is in the entry's `source`. A plugin whose version scheme cannot be
compared reliably is left out on purpose rather than risk naming a version that is fine.

| Plugin | Affected | Fixed in | Severity | What went wrong |
|---|---|---|---|---|
| X-Prison | `<2026.3.1.1` | 2026.3.1.1 | critical | Switching hotbar slots during a delayed area enchant could leave a second copy of the pickaxe |
| Essentials | `<2.22.0` | 2.22.0 | critical | Several item duplication and server crash exploits, including /recipe while asleep and /burn and /more integer overflow |
| Essentials | `<2.21.0` | 2.21.0 | high | A duplication glitch with /clearinventory |
| Essentials | `<2.20.0` | 2.20.0 | high | Duplication glitches in /recipe |
| Essentials | `<2.19.3` | 2.19.3 | high | Trade signs could be used to dupe items with a nearly full inventory |
| QuickShop-Hikari | `<6.2.0.9` | 6.2.0.9 | high | An exploit in the shop GUI; the release notes say to update as soon as possible |
| QuickShop-Hikari | `<6.2.0.6` | 6.2.0.6 | high | An exploit with shop items and certain functionality |
| Towny | `>=0.100.2.4, <0.100.2.7` | 0.100.2.7 | high | Deleted town and nation bank refunds could duplicate money |
| BentoBox | `<3.12.0` | 3.12.0 | medium | Rapidly scooping lava from obsidian duplicated it |
| TradeSystem | `<2.6.3` | 2.6.3 | high | A dupe glitch with third-party plugins during a trade |
| TradeSystem | `<2.5.3` | 2.5.3 | high | A money dupe glitch caused by a specific input, and dupes when a dependency stopped mid-trade |
| tradeplus | `<1.5.2` | 1.5.2 | high | Item duplication via the merchant |
| AxTrade | `<1.10.0` | 1.10.0 | high | An exploit that can be abused on some servers; the release notes say to update as soon as possible |
| PlayerAuctions | `<2.5.2` | 2.5.2 | critical | Several players buying the same auction item at once duplicated it and charged them all |
| zAuctionHouse | `<4.0.1.0` | 4.0.1.0 | critical | Item duplication across servers sharing one auction house over Redis - a sold or removed item could be claimed again elsewhere |
| CrazyAuctions | `<1.2.19` | 1.2.19 | high | A macro dupe bug with the inventories |
| EnderChest | `<2.3.0` | 2.3.0 | critical | Items could be taken out twice by reopening the ender chest GUI |
| EnderChest | `<2.2.2` | 2.2.2 | critical | Two item duplication exploits in the page system, through ordinary page switching |
| GravesX | `<4.9.10.5` | 4.9.10.5 | high | A duplication exploit when reaching the maximum number of graves |
| GravesX | `>=4.9.9.1, <4.9.10.2` | 4.9.10.2 | high | An item dupe exploit on grave expiration |
| GravesX | `<4.9.8.1` | 4.9.8.1 | high | Grave items duplicated on server shutdown |
| Oraxen | `<1.214.0` | 1.214.0 | high | Soulbound items duplicated on death when another plugin keeps the inventory |
| Oraxen | `<1.209.0` | 1.209.0 | high | Furniture storage duplicated items when several viewers had it open at once |
| Oraxen | `<1.204.0` | 1.204.0 | high | Dropping a backpack while its GUI was open duplicated it |
| ItemJoin | `<6.1.0` | 6.1.0 | medium | Custom items with the stackable itemflag duplicated when sorting |
| ItemJoin | `<6.0.6` | 6.0.6 | medium | Items with the disposable itemflag but no item-store flag duplicated when stored in chests |
| ExcellentEnchants | `<5.3.0` | 5.3.0 | high | A duplication bug in the Soulbound and Nimble enchantments |
| RoseStacker | `<1.5.39` | 1.5.39 | medium | Copper golem stacking and the stacked block GUI could each duplicate |
| RoseStacker | `<1.5.34` | 1.5.34 | medium | Dropping items inside the stacked block GUI duplicated them with some skyblock plugins, and entity equipment duplicated on 1.21.5 with SIMPLE storage |
| AuraSkills | `<2.3.1` | 2.3.1 | medium | Item duplication when auto_convert_from_legacy is on |
| Quests | `<3.15.1` | 3.15.1 | medium | Rewards could be duplicated on quest completion |
| IridiumSkyblock | `<4.1.2` | 4.1.2 | medium | Redeeming island rewards could be exploited to duplicate them |
| EliteMobs | `<9.6.1` | 9.6.1 | high | A chest exploit let treasure chests drop infinite loot |
