# Placeholders

Requires [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/). X-Warden registers
itself as `xwarden`.

| Placeholder | Value |
|---|---|
| `%xwarden_automation_score%` | 0–100, or 0 when not measured |
| `%xwarden_flags_total%` | flags ever raised against the player |
| `%xwarden_flags_<module>%` | flags from one module |
| `%xwarden_vl_<module>%` | current violation level for one module |
| `%xwarden_watched%` | whether staff are watching them |
| `%xwarden_preset%` | the active preset |

Valid module ids: `economy`, `integrity`, `automation`, `network`. An unknown id returns `0`.

> These are for **staff-facing** displays — a scoreboard on a staff-only world, a panel in a
> moderation menu. Showing a player their own automation score tells a macro user exactly how close
> they are to the threshold, which is the one audience you do not want to help calibrate.
