# Automation

Macros, autoclickers and AFK mining. **Speed is not the signal — consistency is.** A person's timing
wanders; a macro's does not, and a macro that adds random jitter on a fixed loop still repeats that
loop in a way a person never does.

Rate does not enter the score. A player at 19 swings per second and a player at 3 both score zero if
their timing wanders. The one exception is a rate the server could not have produced at all, which is
a separate check rather than part of the score — see [Break speed](#break-speed) below.

## The signals

See [What It Detects](What-It-Detects#how-the-automation-score-works) for the table, the weights and
the scale. Each signal is measured against a baseline in `modules.automation.baselines`, and staff are
shown the same number the score was derived from.

**Every signal is listed on every report, whether or not it could be read.** A signal that had
nothing to measure says so — `not read - breaking at server tick speed`, `not read - 12 of 60 turns
recorded` — in place of a reading. An absent row and a clean row look identical to the person reading
the screen, and the difference between them is the difference between *we checked* and *we could
not*. Only the rows that were actually read are averaged into the score.

## Break speed

Swings per second, against `max-breaks-per-second` (default 25.0).

Blocks break on tick boundaries, so 20 a second is everything the server can hand out, and blocks an
area enchant clears are never counted as swings. A rate above the ceiling is therefore not a fast
pickaxe — it is a client asking for more breaks than the server can serve.

Because that is a fact rather than a statistical hint, it reports as its own check (`break-speed`)
at full confidence instead of nudging an average, and its weight in the composite ships at `0.0`.
Raise the weight if you want it to count towards the score as well. It is reported once per mining
session; the first reading already proves it.

Check your TPS before acting on one: a server catching up after a lag spike delivers breaks in
bursts.

## The tick floor

Blocks break on tick boundaries, so the gap between breaks is always a multiple of about 50ms. A
player fast enough to break one block per tick has no room left to vary: every gap is identical, and a
person and a macro produce exactly the same numbers.

Below `tick-floor-millis` (default 55) the three timing signals **stop scoring** and say why on the
report instead, exactly as a check below its minimum sample count does. Camera movement, session
continuity, movement repetition and break speed still run — and break speed deliberately still runs
here, because this is exactly where a client breaking faster than the server allows would hide.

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
    max-breaks-per-second: 25.0   # a rate above this is reported as its own check
```

Every threshold has a written note in `warden.yml` saying what a false positive on it looks like.
