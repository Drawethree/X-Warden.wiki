# Automation

Macros, autoclickers and AFK mining. **Speed is not the signal — consistency is.** A person's timing
wanders; a macro's does not, and a macro that adds random jitter on a fixed loop still repeats that
loop in a way a person never does.

There is no break-rate threshold anywhere in this module. A player at 21 blocks per second and a
player at 3 both score zero if their timing wanders.

## The six signals

See [What It Detects](What-It-Detects#how-the-automation-score-works) for the table, the weights and
the scale. Each signal is measured against a baseline in `modules.automation.baselines`, and staff are
shown the same number the score was derived from.

## The tick floor

Blocks break on tick boundaries, so the gap between breaks is always a multiple of about 50ms. A
player fast enough to break one block per tick has no room left to vary: every gap is identical, and a
person and a macro produce exactly the same numbers.

Below `tick-floor-millis` (default 55) the three timing signals **report nothing at all**, exactly as
a check below its minimum sample count does. Camera movement, session continuity and movement
repetition still run.

This matters most on an OP prison, where a maxed pickaxe is the point of the server. Without the
guard, tick-speed mining scores 70 out of 100 on its own — enough to flag most of a playerbase for
owning a good pickaxe.

## Area enchants

`AreaBreakPipeline` fires one block-break event per block for every area proc, all in one tick.
Counted as swings, every player holding an area enchant would score as a perfect macro. X-Warden asks
X-Prison directly which breaks are synthetic; without the core it infers the same thing from the tick
clock, since a player swings at most once per tick.

## Verification challenges

Off by default. On a sustained high score, the player is asked to type a short code within a timeout.
Non-response is strong evidence and requires no accusation. Some owners will hate it, which is why it
is off.

```yaml
challenge:
  enabled: false
  score-trigger: 85
  timeout-seconds: 60
  cooldown-minutes: 30
```

`/xwarden verify <code>` deliberately needs no permission, and a frozen player can still run it.

## Settings worth knowing

```yaml
modules:
  automation:
    sample-size: 200              # recent breaks kept per player; fixed, never grows
    min-samples-for-score: 60     # no score at all below this
    score-threshold: 60           # the composite that counts as suspicious
    sustained-windows: 3          # consecutive windows above it before anything is reported
    analysis-interval-seconds: 30
    idle-reset-seconds: 300       # a gap this long ends the session and clears the samples
    tick-floor-millis: 55
```

Every threshold has a written note in `warden.yml` saying what a false positive on it looks like.
