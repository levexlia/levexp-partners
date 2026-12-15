# levexp-partners

Static partner page for LEVEXp (Hebrew, RTL) and a small in-browser simulator.

## Strings mirrored from the game

Some Hebrew strings are copies of the game's i18n files and must be changed together with them:

| Here | Source in the game repo |
|---|---|
| `game/sim.html`: «מרכז לימוד» (map button, quest, `LOC.study`) | `apps/web/src/i18n/he.ts:108` (`places.study`) |
| `index.html`: «מרכז LEVEXp» | `apps/web/src/i18n/he.ts:111` (`places.center`) |
| `game/sim.html`: `LV_TITLES` | `apps/web/src/i18n/playText.ts:84` (`titles`, draft) |

Line numbers are as of December 2026; search by key if they move.
