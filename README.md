# levexp-partners

Static partner page for LEVEXp (Hebrew, RTL) and a small in-browser simulator.

Parents and partners: `parents.html`. The page describes the game as it is in the LEVEXp repo, and marks parent accounts and adult mentors as planned. The contact form on the home page follows the site language: Hebrew or Russian.

## Strings mirrored from the game

Some Hebrew strings are copies of the game's i18n files and must be changed together with them:

| Here | Source in the game repo |
|---|---|
| `game/sim.html`: «מרכז לימוד» (map button, quest, `LOC.study`) | `apps/web/src/i18n/he.ts:108` (`places.study`) |
| `index.html`: «מרכז לימוד» (landing map place) | `apps/web/src/i18n/he.ts:108` (`places.study`) |
| `index.html`: «מרכז LEVEXp» | `apps/web/src/i18n/he.ts:111` (`places.center`) |
| `game/sim.html`: `LV_TITLES` | `apps/web/src/i18n/playText.ts:84` (`titles`, draft) |

The name «מרכז לימוד» is still open (a native speaker may prefer «מרכז לימודים»); change it in all places at once.
The generic phrase «מרכז לימוד» in the partner package text (index.html, «מקום ממותג במפה») is a partner type, not a mirror.

Line numbers are as of December 2026; search by key if they move.
