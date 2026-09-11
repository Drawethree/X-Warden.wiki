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
