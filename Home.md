# X-Warden

Anti-abuse for prison servers. It detects and proves the three things that actually kill a prison
economy — **automated mining**, **economy exploits** and **duping** — and gives staff enough evidence
to judge each one in under thirty seconds.

Runs on any Paper server with **no required dependencies**. Install X-Prison alongside it and it
hooks straight into the core, gaining economy auditing that nothing else on the platform can offer.

> **New to it?** Start with [Installation](Installation), then read
> [What It Detects](What-It-Detects) before you promise anything to your players.

---

## The four modules

| Module | What it looks for |
|---|---|
| [Automation](Automation) | macros, autoclickers and AFK mining — by consistency, never by speed |
| [Economy](Economy) | malformed money, multiplier stacking, peer-relative income anomalies, circular payments |
| [Integrity](Integrity) | the same item existing in two places at once |
| [Linked Accounts](Linked-Accounts) | accounts that look related, reported and never punished |

## What you get, and where

X-Warden tells you in your console at startup exactly which of these are running, and names the ones
that are not along with the reason. It never runs a check on data it does not have.

| | Standalone | With Vault | With X-Prison |
|---|:--:|:--:|:--:|
| Mining automation detection | ● | ● | ● |
| Duplicate item proof | ●¹ | ●¹ | ● |
| Linked account reports | ● | ● | ● |
| Transaction ledger | | ● | ● |
| Balance velocity, lifetime spike | | ●² | ● |
| Income per block | | ●² | ● |
| Rollback | | ● | ● |
| Circular payment detection | | | ● |
| Multiplier auditing | | | ● |
| Economy invariant guard | | | ● |
| Sell price sanity check | | | ●³ |

**¹** A prison pickaxe carries an identity of its own, which X-Warden reads. Nothing else does, so on
any other server you must name the item classes worth protecting in `custom-materials` first — until
you do, duplicate detection has nothing to watch, and X-Warden says so in your console. Only
**unstackable** items can be fingerprinted; see [Integrity](Integrity) for why.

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
⚠ Steve | composite-score (strong, 78% sure)
  Steve broke 1,847 blocks over 41 minutes. 3 of 6 mining signals look more
  like a machine than a person.
   • Timing variation: 0.4% - machine-like
   • Camera movement: 0.02 degrees per break, 4% variety in the turns - machine-like
   • Unbroken session: 41 minutes, no chat, command, inventory or teleport - unusual
  [ Click to investigate ]
```

Every word of that lives in `warden-messages.yml` and is yours to change.

## Privacy

X-Warden **contacts nothing**. The only outbound connection it ever makes is the Discord webhook you
configure yourself: no telemetry, no update check, no metrics. Connection addresses are never stored
— what is stored is a hash under a salt generated on your server, which never leaves it.
