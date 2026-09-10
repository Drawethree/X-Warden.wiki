# Integrity

Duplicated items, **proven rather than suspected**. The same item identity in two places at once has
no innocent explanation, which is why this is the one check in X-Warden allowed to act on its very
first finding.

## The checks, by their config id

| Config id | What it is |
|---|---|
| `duplicate-item` | the same item identity in two places at once |
| `circulation-anomaly` | more of an item class in circulation than the last sweep can account for |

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
      #  - ELYTRA
      #  - NETHERITE_PICKAXE
      #  - NETHERITE_CHESTPLATE
```

Off by default because stamping every item on a server that never asked is not a decision a plugin
should make for you. On a server **without** X-Prison this is the only mechanism available, so until
you fill it in, duplicate detection has nothing to watch — and X-Warden says so in your console at
startup rather than letting you assume otherwise.

> **Only unstackable items can be fingerprinted.** An identity lives in the item's metadata, so a
> stamped stack of 64 would hand both halves the same identity the moment somebody split it - a
> duplicate nobody created, reported at 95% confidence. Anything that stacks is skipped, and named
> in your console at startup so you know it was.

> **Stamp first, then test.** Items are stamped as a sweep finds them. Duplicating an *unstamped* item
> gives you two unstamped items, which then receive two *different* identities and correctly do not
> look like duplicates. Run a scan first, then make your copy.

## Sweeps

Every `scan.interval-minutes` (default 15), and on demand with `/xwarden scan`. Set
`scan.automatic: false` to sweep only on demand — though nobody remembers to run it at 3am.

**Every sweep is written to the log file**, whether it found anything or not, so the record exists
on the morning after. What staff are *told* is separate:

```yaml
    scan:
      automatic: true
      announce: found-only   # never | found-only | always
```

`found-only` is the default: a line when something was found, silence otherwise. `always` is useful
for the first week, when you want to see it running. The sweep reads
online players' inventories, ender chests and cursors, plus every registered `ContainerSource`, a few
players per tick so a full server is never a visible hitch.

A duplicate is **one finding per person holding it**, not one per copy - five copies in one
inventory is one thing for one player to answer for. A finding names the item, then where each copy
is:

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
