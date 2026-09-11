# External Anticheats

X-Warden can listen to the flags your other anticheats raise and show them in the same inbox, the
same player report and the same evidence screen as its own, so staff have one place to look.
`/xwarden sus <player>` lists them.

**Nothing here is ever acted on.** Another plugin's flag goes through the path that cannot punish -
the same one alt-account correlation uses. It is recorded, shown and counted, and that is all; the
other anticheat keeps doing whatever it does about its own flags.

## How it connects

X-Warden reaches these plugins by name, never by compiling against them, so any anticheat with a
Bukkit event can be added in `anticheats.yml` without a new build:

```yaml
anticheats:
  grim:
    plugin: "GrimAC"
    event: "ac.grim.grimac.api.events.FlagEvent"
    player: "getUser"                 # a getter chain to the player, UUID, or a GrimUser
    check: "getCheck.getCheckName"
    vl: "getViolations"
    detail: "getVerbose"
    ignore-cancelled: true
    ignore-checks: []                 # check names to keep out of the inbox
```

Grim is shipped and verified against its published API. Vulcan, Matrix and Spartan (Vagdedes) are
present as commented, ready-to-enable blocks - turn one on once you have confirmed its event class
and getters against the version you run. A getter that does not resolve is reported once in the
console with the missing method, and that entry is switched off until the next reload; the rest keep
working.
