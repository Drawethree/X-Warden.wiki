# X-Warden

Anti-abuse for any server with an economy. It detects and proves the three things that actually kill
one — **automated mining**, **economy exploits** and **duping** — and gives staff enough evidence to
judge each one in under thirty seconds.

Built for prison, where it does the most, and at home on survival, skyblock, factions, towns or
anything else where money can be earned, exploited or duplicated. It runs on any Paper or Spigot
server with **no required dependencies**; beside Vault it tracks the economy, and beside X-Prison it
hooks straight into the core and gains economy auditing that nothing else on the platform can offer.
The [Economy Server preset](Configuration#preset-packs) tunes it for a server with no prison in it.

> **New to it?** Start with [Installation](Installation), then read
> [What It Detects](What-It-Detects) before you promise anything to your players.

---

## The five modules

| Module | What it looks for |
|---|---|
| [Automation](Automation) | macros, autoclickers and AFK mining — by consistency, never by speed |
| [Economy](Economy) | malformed money, multiplier stacking, peer-relative income anomalies, circular payments |
| [Integrity / Anti-Dupe](Anti-Dupe) | the same item in two places at once, caught as it happens and quarantined; relogs, overstacks, contraband, a carry review |
| [Client](Client-Detection) | cheat clients named as they join, from the brand, the channels, and a probe the client answers itself |
| [Network / Linked Accounts](Linked-Accounts) | accounts that look related, reported and never punished |

## What you get, and where

X-Warden tells you in your console at startup exactly which of these are running, and names the ones
that are not along with the reason. It never runs a check on data it does not have.

| | Standalone | With Vault | With X-Prison |
|---|:--:|:--:|:--:|
| Mining automation detection | ● | ● | ● |
| Duplicate item proof, live, with quarantine | ●¹ | ●¹ | ● |
| Relog dupe, overstacks, contraband, carry review | ● | ● | ● |
| Cheat client detection | ● | ● | ● |
| Punishment presets with ladders | ● | ● | ● |
| Plugin vulnerability finder | ● | ● | ● |
| Other anticheats' flags in one inbox | ● | ● | ● |
| Linked account reports | ● | ● | ● |
| Transaction ledger | | ● | ● |
| Balance velocity, lifetime spike | | ●² | ● |
| Income per block | | ●² | ● |
| Rollback | | ● | ● |
| Circular payment detection | | | ● |
| Multiplier auditing | | | ● |
| Economy invariant guard | | | ● |
| Sell price sanity check | | | ●³ |

**¹** Every unstackable item is stamped the first time X-Warden sees it in a real container, on any
server. Beside X-Prison a prison pickaxe's own identity is read instead of adding one. Only
**unstackable** items can be fingerprinted; see [Anti-Dupe](Anti-Dupe) for why.

**²** Through Vault these are **coarse**. Vault publishes no events, so X-Warden polls balances and
attributes the whole change since the last poll to mining if the player broke a block in that window,
which sweeps up shop sales and `/pay` receipts with it. With X-Prison the figure is the payout itself.

**³** A startup console check, not a finding: it reads your shop prices once when the server starts
and warns if a sell price exceeds a buy price. It never alerts and never repeats.

The gaps are not missing features. **Vault publishes no events**, so nothing can be refused before it
lands, no payout can be measured while it is being multiplied, and nothing records who paid whom.

---

## What staff actually see

A finding leads with how serious it is, says what happened in one sentence, and shows only the
readings that look wrong — each next to what an ordinary player looks like on the same measurement:

```
⚠ Steve | composite-score (strong, 78% sure) #1841
  Steve broke 1,847 blocks over 41 minutes. 3 of 6 mining signals look more
  like a machine than a person.
   • Timing variation: 0.4% - machine-like (people: above 25%)
   • Camera movement: 0.02 degrees per break, 4% variety - machine-like (people: above 2.0 degrees, and 50% variety)
   • Unbroken session: 41 minutes, no chat, command, inventory or teleport - unusual (people: a break within 60 minutes)
  [ Open this finding ] | [ Whole player ]
```

`[ Open this finding ]` opens that finding's evidence screen directly — the measurements, what
ordinary players produce on each of them, and what to do next. Every word of the above lives in
`warden-messages.yml` and is yours to change.

## One cheater cannot bury the rest

The checks that catch a live macro report again every analysis window for as long as it continues,
which is what builds the violation level. Left as one row each, a single miner would be hundreds of
rows in an evening and everybody else would fall off the end of the list.

So the flag list counts them instead. Repeats of the same check on the same player are one row
carrying the count and how long it has been going, and marking that row handled deals with every
finding behind it:

```
⛔ Steve | break-speed                                          x47
  Swinging faster than the server can deliver.
  x47 - first seen 2h ago, still happening (30s ago)
```

Staff chat is throttled the same way, per player per module, so four automation checks saying the
same thing arrive as one alert with a count of what was held back. A duplicated item or a money
finding on that same player is a different module and still comes straight through — proof is never
held back behind statistics.

## In a browser, if you want it

Everything above is in the game by default — a chest menu and thirty-one `/xwarden` subcommands, and
nothing else to run. If you would rather read it in a browser, the
**[Dashboard](Dashboard)** is an [addon](Addons) that serves the same thing on a port: findings and
their evidence, player reports, the ledger, duplicates, links and mining scores, plus a live feed and
a settings editor. Staff accounts get per-page permissions, optional two-factor sign-in, and an audit
log of everything anyone does through it.

It is optional and it is off until you install it. Read
[exposing it safely](Dashboard#exposing-it-safely) first — that login can freeze players and reverse
balances.

## Privacy

**The plugin contacts nothing.** No telemetry, no update check, no metrics. The only outbound
connection it ever makes is the Discord webhook you configure yourself. Connection addresses are
never stored — what is stored is a hash under a salt generated on your server, which never leaves it.

**The dashboard**, if you install it, listens on a port rather than calling out, and it keeps its own
accounts in its own database beside X-Warden's. One exception worth knowing: the panel shows player
heads, and the **viewer's browser** fetches those from an avatar service by UUID. That request comes
from whoever has the page open, not from your server, and the page falls back to a plain initial when
the service cannot be reached — so a panel on an isolated network still works and still reaches
nothing.
