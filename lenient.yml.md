```yaml
# Lenient - flags only what is difficult to argue with.
#
# For a small server, or one whose owner would rather miss a cheater than
# interrupt a paying player. Checks need more evidence, tolerate more, and take
# longer to build up a violation level.
modules:
  economy:
    audit:
      sample-rate: 400
      multiplier-ceiling: 100000000.0
    anomaly:
      velocity-population-min: 40
      expected-payout-tolerance-percent: 80
    checks:
      multiplier-mismatch:
        sensitivity: 2.0
        vl-threshold: 6.0
      income-per-block:
        sensitivity: 2.0
        min-samples: 2000
        vl-threshold: 8.0
      balance-velocity:
        sensitivity: 2.0
        min-samples: 40
        vl-threshold: 8.0
      circular-payment:
        sensitivity: 1.5
        vl-threshold: 6.0
      lifetime-spike:
        sensitivity: 2.0
        vl-threshold: 4.0
  integrity:
    scan:
      interval-minutes: 30
      batch-size: 15
    checks:
      circulation-anomaly:
        min-samples: 50
        vl-threshold: 2.0
      # More people online and a wider margin before the carry review has an
      # opinion. It only ever logs, whatever the preset.
      carry-review:
        sensitivity: 2.0
        min-samples: 15
  automation:
    score-threshold: 75
    sustained-windows: 5
    min-samples-for-score: 150
    signal-alerts:
      interval-variance: 0.98
      periodicity: 0.95
    checks:
      # score-threshold above carries the leniency; a sensitivity on top would
      # push the line past 100 and the check would never fire.
      composite-score:
        min-samples: 150
        vl-threshold: 4.0
      # Three ignored prompts rather than one. Worth 0.85 each and they do not
      # decay, so this is reached by repetition instead of never.
      challenge-failed:
        vl-threshold: 2.5
      # Two separate mining sessions over the ceiling rather than one.
      break-speed:
        vl-threshold: 1.9
      interval-variance:
        min-samples: 150
        vl-threshold: 1.9
      periodicity:
        min-samples: 150
        vl-threshold: 1.9
  network:
    min-confidence: 75
```
