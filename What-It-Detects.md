# What It Detects

**The honest page. Read it before you promise anything to your players.**

## Reliably

- **Macros and software autoclickers.** Timing that does not vary, and timing that varies on a loop.
  A macro adding random jitter inside a fixed cycle is still caught: the cycle repeats, and people do
  not repeat.
- **Duplicated items — as proof, not suspicion.** The same item identity in two places at once has no
  innocent explanation. Every unstackable item is stamped the first time it is seen in a real
  container, and a duplicate is found the moment it appears and taken into quarantine. See
  [Anti-Dupe](Anti-Dupe).
- **The relog dupe, overstacked stacks, and operator-only contraband.** An item that vanished from
  a container while its holder was gone and came back with them; a stack larger than the game can
  make; an item only `/give` or creative mode could have produced, in ordinary hands. The first two
  are reported, the third is quarantined. See [Anti-Dupe](Anti-Dupe#the-relog-dupe-overstacks-and-contraband).
- **Cheat clients that answer for themselves.** A Java client that resolves a key only Meteor,
  Wurst or LiquidBounce defines has said what it is; the brand and channels a client declares are
  weaker and reported separately as a modded client. See [Client Detection](Client-Detection).
- **Malformed money** (X-Prison only). `NaN`, infinities, negative credits and absurd magnitudes are
  refused at the boundary and reported as *defects in whatever produced them*, never as cheating.
- **Multiplier stacking bugs** (X-Prison only), with the full stage-by-stage breakdown.
- **Peer-relative income anomalies.** Earning far more per block, or far faster, than everyone else on
  your server right now.

## Partially

- **Hardware autoclickers.** A weighted mouse or a soldered switch produces timing that *cannot* be
  told from a fast human on timing alone. What gives them away is a camera that never drifts, a
  session that never breaks, and no incidental input for an hour — which is why those carry real
  weight in the score. Treat a high score as a reason to look, never as a verdict.
- **AFK mining.** Movement *repetition* is detected, covering jump loops, water buckets and small
  movement macros. A sufficiently varied setup will get through.
- **Alt accounts.** Behavioural, not just address-based, because a VPN defeats address matching
  alone. **There is no way to make this punish anybody, by design.**
- **Wealth out of proportion to time online.** The carry review values what a player holds by your
  own sell prices and weighs it against everybody else's hours; it is an alert and nothing more,
  because a gift, a trade and a lucky crate all look the same to it.

## Not at all

- **The timing of a player mining at tick speed.** Blocks break on tick boundaries, so the gap between
  breaks is always a multiple of about 50ms. A player fast enough to break one block per tick has no
  room left to vary — a person and a macro produce identical numbers, and X-Warden reports nothing
  about their timing rather than reporting perfection. **This is deliberate**: on an OP prison a maxed
  pickaxe is the point of the server, and scoring it would flag most of your playerbase. Camera
  drift, session continuity and movement repetition still run, and those are what catch a clicker at
  tick speed anyway.
- **Anything that stacks.** An identity lives in the item's metadata, so a stamped stack would hand
  both halves the same identity the moment it was split - a duplicate nobody created. Only
  unstackable items are fingerprinted, which is also why notes and bombs cannot be covered.
- **Two copies that are never readable at the same moment.** An offline player's inventory and a
  chest in an unloaded chunk cannot be looked at, so a conflict with one of them is remembered and
  looked at again when the holder returns or the chunk loads — never inferred from the last
  sighting, because an offline-inventory editor would make that a false positive. Two holders who
  are never online together are therefore never confirmed against each other.
- **Duping inside storage that has not registered a `ContainerSource`.** Chests, barrels, hoppers,
  shulker boxes and bundles in the world are indexed; what a vault or backpack plugin holds is a
  blind spot until it registers one — see [Developer API](Developer-API). X-Prison Player Vaults
  ships with this integration built in.
- **Currency notes and bombs.** Both stack, and neither carries an identity of its own in
  X-Prison, so nothing distinguishes two withdrawn notes of the same value.
- **What money was spent on.** The ledger records balances, not purchases.
- **Exploits inside another plugin's own logic.** It can report into X-Warden through the API, but
  X-Warden cannot see inside it.

---

## How the automation score works

Six signals, each scored against what an ordinary player produces on the same measurement, then
weighted into one number from 0 to 100. A seventh, break speed, is measured and shown alongside them
but reports on its own rather than into the score — and two of the six raise their own flag as well
when they are extreme enough that no person produces them.

Every one of them appears on every report. A signal with nothing to measure prints the reason in
place of a reading rather than vanishing, because a missing row reads exactly like a clean one.

| Signal | What it catches | Weight | Flags alone |
|---|---|:--:|:--:|
| Timing variation | the strongest single signal; macros collapse toward zero | 0.30 | above 0.95 |
| Timing spread | machine regularity that survives added jitter | 0.15 | |
| Repeating pattern | randomised-but-**looping** macros | 0.20 | above 0.90 |
| Camera movement | a clicker on a static screen: near-zero drift, or the same turn every time | 0.20 | |
| Unbroken session | uninterrupted mining with no chat, command, inventory or teleport | 0.10 | |
| Movement pattern | AFK defeats — jump loops, water buckets, micro-movement macros | 0.05 | |
| Break speed | swings per second above what the server can deliver | 0.00 | always |

An average has a blind spot: one signal at its maximum only carries its own weight, so the heaviest
of them reaches 30 of 100 against a threshold of 60. A player who is perfectly machine-like on a
single measure and ordinary on every other would never be reported at all. The three signals in the
right-hand column therefore raise their own checks — `interval-variance`, `periodicity` and
`break-speed` — regardless of what the average says. See
[Automation](Automation#when-one-signal-is-enough).

Camera movement, unbroken session and movement pattern are deliberately not among them: alone, each
describes a 1x1 tunnel miner or a focused grinder as readily as a macro.

For scale, against the reference sessions in the test suite: **an ordinary player scores 4**, a macro
that adds random jitter inside a fixed loop scores **69**, and a flat autoclicker scores **100**. The
gap is deliberately wide, because every signal is measured against what a person produces, so a
person contributes almost nothing to their own score.

Nothing is reported until the score stays above the threshold for `sustained-windows` consecutive
windows. One window is a person concentrating; a machine is still flat three windows later.

**The numbers those signals are measured against ship as a guess about somebody else's server.**
Run [Calibration](Calibration) and replace them with your own.
