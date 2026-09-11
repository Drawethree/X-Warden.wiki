```yaml
# Strict - tighter thresholds and shorter patience.
#
# Worth running only after balanced has been quiet on your own server for a
# while. Nothing here punishes on its own either: raising the action on a check
# is always a deliberate edit in warden.yml, never something a preset does for
# you.
modules:
  economy:
    audit:
      sample-rate: 50
      multiplier-ceiling: 50000.0
    anomaly:
      velocity-population-min: 15
      expected-payout-tolerance-percent: 20
    checks:
      multiplier-mismatch:
        sensitivity: 0.7
        vl-threshold: 2.0
      income-per-block:
        sensitivity: 0.7
        min-samples: 250
        vl-threshold: 1.5
      balance-velocity:
        sensitivity: 0.7
        min-samples: 15
        vl-threshold: 1.5
      circular-payment:
        sensitivity: 0.8
        vl-threshold: 0.9
      lifetime-spike:
        sensitivity: 0.8
        vl-threshold: 0.9
  integrity:
    scan:
      interval-minutes: 5
      batch-size: 40
    lag:
      tps-threshold: 18.5
    checks:
      circulation-anomaly:
        min-samples: 2
        vl-threshold: 0.9
      # A tighter carry review that works with a smaller crowd online. It still
      # only ever logs; raising that is a deliberate edit in warden.yml.
      carry-review:
        sensitivity: 0.8
        min-samples: 6
  automation:
    score-threshold: 50
    sustained-windows: 2
    min-samples-for-score: 40
    analysis-interval-seconds: 20
    signal-alerts:
      interval-variance: 0.90
      periodicity: 0.85
    checks:
      # score-threshold above carries the strictness; a sensitivity under 1.0 on
      # top of it would flag a person concentrating.
      composite-score:
        min-samples: 40
        vl-threshold: 1.2
      # 0.85 a time, so anything above that is never reached.
      challenge-failed:
        vl-threshold: 0.8
      interval-variance:
        min-samples: 40
        vl-threshold: 0.9
      periodicity:
        min-samples: 40
        vl-threshold: 0.9
  network:
    min-confidence: 50
```
