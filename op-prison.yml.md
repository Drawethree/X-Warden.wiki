```yaml
# OP prison - big numbers, maxed pickaxes, a full server.
#
# For a server where a rank multiplier, a booster, a skin and a global event
# stack into the thousands, where a maxed pickaxe breaks a block every tick,
# and where fifty people mining at once is a quiet evening. Everything below is
# tuned so that the ordinary shape of that server - a prestige jump, a gang
# pooling money, a grinder who mines for two hours without saying a word - is
# not what gets reported. Nothing here punishes on its own; every check still
# alerts, and staff decide.
#
# Switch to it with /xwarden preset op-prison. Anything you set in warden.yml
# yourself still wins over it.
modules:
  economy:
    audit:
      # The payout event fires thousands of times a second here. One in three
      # hundred is measured in full; /xwarden audit and watch always measure.
      sample-rate: 300
      # A legitimate stack of everything the server sells reaches the millions
      # on an OP economy. This is set to catch a stacking bug, not a whale.
      multiplier-ceiling: 100000000.0
    anomaly:
      # OP mines reset every few minutes, so the window follows the mine.
      window-minutes: 10
      # There are always enough people mining to compare against, so ask for
      # more of them before a peer check has an opinion.
      velocity-population-min: 30
      # Income per block spreads over orders of magnitude between a fresh
      # player and a prestige-fifty one. Three times the median is still
      # somebody in a better mine; the tolerance sits well above that.
      expected-payout-tolerance-percent: 200
      # Gangs pool and redistribute. Only the tightest loop is worth a look.
      max-payment-ring: 3
    checks:
      multiplier-mismatch:
        sensitivity: 1.5
      # At tick speed two thousand blocks is a couple of minutes, not a session.
      income-per-block:
        sensitivity: 1.5
        min-samples: 2000
        vl-threshold: 3.0
      balance-velocity:
        sensitivity: 1.5
        min-samples: 30
        vl-threshold: 3.0
      circular-payment:
        sensitivity: 1.5
        vl-threshold: 2.0
      # A prestige on an OP server can multiply income tenfold in an afternoon.
      # Five times everything ever earned, in one window, is still a spike.
      lifetime-spike:
        sensitivity: 5.0
        vl-threshold: 2.5
  integrity:
    scan:
      # More players, so a sweep reads more of them per tick and comes round
      # more often - a duplicated pickaxe on an OP server is the whole economy.
      interval-minutes: 10
      batch-size: 40
    checks:
      # Crates and kits hand out fingerprinted items in bulk here.
      circulation-anomaly:
        min-samples: 25
  automation:
    # Blocks arrive every tick, so a larger window costs seconds rather than
    # minutes and sees a longer pattern.
    sample-size: 300
    min-samples-for-score: 150
    baselines:
      # Two hours of silent grinding is an ordinary evening on a grind server.
      session-minutes: 120.0
    # The timing signals go quiet at tick speed (tick-floor-millis), so the
    # composite rests on the camera, the session and the movement. Ask for
    # more of it, for longer, before it counts.
    score-threshold: 70
    sustained-windows: 4
    signal-alerts:
      interval-variance: 0.97
      periodicity: 0.93
    checks:
      composite-score:
        min-samples: 150
        vl-threshold: 3.0
      interval-variance:
        min-samples: 150
      periodicity:
        min-samples: 150
  network:
    # On a full server two strangers join inside two minutes of each other all
    # evening long, so the window is shorter before that counts as together.
    join-correlation-seconds: 45
```
