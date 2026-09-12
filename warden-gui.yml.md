```yaml
# =============================================================================
#  X-Warden menus
#
#  This file, with every key explained, is also on the wiki:
#  https://github.com/Drawethree/X-Warden/wiki/warden-gui.yml
# =============================================================================
#  Names and lore are MiniMessage. Item options on every entry:
#
#    material           any Bukkit material name
#    name               the item name
#    lore               a list of lines
#    slot / slots       where it goes; a single slot or a list
#    custom_model_data  for resource packs
#    glow               true to add the enchant shimmer
#    head-texture       a base64 texture, for PLAYER_HEAD
#    head-owner         a uuid placeholder such as %uuid%, for a PLAYER_HEAD
#                       showing that player's own face. Ignored if head-texture is set.
#
#  Set slot: -1 to hide a button rather than deleting the entry - a deleted
#  entry falls back to the bundled one.
#
#  The line %entries% in a lore list is replaced by whatever the menu has to say
#  there: the evidence, the ledger, the linked accounts. Delete it and that
#  content is not shown.
#
#  Slots are checked at startup. A collision or a slot past the end of the menu
#  is named in the console.
#
#  A menu's text: block holds the lines it writes into lore itself - a ledger
#  row, a reading, an empty-panel notice - with the placeholders each line can
#  use named beside it. Every word staff see on a menu is in this file.
# =============================================================================

menus:

  hub:
    title: "<dark_red>Warden"
    rows: 3
    text:
      # One line per module: %module% %state%
      module-line: "<gray>%module%: %state%"
      module-running: "<green>running"
      module-off: "<red>off"
      # %preset%
      preset-line: "<gray>Preset: <white>%preset%"
    items:
      filler:
        enabled: true
        material: BLACK_STAINED_GLASS_PANE
        name: " "
      inbox:
        material: WRITABLE_BOOK
        slot: 10
        name: "<red><bold>Flags"
        lore:
          - "<gray>Everything flagged, worst first."
          - ""
          - "<gray>Findings recorded: <white>%flags%"
          - ""
          - "<yellow>Click to open."
      links:
        material: PLAYER_HEAD
        slot: 12
        name: "<red><bold>Linked accounts"
        lore:
          - "<gray>Accounts that look related."
          - ""
          - "<yellow>For a person to judge."
          - "<yellow>Warden never acts on this."
          - ""
          - "<yellow>Click to open."
      scan:
        material: SPYGLASS
        slot: 16
        name: "<red><bold>Scan for duplicates"
        lore:
          - "<gray>Sweep every inventory, ender chest"
          - "<gray>and registered container now."
          - ""
          - "<yellow>Click to run."
      # Who is being held still right now, so a moderator who froze somebody and got
      # distracted has one place that says so. A freeze also ends when they quit.
      frozen:
        material: PACKED_ICE
        slot: 14
        name: "<aqua><bold>Frozen right now <dark_gray>(%count%)"
        lore:
          - "%entries%"
          - ""
          - "<yellow>Click to refresh."
      modules:
        material: COMPARATOR
        slot: 22
        name: "<gray><bold>Modules"
        lore:
          - "%entries%"
      close:
        material: BARRIER
        slot: 26
        name: "<red>Close"

  inbox:
    title: "<dark_red>Warden <dark_gray>| <gray>Flags (%filter%)"
    rows: 6
    text:
      # What %resolved% becomes on a row: %by% %ago%
      handled-by: "<green>handled by %by%, %ago%"
      not-handled: "<gray>not handled yet"
      # A reading that looks wrong: %label% %value% %verdict%
      reading-line: "<gray>%label%: <white>%value% <dark_gray>(%verdict%)"
      # A plain fact, shown when nothing looked wrong: %label% %value%
      fact-line: "<gray>%label%: <white>%value%"
    # The checks that report again while somebody is still doing it raise a finding
    # every analysis window, so one macro miner is hundreds of rows and everybody
    # else drops off the end of the list. Repeats of the same check on the same
    # player are shown as one row carrying the count instead, and marking that row
    # handled deals with all of them. Set this to false for one row per finding.
    group-repeats: true
    flag-slots:
      - 10
      - 11
      - 12
      - 13
      - 14
      - 15
      - 16
      - 19
      - 20
      - 21
      - 22
      - 23
      - 24
      - 25
      - 28
      - 29
      - 30
      - 31
      - 32
      - 33
      - 34
    items:
      # Drawn while the query behind this screen runs. Without it the menu opens on
      # a box of grey glass for a tick or two and reads as broken.
      loading:
        material: LIGHT_GRAY_STAINED_GLASS_PANE
        slot: 4
        name: "<gray>Reading..."
      # Drawn instead of the rows when there is nothing to show. A fresh install
      # would otherwise open on a box of grey glass with no explanation.
      empty:
        material: PAPER
        slot: 22
        name: "<green>Nothing flagged"
        lore:
          - "<gray>Warden has raised no findings"
          - "<gray>under this filter."
          - ""
          - "<dark_gray>On a new install several checks stay"
          - "<dark_gray>quiet for the first day while they"
          - "<dark_gray>gather enough data to have an opinion."
      filler:
        enabled: true
        material: BLACK_STAINED_GLASS_PANE
        name: " "
      flag:
        # Warden colours this row by how serious the finding is; the material
        # below is only the fallback if that colour is unavailable.
        material: PAPER
        # custom_model_data: 2001
        name: "%severity_colour%%severity_symbol% <white>%player% <dark_gray>| <gray>%check%"
        lore:
          - "<gray>%summary%"
          - ""
          - "%entries%"
          - ""
          - "%repeat%"
          - "<dark_gray>#%id% - %severity% - %confidence%% sure - %time%"
          - "<dark_gray>Warden did: %action%"
          - "%resolved%"
          - ""
          - "<yellow>Click for the evidence and what to do."

      filter:
        material: HOPPER
        slot: 48
        name: "<gray>Filter: <white>%filter%"
        lore:
          - "%truncated%"
          - ""
          - "<yellow>Click to cycle through the modules."
      # Findings a staff member has marked as handled leave the inbox. This is
      # how they get back to them.
      resolved-filter:
        material: LIME_DYE
        slot: 47
        name: "<gray>Showing: <white>%showing%"
        lore:
          - "<gray>Handled findings leave this list so"
          - "<gray>staff can work through what is left."
          - ""
          - "<yellow>Click to show or hide them."
      # Worst first is the default, but somebody clearing a backlog wants the newest
      # first and somebody investigating one person wants their rows together.
      sort:
        material: COMPARATOR
        slot: 46
        name: "<gray>Order: <white>%sort%"
        lore:
          - "<yellow>Click to change the order."
      previous-page:
        material: ARROW
        slot: 45
        name: "<gray>« Previous <dark_gray>(page %page% of %pages%)"
      next-page:
        material: ARROW
        slot: 53
        name: "<gray>Next » <dark_gray>(page %page% of %pages%)"
      back:
        material: BARRIER
        slot: 49
        name: "<red>Back"

  report:
    title: "<dark_red>Warden <dark_gray>| <gray>%player%"
    rows: 6
    text:
      # What %score% and %session% read as when there is nothing to measure.
      score-not-measured: "not measured"
      session-none: "none"
      # %score% while they are offline and only a recorded score is left: %ago%
      score-last-seen: "last seen %ago%"
      # One line per signal: %colour% %label% %bar% %verdict%, then the reading
      # and what ordinary players read on it.
      signal-line: "%colour%%label% <dark_gray>[%colour%%bar%<dark_gray>] %verdict%"
      signal-observed: "  <gray>%observed%"
      signal-typical: "  <dark_gray>people: %typical%"
      automation-empty:
        - "<gray>Not enough mining recorded to score yet."
        - "<dark_gray>A score needs a few hundred blocks in one session."
      # Above the last recorded score when they are not mining now: %ago%
      automation-history-note: "<dark_gray>Not mining now. This is what was recorded %ago%."
      # A recorded reading: %label% %verdict%, then %value%
      history-reading: "<gray>%label% <dark_gray>- %verdict%"
      history-value: "  <gray>%value%"
      # One ledger row: %ago% %sign% %amount% %currency% %cause%
      ledger-line: "<gray>%ago% <white>%sign%%amount% %currency% <dark_gray>(%cause%)"
      ledger-empty: "<gray>No individual transactions in the last hour."
      # One line per currency with a level: %currency% %level%
      currency-level: "<gray>%currency%: <white>level %level%"
      economy-click: "<yellow>Click for a currency-by-currency breakdown."
      # One integrity finding: %ago% %check% %confidence%, then %summary%
      integrity-line: "<gray>%ago% <white>%check% <dark_gray>(%confidence%%)"
      integrity-summary: "  <dark_gray>%summary%"
      integrity-empty: "<gray>No item integrity findings."
      integrity-click: "<yellow>Click to see what was duplicated, and where."
      # One linked account: %name% %confidence% %signals%
      links-line: "<gray>%name% <dark_gray>- <white>%confidence%% <gray>(%signals%)"
      links-empty: "<gray>No linked accounts above the confidence floor."
      links-judgement: "<yellow>Staff judgement only. Warden never acts on this."
      links-click: "<yellow>Click to open the linked accounts."
      # One line per module on the flag history button: %module% %count%
      flags-line: "<gray>%module%: <white>%count%"
      flags-never: "<gray>Never flagged."
    items:
      filler:
        enabled: true
        material: BLACK_STAINED_GLASS_PANE
        name: " "
      loading:
        material: LIGHT_GRAY_STAINED_GLASS_PANE
        slot: 4
        name: "<gray>Reading..."
      automation:
        material: CLOCK
        slot: 11
        name: "<red><bold>Mining rhythm"
        lore:
          - "<gray>Score: <white>%score%<gray>/100"
          - "<gray>Breaks measured: <white>%samples%"
          - "<gray>Session: <white>%session%"
          - ""
          - "%entries%"
          - ""
          - "<yellow>A reason to look, not a verdict."
      economy:
        material: GOLD_INGOT
        slot: 12
        name: "<red><bold>Money"
        lore:
          - "<gray>Violation level: <white>%vl% <gray>across <white>%currencies% <gray>currencies"
          - ""
          - "<gray>Last hour:"
          - "%entries%"
      integrity:
        material: CHEST
        slot: 13
        name: "<red><bold>Items"
        lore:
          - "%entries%"
      links:
        material: PLAYER_HEAD
        head-owner: "%uuid%"
        slot: 14
        name: "<red><bold>Linked accounts"
        lore:
          - "%entries%"
      flags:
        material: WRITABLE_BOOK
        slot: 15
        name: "<red><bold>Flag history"
        lore:
          - "%entries%"
          - ""
          - "<yellow>Click for the inbox."
      reset-vl:
        material: LIME_DYE
        slot: 42
        name: "<green>Clear violation levels"
        lore:
          - "<gray>Sets every level for this player"
          - "<gray>back to zero. The flags themselves"
          - "<gray>stay in the history."
          - "<red>There is no undo."
          - ""
          - "%armed%"
      freeze:
        material: PACKED_ICE
        slot: 29
        name: "<aqua>%freeze_verb% %player%"
        lore:
          - "<gray>%freeze_state%"
          - ""
          - "<gray>Holds them where they are so you can"
          - "<gray>look before they walk off."
          - ""
          - "<dark_gray>A freeze also ends when they quit."
          - ""
          - "<yellow>Click to freeze or release."
      punish:
        material: IRON_SWORD
        slot: 31
        name: "<red><bold>Punish %player%"
        lore:
          - "<gray>Every preset from warden-punishments.yml,"
          - "<gray>with the step that would apply next."
          - ""
          - "<yellow>Click to choose. Nothing is applied"
          - "<yellow>until you confirm a preset."
      history:
        material: BOOK
        slot: 33
        name: "<white>Punishment history"
        lore:
          - "<gray>Everything ever applied to %player%,"
          - "<gray>and the notes staff left."
          - ""
          - "<yellow>Click to open."
      quarantine:
        material: ENDER_CHEST
        slot: 38
        name: "<white>Quarantine"
        lore:
          - "<gray>Items X-Warden took out of %player%'s"
          - "<gray>inventory: <white>%held% <gray>held"
          - ""
          - "<yellow>Click to see them, or hand one back."
      resolve-all:
        material: LIME_CONCRETE
        slot: 40
        name: "<green>Mark everything handled"
        lore:
          - "<gray>Open findings: <white>%open%"
          - ""
          - "<gray>Takes every open finding on this player"
          - "<gray>out of the flag list at once."
          - ""
          - "<gray>They stay in the player's history."
          - ""
          - "<yellow>Click once to check, again to confirm."
      back:
        material: BARRIER
        slot: 49
        name: "<red>Back"

  evidence:
    title: "<dark_red>Evidence <dark_gray>| <gray>%check%"
    rows: 5
    text:
      # The first line of the summary: %colour% %symbol% %severity% %confidence%
      summary-line: "%colour%%symbol% %severity% <dark_gray>(%confidence%% confident)"
      # The summary sentence, wrapped: %line%
      summary-text: "<gray>%line%"
      no-evidence: "No evidence was recorded."
      # %ago%
      seen: "<gray>Seen <white>%ago%"
      # %action%
      did: "<gray>Warden did: <white>%action%"
      # %by% %ago%
      handled-by: "<green>Handled by %by% <dark_gray>%ago%"
      readings-none: "<gray>No readings were recorded for this finding."
      # A plain fact: %label% %value%
      reading-fact: "<gray>%label%: <white>%value%"
      # An interpreted reading: %colour% %label% %verdict%, then %value%, then
      # what ordinary players read on it.
      reading-line: "%colour%%label% <dark_gray>- %verdict%"
      reading-value: "  <white>%value%"
      reading-typical: "  <dark_gray>ordinary players: %typical%"
      # What %resolved% reads as on the buttons: %by%
      resolved-by: "handled by %by%"
      resolved-not: "not handled yet"
    items:
      filler:
        enabled: true
        material: BLACK_STAINED_GLASS_PANE
        name: " "
      summary:
        material: PAPER
        # custom_model_data: 1001
        slot: 4
        name: "%severity_colour%%severity_symbol% <white>%player% <dark_gray>| <gray>%check%"
        lore:
          - "%entries%"
          - ""
          - "<dark_gray>Flag #%id% <dark_gray>- reopen it later with /xwarden flag %id%"
      readings:
        material: SPYGLASS
        # custom_model_data: 1002
        slot: 11
        name: "<white><bold>What Warden measured"
        lore:
          - "%entries%"
          - ""
          - "<dark_gray>Each line shows what this player did"
          - "<dark_gray>next to what ordinary players do."
      guidance:
        material: OAK_SIGN
        # custom_model_data: 1003
        slot: 15
        name: "<yellow><bold>What to do next"
        lore:
          - "%entries%"
          - ""
          - "<dark_gray>Reword this in warden-messages.yml"
      player:
        material: PLAYER_HEAD
        # custom_model_data: 1004
        head-owner: "%uuid%"
        slot: 28
        name: "<white>Full report on %player%"
        lore:
          - "<gray>Mining rhythm, money, items and linked"
          - "<gray>accounts, all on one screen."
          - ""
          - "<yellow>Click to open."
      teleport:
        material: ENDER_PEARL
        # custom_model_data: 1005
        slot: 29
        name: "<white>Go to %player%"
        lore:
          - "<gray>They are currently <white>%online%<gray>."
          - ""
          - "<gray>Nothing beats watching somebody mine for"
          - "<gray>a minute before deciding."
          - ""
          - "<yellow>Click to teleport."
      # Holds them still while you walk over. A freeze ends when they quit and
      # after actions.freeze-minutes, and it is not a punishment.
      freeze:
        material: PACKED_ICE
        # custom_model_data: 1010
        slot: 30
        name: "<aqua>%freeze_verb% %player%"
        lore:
          - "<gray>%freeze_state%"
          - ""
          - "<gray>Holds them where they are so you can"
          - "<gray>look before they walk off. They can"
          - "<gray>still answer a verification prompt."
          - ""
          - "<dark_gray>A freeze also ends when they quit."
          - ""
          - "<yellow>Click to freeze or release."
      watch:
        material: ENDER_EYE
        # custom_model_data: 1006
        slot: 31
        name: "<white>Watch %player%"
        lore:
          - "<gray>Audits every payout of theirs in full"
          - "<gray>instead of sampling, and reports it live."
          - ""
          - "<yellow>Click to turn watching on or off."
      # Marks this one finding as dealt with. It leaves the inbox, so staff can
      # work through what is left instead of re-reading the same rows.
      resolve:
        material: LIME_CONCRETE
        # custom_model_data: 1009
        slot: 32
        name: "<green>Mark as resolved"
        lore:
          - "<gray>Takes this finding out of the flag list"
          - "<gray>and records who dealt with it."
          - ""
          - "<gray>Findings behind this row: <white>%count%"
          - "<gray>Resolving it handles all of them."
          - ""
          - "<gray>They stay in the player's history, and in"
          - "<gray>the list once you switch resolved back on."
          - ""
          - "<yellow>Click when you are done with it."
      clear-level:
        material: LIME_DYE
        # custom_model_data: 1007
        slot: 34
        name: "<green>Clear violation levels"
        lore:
          - "<gray>Clears this player's violation levels, so"
          - "<gray>an old finding stops counting towards the"
          - "<gray>next one."
          - ""
          - "<gray>The findings themselves stay in the history."
          - "<red>There is no undo."
          - ""
          - "%armed%"
      # Stepping through the list without going back to it every time. Both are
      # hidden at the ends of the list.
      previous-flag:
        material: SPECTRAL_ARROW
        slot: 38
        name: "<gray>Previous finding <dark_gray>(%position% of %total%)"
        lore:
          - "<yellow>Click for the one above this in the list."
      next-flag:
        material: SPECTRAL_ARROW
        slot: 42
        name: "<gray>Next finding <dark_gray>(%position% of %total%)"
        lore:
          - "<yellow>Click for the one below this in the list."
      punish:
        material: IRON_SWORD
        slot: 33
        name: "<red><bold>Punish %player%"
        lore:
          - "<gray>Choose a preset from warden-punishments.yml."
          - "<gray>This finding (#%id%) is recorded with it."
          - ""
          - "<yellow>Click to choose. Nothing is applied"
          - "<yellow>until you confirm a preset."
      back:
        material: BARRIER
        # custom_model_data: 1008
        slot: 40
        name: "<red>Back to flags"

  # Every currency a player has moved or been flagged on, opened from the money
  # panel of their report.
  currencies:
    title: "<dark_red>Warden <dark_gray>| <gray>%player%'s money"
    rows: 5
    currency-slots: [10, 11, 12, 13, 14, 15, 16, 19, 20, 21, 22, 23, 24, 25]
    items:
      filler:
        enabled: true
        material: BLACK_STAINED_GLASS_PANE
        name: " "
      currency:
        material: GOLD_INGOT
        name: "<gold>%currency%"
        lore:
          - "<gray>Violation level: <white>%level%"
          - ""
          - "<gray>In the last hour:"
          - "<gray>  In: <green>+%credited%"
          - "<gray>  Out: <red>-%debited%"
          - "<gray>  Net: <white>%net%"
          - "<dark_gray>  %entries% transactions"
          - ""
          - "<yellow>Click for detail"
      summary:
        material: BOOK
        slot: 40
        name: "<red>Across all currencies"
        lore:
          - "<gray>Currencies seen: <white>%currencies%"
          - "<gray>Total violation level: <white>%vl%"
          - ""
          - "<dark_gray>Levels are counted per currency, so"
          - "<dark_gray>laundering tokens does not build a"
          - "<dark_gray>level against money earned honestly."
      loading:
        material: LIGHT_GRAY_STAINED_GLASS_PANE
        slot: 4
        name: "<gray>Reading..."
      previous-page:
        material: ARROW
        slot: 39
        name: "<gray>« Previous <dark_gray>(page %page% of %pages%)"
      next-page:
        material: ARROW
        slot: 41
        name: "<gray>Next » <dark_gray>(page %page% of %pages%)"
      empty:
        material: PAPER
        slot: 22
        name: "<green>No money movement"
        lore:
          - "<gray>Nothing has moved and nothing has"
          - "<gray>been flagged in the last hour."
      back:
        material: BARRIER
        slot: 36
        name: "<red>Back"

  # One currency on its own.
  currency-detail:
    title: "<dark_red>Warden <dark_gray>| <gray>%currency%"
    rows: 5
    text:
      # One ledger row: %ago% %sign% %amount% %cause%
      ledger-line: "<gray>%ago% <white>%sign%%amount% <dark_gray>(%cause%)"
      ledger-empty: "<gray>Nothing moved in the last hour."
      # One finding: %ago% %check% %confidence%
      flag-line: "<gray>%ago% <white>%check% <dark_gray>(%confidence%%)"
      flags-empty: "<gray>Nothing flagged against this currency."
      # One check with a level: %check% %level%
      level-line: "<gray>%check%: <white>%level%"
      levels-empty: "<gray>No violation level against this currency."
    items:
      filler:
        enabled: true
        material: BLACK_STAINED_GLASS_PANE
        name: " "
      loading:
        material: LIGHT_GRAY_STAINED_GLASS_PANE
        slot: 4
        name: "<gray>Reading..."
      ledger:
        material: PAPER
        slot: 11
        name: "<red>Transactions"
        lore:
          - "<gray>The last hour of <white>%currency%<gray>."
      flags:
        material: REDSTONE
        slot: 13
        name: "<red>Findings"
        lore:
          - "<gray>Flagged against <white>%currency%<gray>."
      levels:
        material: BLAZE_POWDER
        slot: 15
        name: "<red>Violation level: <white>%vl%"
        lore:
          - "<gray>Per check, for this currency only."
      back:
        material: BARRIER
        slot: 36
        name: "<red>Back"

  links:
    title: "<dark_red>Warden <dark_gray>| <gray>Linked accounts"
    rows: 6
    link-slots:
      - 10
      - 11
      - 12
      - 13
      - 14
      - 15
      - 16
      - 19
      - 20
      - 21
      - 22
      - 23
      - 24
      - 25
      - 28
      - 29
      - 30
      - 31
      - 32
      - 33
      - 34
    items:
      # Drawn while the query behind this screen runs. Without it the menu opens on
      # a box of grey glass for a tick or two and reads as broken.
      loading:
        material: LIGHT_GRAY_STAINED_GLASS_PANE
        slot: 4
        name: "<gray>Reading..."
      empty:
        material: PAPER
        slot: 22
        name: "<green>No linked accounts"
        lore:
          - "<gray>Nothing has correlated above the"
          - "<gray>confidence floor in warden.yml."
          - ""
          - "<dark_gray>Warden never acts on this by itself."
      filler:
        enabled: true
        material: BLACK_STAINED_GLASS_PANE
        name: " "
      link:
        material: PLAYER_HEAD
        head-owner: "%uuid%"
        name: "<red>%first% <dark_gray>+ <red>%second%"
        lore:
          - "<gray>Confidence: <white>%confidence%%"
          - "<gray>Because: <white>%signals%"
          - "<gray>Worked out: <white>%time%"
          - ""
          - "<yellow>Warden never acts on this."
          - "<yellow>Click for %first%<yellow>, right-click for %second%<yellow>."
      previous-page:
        material: ARROW
        slot: 45
        name: "<gray>« Previous <dark_gray>(page %page% of %pages%)"
      next-page:
        material: ARROW
        slot: 53
        name: "<gray>Next » <dark_gray>(page %page% of %pages%)"
      back:
        material: BARRIER
        slot: 49
        name: "<red>Back"

  # Every punishment preset, one item each. Nothing is pre-selected; a click
  # shows the step that applies next, a second click applies it.
  punish:
    title: "<dark_red>Punish <dark_gray>| <gray>%player%"
    rows: 6
    items:
      filler:
        enabled: true
        material: BLACK_STAINED_GLASS_PANE
        name: " "
      # One per preset. The material comes from the preset; %name% %reason%
      # %next% %prior% %armed% are filled in, and the ladder is appended.
      preset:
        material: PAPER
        slots: [10, 11, 12, 13, 14, 15, 16, 19, 20, 21, 22, 23, 24, 25, 28, 29, 30, 31, 32, 33, 34]
        name: "%name%"
        lore:
          - "%entries%"
          - ""
          - "<dark_gray>Reason: <gray>%reason%"
          - ""
          - "%armed%"
      empty:
        material: BARRIER
        slot: 40
        name: "<red>No presets"
        lore:
          - "<gray>warden-punishments.yml defines none."
      back:
        material: BARRIER
        slot: 49
        name: "<red>Back"

  # Punishments and notes on one player. An active row lifts on a second click.
  history:
    title: "<dark_red>History <dark_gray>| <gray>%player%"
    rows: 6
    items:
      filler:
        enabled: true
        material: BLACK_STAINED_GLASS_PANE
        name: " "
      loading:
        material: LIGHT_GRAY_STAINED_GLASS_PANE
        slot: 4
        name: "<gray>Reading..."
      entry:
        material: PAPER
        active-material: RED_CONCRETE
        slots: [9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35]
        name: "<white>#%id% <gray>%punishment%"
        lore:
          - "<gray>%reason%"
          - "<dark_gray>%preset% step %step%, by %staff%, %when%"
          - "%state%"
          - "%entries%"
          - "%armed%"
      empty:
        material: LIME_CONCRETE
        slot: 44
        name: "<green>Nothing on record"
      notes:
        material: WRITABLE_BOOK
        slot: 40
        name: "<gold>Staff notes"
        lore:
          - "%entries%"
          - ""
          - "<dark_gray>Add one with /xwarden note <player> <text>"
      punish:
        material: IRON_SWORD
        slot: 42
        name: "<red>Punish %player%"
      back:
        material: BARRIER
        slot: 49
        name: "<red>Back"

  # Items taken out of play. A row hands back on a second click.
  quarantine:
    title: "<dark_red>Quarantine <dark_gray>| <gray>%player%"
    rows: 6
    items:
      filler:
        enabled: true
        material: BLACK_STAINED_GLASS_PANE
        name: " "
      loading:
        material: LIGHT_GRAY_STAINED_GLASS_PANE
        slot: 4
        name: "<gray>Reading..."
      # The material is the item's own where it can be shown.
      entry:
        material: CHEST
        slots: [9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44]
        name: "<white>#%id% <gray>%item%"
        lore:
          - "<gray>Taken from <white>%holder% <dark_gray>- %where%"
          - "<dark_gray>%reason%, %when%"
          - "%state%"
          - ""
          - "%armed%"
      empty:
        material: LIME_CONCRETE
        slot: 47
        name: "<green>Nothing in quarantine"
      back:
        material: BARRIER
        slot: 49
        name: "<red>Back"
```
