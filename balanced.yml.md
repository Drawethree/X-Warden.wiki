```yaml
# Balanced - the default preset.
#
# Conservative by design. Every statistical check alerts and none of them punish.
# These values are the same as the ones in the bundled warden.yml; this file
# exists so that switching away from balanced and back gets you the same server
# you started with.
modules:
  economy:
    audit:
      sample-rate: 200
      multiplier-ceiling: 1000000.0
    anomaly:
      velocity-population-min: 25
      expected-payout-tolerance-percent: 35
  automation:
    score-threshold: 70
    sustained-windows: 3
    min-samples-for-score: 60
  network:
    min-confidence: 60
```
