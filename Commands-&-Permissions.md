# Commands & Permissions

Aliases: `/xwarden`, `/warden`, `/wd`.

## Commands

| Command | Needs | What it does |
|---|---|---|
| `/xwarden` | `xwarden.admin` | the hub menu |
| `/xwarden flags [module] [--text]` | `xwarden.admin` | everything flagged, worst first. Repeats of the same check on the same player are one row, carrying the count |
| `/xwarden flag <id>` | `xwarden.admin` | open one finding, its measurements and what to do about it. The id is on every alert and every inbox row |
| `/xwarden report <player> [--text]` | `xwarden.admin` | one screen: score, money, items, links, ledger |
| `/xwarden watch [player]` | `+ xwarden.watch` | audit every payout of theirs, live; no name lists who is watched |
| `/xwarden audit <player>` | `+ xwarden.audit` | where their last payout came from, stage by stage |
| `/xwarden scan` | `+ xwarden.scan` | sweep every inventory for duplicates now |
| `/xwarden rollback <player> <time> [--apply]` | `+ xwarden.rollback` | balance reversal, dry-run by default |
| `/xwarden links [player]` | `+ xwarden.links` | accounts that look related |
| `/xwarden vl <player> [reset]` | `xwarden.admin` | violation levels |
| `/xwarden resolve <id>` | `xwarden.admin` | mark one finding as handled so it leaves the flag list |
| `/xwarden resolve <player> all` | `xwarden.admin` | mark every open finding on a player as handled |
| `/xwarden freeze <player> [duration]` | `+ xwarden.freeze` | hold a player still while you walk over |
| `/xwarden unfreeze <player>` | `+ xwarden.freeze` | release a frozen player |
| `/xwarden frozen` | `+ xwarden.freeze` | who is frozen right now |
| `/xwarden status` | `xwarden.admin` | what Warden can see on this server |
| `/xwarden webhook [player]` | `xwarden.admin` | post a sample finding to Discord, so the embed can be seen without waiting for a real one |
| `/xwarden punish <player> <preset> [reason]` | `+ xwarden.punish` | apply a punishment preset (see [Punishments](Punishments)) |
| `/xwarden unpunish <id> [reason]` | `+ xwarden.punish.lift` | lift a punishment early |
| `/xwarden history <player>` | `+ xwarden.history` | a player's punishments and staff notes |
| `/xwarden note <player> <text>` | `+ xwarden.note` | write a staff note on a player |
| `/xwarden quarantine [player \| restore <id>]` | `+ xwarden.quarantine` | items X-Warden took out of play; restore one |
| `/xwarden unstamp` | `+ xwarden.quarantine` | strip Warden's identity off a kit/shop/crate template in your hand |
| `/xwarden template [list \| confirm <uid> \| reject <uid> \| forget <uid>]` | `+ xwarden.quarantine` | identities seen in enough hands to look like a template: give the verdict, or take one back |
| `/xwarden vulns` | `xwarden.admin` | installed plugins with known dupes (see [Plugin Vulnerabilities](Plugin-Vulnerabilities)) |
| `/xwarden sus <player>` | `xwarden.admin` | what other anticheats flagged them for (see [External Anticheats](External-Anticheats)) |
| `/xwarden export <player> [days]` | `+ xwarden.export` | write the whole case to a file |
| `/xwarden alerts [on\|off]` | *(the alerts node)* | quieten your own alerts |
| `/xwarden calibrate [start\|status\|apply\|stop]` | `xwarden.admin` | measure the thresholds from your own players |
| `/xwarden preset [name]` | `xwarden.admin` | switch preset and reload; with no name, which preset is running and which are installed |
| `/xwarden reload` | `xwarden.admin` | reload the configuration |
| `/xwarden addons` | `xwarden.admin` | what is loaded from `plugins/X-Warden/addons/`, and whether it is running |
| `/xwarden addons enable\|disable <name>` | `xwarden.admin` | start or stop one without unloading it |
| `/xwarden addons unload <name>` | `xwarden.admin` | stop it **and let go of its jar**, so the file can be replaced |
| `/xwarden addons load <file>.jar` | `xwarden.admin` | load a jar you have just dropped in, without a restart |
| `/xwarden verify <code>` | *(none)* | answer a verification prompt |
| `/xwarden help [page]` | none | the command list, a page at a time, minus what your rank cannot run. Answered for anybody, so a moderator holding only `xwarden.alerts` has a route forward |

> The `+` rows need **`xwarden.admin` as well as** the node shown. The extra nodes narrow what an
> admin may do; they do not grant access on their own.

`/xwarden alerts` needs only the alerts permission, not `xwarden.admin`: a moderator who hears
findings should be able to quieten them without an owner taking the node away and remembering to
give it back. The setting lasts until they log out.

**`--text` on `flags` and `report`** prints the same thing as plain text instead of opening a menu.
The console and anything driving the server from a web panel get it automatically, because a menu
needs a screen to draw on.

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
| `xwarden.freeze` | op | hold a player still, and see who is frozen |
| `xwarden.export` | op | write a case file on one player to disk |
| `xwarden.punish` | op | apply a punishment preset to a player |
| `xwarden.punish.lift` | op | lift a punishment early |
| `xwarden.history` | op | read a player's punishment history and staff notes |
| `xwarden.note` | op | write a staff note on a player |
| `xwarden.quarantine` | op | list and restore items X-Warden took out of play; `/xwarden unstamp` and `/xwarden template` |
| `xwarden.bypass` | **false** | exempt from every check |
| `xwarden.bypass.<module>` | **false** | exempt from one module: `economy`, `integrity`, `automation`, `network`, `client` — the last for staff testing a modded client |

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
| `PUNISH` | applies the punishment preset named on the check (`preset:`), stepping up its ladder the way a staff member would; a check with no preset alerts and does nothing more |
| `FREEZE` | holds the player in place. Released by `/xwarden unfreeze`, by quitting, or by `actions.freeze-minutes` (which now ships in `warden.yml`) |
| `KICK` | removes them, with the check id in the reason |
| `BAN` | bans them |

An action only fires once the check's `vl-threshold` is reached. Until then it logs. A finding adds
its confidence as a fraction — a 90%-confident finding adds 0.9 — so a threshold of 3.0 needs roughly
three confident findings. `duplicate-item` (0.9) and `cheat-client` (0.9) are the exceptions, so the
very first finding of either acts — they are proof and a statement, not statistics. Every pairing
that ships is reachable, and a `[tuning]` line in the console names any check your own edit has
tuned out of reach.
