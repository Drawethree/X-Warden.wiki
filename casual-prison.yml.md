```yaml
# Casual prison - human-speed mining, a modest economy, a smaller crowd.
#
# For a server where multipliers stack into the tens rather than the
# thousands, where a pickaxe takes a few swings per block, and where twenty
# people online is a good night. Mining at that pace leaves the timing signals
# with real data, and a smaller population means the peer checks have to be
# allowed to work with fewer people. Nothing here punishes on its own; every
# check still alerts, and staff decide.
#
# Switch to it with /xwarden preset casual-prison. Anything you set in
# warden.yml yourself still wins over it.
modules:
  economy:
    audit:
      # Fewer payouts, so more of them can be measured in full.
      sample-rate: 100
      # A rank, a booster, an event and a skin together reach a few dozen on a
      # casual economy. Ten thousand catches a stacking bug without ever
      # touching a well-equipped player.
      multiplier-ceiling: 10000.0
    anomaly:
      # Mines reset slower and sessions run longer, so the window is wider.
      window-minutes: 20
      # A peer check needs a crowd, and this server is smaller: twelve people
      # measured is enough to have an opinion, at the cost of a noisier one.
      velocity-population-min: 12
      # Income per block sits closer together across the server, so the
      # tolerance can be tighter than an OP server's without catching the
      # first player to reach a new mine.
      expected-payout-tolerance-percent: 60
    checks:
      # A few hundred blocks is a real stretch of mining at this pace.
      income-per-block:
        min-samples: 300
      balance-velocity:
        min-samples: 12
      # Ranking up doubles or triples income here, not tenfold. Twice
      # everything ever earned, in one window, is worth a look.
      lifetime-spike:
        sensitivity: 2.0
  automation:
    # At a few swings per block, eighty breaks is a couple of minutes of
    # mining - long enough to tell a rhythm from a burst.
    min-samples-for-score: 80
    baselines:
      # Forty-five minutes without a word is where silence starts to read as
      # a machine, on a server where people chat.
      session-minutes: 45.0
    checks:
      composite-score:
        min-samples: 80
      interval-variance:
        min-samples: 80
      periodicity:
        min-samples: 80
  network:
    # A smaller server, so joining within two minutes of each other means
    # more than it does on a full one.
    join-correlation-seconds: 120
```
