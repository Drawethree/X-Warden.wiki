# Commands & Permissions

Aliases: `/xwarden`, `/warden`, `/wd`.

## Commands

| Command | Needs | What it does |
|---|---|---|
| `/xwarden` | `xwarden.admin` | the hub menu |
| `/xwarden resolve <id>` | `xwarden.admin` | mark one finding as handled so it leaves the flag list |
| `/xwarden flags [module]` | `xwarden.admin` | everything flagged, worst first |
| `/xwarden report <player>` | `xwarden.admin` | one screen: score, money, items, links, ledger |
| `/xwarden watch <player>` | `+ xwarden.watch` | audit every payout of theirs, live |
| `/xwarden audit <player>` | `+ xwarden.audit` | where their last payout came from, stage by stage |
| `/xwarden scan` | `+ xwarden.scan` | sweep every inventory for duplicates now |
| `/xwarden rollback <player> <time> [--apply]` | `+ xwarden.rollback` | balance reversal, dry-run by default |
| `/xwarden links [player]` | `+ xwarden.links` | accounts that look related |
| `/xwarden vl <player> [reset]` | `xwarden.admin` | violation levels |
| `/xwarden unfreeze <player>` | `xwarden.admin` | release a frozen player |
| `/xwarden calibrate [start\|status\|apply\|stop]` | `xwarden.admin` | measure the thresholds from your own players |
| `/xwarden preset <name>` | `xwarden.admin` | switch preset and reload |
| `/xwarden reload` | `xwarden.admin` | reload the configuration |
| `/xwarden verify <code>` | *(none)* | answer a verification prompt |
| `/xwarden help` | `xwarden.admin` | the command list, minus what your rank cannot run |

> The `+` rows need **`xwarden.admin` as well as** the node shown. The extra nodes narrow what an
> admin may do; they do not grant access on their own.

`/xwarden verify` deliberately needs no permission — it is what an ordinary player types to answer a
verification challenge, and a frozen player can still run it.

## Permissions

| Permission | Default | What it does |
|---|:--:|---|
| `xwarden.admin` | op | every staff command and menu |
| `xwarden.alerts` | op | **receives findings in chat.** Without this, nobody is told anything |
| `xwarden.watch` | op | audit one player's payouts in full, live |
| `xwarden.audit` | op | inspect where a payout came from |
| `xwarden.scan` | op | sweep every inventory on demand |
| `xwarden.rollback` | op | preview and apply a balance reversal |
| `xwarden.links` | op | view accounts that look related |
| `xwarden.bypass` | **false** | exempt from every check |
| `xwarden.bypass.<module>` | **false** | exempt from one module: `economy`, `integrity`, `automation`, `network` |

Give `xwarden.bypass` to staff and build accounts. A bypassed player is never reported.

> ⚠️ **A wildcard rank exempts you from everything.** If your owner rank has `*`, you hold
> `xwarden.bypass` and X-Warden will never report you — which looks exactly like the plugin being
> broken while you test it. Check with
> `/lp user <you> permission check xwarden.bypass`.

### Older permission names

X-Warden shipped as an X-Prison addon first. The older `xprison.warden.*` and `warden.*` spellings
are still honoured **wherever you have actually granted them**, so nobody has to edit a permission
file to upgrade. An alias you never granted is not treated as a grant.

## Actions

Each check has an `action` in `warden.yml`, and every statistical check ships on `ALERT`.

| Action | What happens |
|---|---|
| `LOG` | recorded and visible in `/xwarden flags`; nothing reaches chat |
| `ALERT` | staff holding `xwarden.alerts` are told, with a click-to-investigate link |
| `COMMAND` | runs the `commands:` list for that check, with `%player%` and `%uuid%` substituted |
| `FREEZE` | holds the player in place. Released by `/xwarden unfreeze`, by quitting, or by `actions.freeze-minutes` |
| `KICK` | removes them, with the check id in the reason |
| `BAN` | bans them |

An action only fires once the check's `vl-threshold` is reached. Until then it logs. A finding adds
its confidence as a fraction — a 90%-confident finding adds 0.9 — so a threshold of 3.0 needs roughly
three confident findings. `duplicate-item` is the exception at 0.9, so the very first duplicate acts.
