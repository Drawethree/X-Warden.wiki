```yaml
# =============================================================================
#  X-Warden - client signatures
#
#  This file, with every key explained, is also on the wiki:
#  https://github.com/Drawethree/X-Warden/wiki/client-signatures.yml
# =============================================================================
#
#  How Warden recognises the client a player joins with. Three sources, in
#  increasing order of how much they can be trusted:
#
#    brands     what the client calls itself in its first packet. "vanilla",
#               "fabric", "forge", "lunarclient:v2.15"... A cheat client can
#               call itself anything, and a harmless one can be renamed too.
#    channels   the plugin channels the client registers. A mod that talks to
#               a server registers its own, and so do the launchers that want
#               to be recognised (Lunar, Feather, LabyMod). Also spoofable.
#    probes     the client's own answer. Warden briefly shows the joining
#               player a sign whose lines are a keybind or a translation key
#               that only one mod defines. A client with that mod resolves it
#               ("Right Shift", "Left-click to edit"); every other client
#               echoes the raw id back. That is the mod present on the client
#               answering for itself, and it is what the KICK rests on.
#
#  Every entry is a regular expression for brands and channels, or an exact id
#  for probes. Verdicts, weakest to strongest:
#
#    allowed    known and harmless: nothing is recorded beyond the profile
#    bedrock    a Bedrock player through Geyser; never probed, never reported
#    modded     a modded client that announced nothing cheat-specific; recorded
#               under modded-client (LOG by default)
#    cheat      reported under cheat-client (KICK by default)
#
#  The strongest verdict wins. A wrong id in a probe is harmless - it never
#  resolves - and a wrong pattern under brands or channels is what a false
#  positive looks like: fix it here and /xwarden reload.
#
#  Entries you add here are kept across updates; entries Warden adds in a
#  later version are merged in next to yours.
# =============================================================================

version: 1

brands:
  vanilla:
    pattern: "^vanilla$"
    verdict: allowed
  fabric:
    pattern: "^fabric$"
    verdict: modded
  forge:
    pattern: "^(forge|neoforge|fml,forge).*"
    verdict: modded
  quilt:
    pattern: "^quilt.*"
    verdict: modded
  lunar:
    pattern: "^lunarclient.*"
    verdict: allowed
  labymod:
    pattern: "^labymod.*"
    verdict: allowed
  feather:
    pattern: "^feather.*"
    verdict: allowed
  geyser:
    pattern: "^geyser.*"
    verdict: bedrock

channels:
  fabric:
    pattern: "^fabric(-|:).*"
    verdict: modded
  forge:
    pattern: "^(forge|fml|neoforge):.*"
    verdict: modded
  floodgate:
    pattern: "^floodgate:.*"
    verdict: bedrock
  lunar:
    pattern: "^lunar.*"
    verdict: allowed
  labymod:
    pattern: "^labymod.*"
    verdict: allowed
  feather:
    pattern: "^feather:.*"
    verdict: allowed
  essential:
    pattern: "^essential:.*"
    verdict: allowed
  badlion:
    pattern: "^badlion:.*"
    verdict: allowed
  xaero:
    pattern: "^xaero.*"
    verdict: allowed
  voicechat:
    pattern: "^voicechat:.*"
    verdict: allowed
  vivecraft:
    pattern: "^vivecraft:.*"
    verdict: allowed

probes:
  # Every real Java client resolves this to whatever key jumps. If it comes
  # back unchanged the client did not resolve anything and the round proves
  # nothing - it is never counted against the player.
  control: "key.jump"
  # kind: keybind      a KeyBinding the mod registers; verified in its source
  # kind: translation  a language key the mod ships; verified in its lang file
  meteor-gui:
    kind: keybind
    id: "key.meteor-client.open-gui"
    verdict: cheat
    client: "Meteor"
  meteor-commands:
    kind: keybind
    id: "key.meteor-client.open-commands"
    verdict: cheat
    client: "Meteor"
  wurst-gui:
    kind: translation
    id: "gui.wurst.generic.left_click_to_edit"
    verdict: cheat
    client: "Wurst"
  wurst-zoom:
    kind: translation
    id: "key.wurst.zoom"
    verdict: cheat
    client: "Wurst"
  liquidbounce-generic:
    kind: translation
    id: "liquidbounce.generic.enabled"
    verdict: cheat
    client: "LiquidBounce"
  liquidbounce-help:
    kind: translation
    id: "liquidbounce.command.help.description"
    verdict: cheat
    client: "LiquidBounce"
```
