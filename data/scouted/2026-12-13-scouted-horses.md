# Scouted Horses — Sun 13 Dec 2026

Generated 2026-12-12. Covers Flat races in UK, Ireland, France, USA on Sunday 13 December 2026 only.

## News

**UK**
- No Flat racing anywhere in the UK today — Carlisle, Southwell and Wincanton are all Jumps/National Hunt fixtures, so UK coverage this cycle is USA-only by default.

**Ireland**
- No Flat racing in Ireland today either — Navan's Sunday card is a Jumps/National Hunt fixture (its "Flat race" is an NH Flat race/bumper for jumps-bred horses, which falls under Jumps scope, not Flat).

**France**
- No French raceday found for today — Deauville's all-weather meeting ran Friday 11 Dec and doesn't resume until Monday 21 Dec, and the Cagnes-sur-Mer winter meeting running concurrently is trot and jumps, not Flat.

**USA**
- Todd Pletcher's Jackson Hole — a once-unbeaten Kentucky Derby-trail colt who ran sixth in this year's Grade 2 Fountain of Youth — drops into Sunday's allowance optional claiming race at Gulfstream Park; otherwise it's a routine claiming-heavy Sunday at both Gulfstream Park and Belmont Park with no stakes races on either card.

## Top Tier

| Horse | Trainer | Jockey | Track | Country | Race Time (Irish) | Odds | Notes |
|---|---|---|---|---|---|---|---|
| Stock Rising | Todd A. Pletcher | Flavien Prat | Gulfstream Park | USA | 21:18 | 9/5 | via criterion: 2nd career start for followed trainer (Todd Pletcher; one career start to date, a 3rd-place finish) | Maiden special weight | Sire: Flightline |

## The Rest

| Horse | Trainer | Jockey | Track | Country | Race Time (Irish) | Odds | Notes |
|---|---|---|---|---|---|---|---|
| Camber | Bruno Tessore | Pedro Pena | Belmont Park | USA | 16:40 | 10/1 | via criterion: top sire/damsire | Maiden claiming | Sire: Gun Runner |
| Wild Night | Todd A. Pletcher | Flavien Prat | Gulfstream Park | USA | 17:49 | 3/5 | via trainer follow: Todd Pletcher |
| Jackson Hole | Todd A. Pletcher | Flavien Prat | Gulfstream Park | USA | 20:48 | 8/5 | via trainer follow: Todd Pletcher |

_Notes column is filled only when the horse is in the Notebook (`data/notebook/horses.csv`) — carries that entry's note. Otherwise it names which criterion/trainer-follow qualified the horse (e.g. "via trainer follow: <name>", "via criterion: 2nd-start top trainer", "via criterion: top sire/damsire"). For maiden/novice races, the sire is appended too (e.g. "via trainer follow: Andrew Balding | Sire: Frankel")._

## Coverage notes / limitations

- **No Notebook horses running:** Gstaad, Bow Echo and Sovereignty have no entries at any meeting researched for this date, so they're correctly omitted per the "only horses actually running" rule.
- **Tracked horses not checked this cycle:** `data/tracked/tracked-horses.xlsx` is a binary spreadsheet, and no spreadsheet-reading tool or shell/Bash access was available in this session to open it (the Read tool explicitly rejects it as binary, and Grep can't match text inside a compressed .xlsx). This is a genuine coverage gap for this cycle's tracked-horse check — recommend re-running that check with spreadsheet tooling available, or cross-checking the file manually for 13 Dec entries.
- **UK/Ireland:** confirmed via Racing Post's and Sporting Life's full fixture listings for 2026-12-13 that the only meetings running are Carlisle, Southwell, Wincanton (UK) and Navan (Ireland), all Jumps/National Hunt. Checked specifically for Sunday all-weather Flat fixtures at Lingfield and Dundalk (both run on other days this week, not the 13th) — none found. Per the agent's scope, Jumps meetings and NH Flat races (bumpers) at jumps fixtures are both out of scope.
- **France:** no raceday found anywhere in France on 13 Dec 2026. Evidence: France's own racecard aggregators (Turf FR, ZEturf, Equidia, Canalturf, the Côte d'Azur hippodrome site) were all outside this session's allowed network domains (DNS resolution failed) and couldn't be fetched directly; france-galop.com's own course-listing page redirected to a login wall. Fell back to Racing Post's global fixture list (no French meeting shown for the date) and an Equidia news snippet confirming Deauville's next all-weather raceday after Friday 11 Dec is Monday 21 Dec, plus evidence the Cagnes-sur-Mer winter meeting is a trot (and some jumps) programme. Treat this as reasonably but not 100% certain — recommend a direct PMU/France Galop check if that's available next cycle.
- **USA:** covered Gulfstream Park and Belmont Park in full (both racing, no stakes on either card). Santa Anita's winter meet doesn't open until 26 Dec; Del Mar, Keeneland, Churchill Downs and Saratoga are dark this time of year. No notable stakes day surfaced at a smaller track (e.g. Kentucky Downs, Pimlico) for this date.
- **Sire/damsire data:** sire available for all USA entries via Horse Racing Nation; damsire wasn't available from that source for any horse, so the top-sire/damsire criterion was checked on sire only this cycle.
- **Blocked/unreachable sources this run:** turf-fr.com, zeturf.fr, equidia.fr, canalturf.com, hippodrome-cotedazur.fr and horseracingireland.ie all failed DNS resolution (outside this session's allowed network domains); attheraces.com's racecard pages returned client-side rendering errors with no race content; france-galop.com's course-listing page redirected to an authentication wall.
