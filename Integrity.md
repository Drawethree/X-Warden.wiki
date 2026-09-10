# Integrity

Duplicated items, **proven rather than suspected**. The same item identity in two places at once has
no innocent explanation, which is why this is the one check in X-Warden allowed to act on its very
first finding.

## What carries an identity

**Prison pickaxes already do.** X-Prison stamps `upc.uid` on every pickaxe, and X-Warden reads it. No
setup required.

**Everything else needs you to say so.** X-Warden stamps its own identity into the item classes you
name, and that list ships empty:

```yaml
modules:
  integrity:
    fingerprint:
      pickaxes: true
      custom-items: false
      custom-materials: []
      #  - NETHER_STAR
      #  - TRIPWIRE_HOOK
```

Off by default because stamping every item on a server that never asked is not a decision a plugin
should make for you. On a server **without** X-Prison this is the only mechanism available, so until
you fill it in, duplicate detection has nothing to watch — and X-Warden says so in your console at
startup rather than letting you assume otherwise.

> **Stamp first, then test.** Items are stamped as a sweep finds them. Duplicating an *unstamped* item
> gives you two unstamped items, which then receive two *different* identities and correctly do not
> look like duplicates. Run a scan first, then make your copy.

## Sweeps

Every `scan.interval-minutes` (default 15), and on demand with `/xwarden scan`. The sweep reads
online players' inventories, ender chests and cursors, plus every registered `ContainerSource`, a few
players per tick so a full server is never a visible hitch.

A finding names the item, then where each copy is:

```
⛔ Steve | duplicate-item (near certain, 95% sure)
  The same item exists in 5 places at once.
   • Item: [OP STARTER PICKAXE]
   • Copy 1: Steve - inventory slot 0
   • Copy 2: Steve - inventory slot 2
   • and 3 more - open the report to see them all
```

Hovering the item name shows the item itself, as the client draws it.

## Circulation accounting

Tracks how many of each fingerprinted class exist between sweeps. An unexplained increase is a dupe
even when the mechanism is never caught.

> **Be aware:** X-Warden cannot see legitimate sources. It does not know you ran a give command or
> that a crate paid out, so it measures **raw growth** and every increase looks unexplained.
> `min-samples` is a tolerance, not a sample count. It ships on `LOG` for this reason.

## Lag correlation

Duplicate attempts often ride deliberately induced lag. When the server dipped below
`lag.tps-threshold` in the run-up to a scan, findings from that scan are raised in priority. This
never produces a flag on its own.

## Blind spots

Offline players, items inside shulker boxes, and chests in the world are **not** swept. See
[What It Detects](What-It-Detects#not-at-all).
