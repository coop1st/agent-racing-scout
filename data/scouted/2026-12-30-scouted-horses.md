# Scouted Horses — Wed 30–Thu 31 Dec 2026

Generated 2026-12-29. Covers Flat races in UK, Ireland, France, USA over the stated date range.

## News

**UK**
- The only Flat fixtures over the two days are Newcastle (AW) on Wednesday and Lingfield (AW) on Thursday (New Year's Eve) — the rest of the British program is jumps (Taunton and Haydock on Wednesday, Warwick and Uttoxeter on Thursday alongside Punchestown in Ireland).
- Lingfield's New Year's Eve card carries the Quebec Stakes as advertised feature, though the exact race on the published card it corresponds to wasn't confirmed from the sources checked.

**Ireland**
- Irish Flat racing is on its winter break over this window — Dundalk's own listing shows no fixture between 18 December and the new year, and the only Irish racing on these two dates is jumps (Punchestown's card on 31 December).

**USA**
- NYRA's rebuilt Belmont Park runs its first winter meet entirely over the new synthetic (Tapeta) surface, with a 10-race card on New Year's Eve drawing runners for Chad Brown (3) and Bill Mott among others.
- Gulfstream Park's New Year's Eve card features the Sugar Swirl Stakes (fillies and mares, 6f), with Saffie Joseph Jr's Kerry's Kiss a short-priced 6/5 favourite.

_No notable France item found — see coverage gap note below; France section omitted from News as nothing notable was confirmed._

## Top Tier

| Horse | Trainer | Jockey | Track | Country | Race Time (Irish) | Odds | Notes |
|---|---|---|---|---|---|---|---|
| _none this cycle_ | | | | | | | |

## The Rest

| Horse | Trainer | Jockey | Track | Country | Race Time (Irish) | Odds | Notes |
|---|---|---|---|---|---|---|---|
| Ready Set Roll | Chad Brown | Manuel Franco | Belmont Park | USA | 18:08 | — | via trainer follow: Chad Brown \| Sire: Upstart |
| Wall Street Mogul | Chad Brown | Manuel Franco | Belmont Park | USA | 19:08 | — | via trainer follow: Chad Brown \| Sire: Practical Joke |
| Pay the Piper | Chad Brown | Dylan Davis | Belmont Park | USA | 20:09 | — | via trainer follow: Chad Brown |
| Claim the Throne | William Mott | Kendrick Carmouche | Belmont Park | USA | 18:08 | — | via trainer follow: William Mott (Bill Mott) \| Sire: Medaglia d'Oro |
| All Cylinders | George Weaver | Edgard J. Zayas | Belmont Park | USA | 19:08 | — | via criterion: top sire/damsire (Gun Runner) \| Sire: Gun Runner |
| I'm a Gunner | Amelia J. Green | Kendrick Carmouche | Belmont Park | USA | 19:08 | — | via criterion: top sire/damsire (Gun Runner) \| Sire: Gun Runner |
| Breaker | Todd Pletcher | Luis Saez | Gulfstream Park | USA | 19:17 | 9/2 | via trainer follow: Todd Pletcher; also via criterion: top sire/damsire (Into Mischief) \| Sire: Into Mischief |

## Coverage gaps / things I couldn't confirm

- **Tracked horses not checked this cycle.** `data/tracked/tracked-horses.xlsx` is a binary spreadsheet and this session had no tool able to open it (no shell/script execution available, and the Read tool rejects binary files). I could not cross-check any runner in the date range against the tracked-horses list, so any tracked horse running 30–31 Dec is **missing from this list** and would normally be Top Tier. This should be fixed before the next cycle (e.g. by running the file through a script-capable session) rather than relied on as "none tracked."
- **UK novice-race sires unconfirmed.** Newcastle's 16:25 novice stakes and Lingfield's 11:40, 13:25 and 14:00 novice stakes races were identified, but none of the sources used (Racing Post racecard view, Timeform — blocked with 403, At The Races — JS-rendered and unusable via fetch) displayed sire/breeding information on the racecard itself, and per-horse profile pages weren't efficiently reachable for ~24 unraced 2yo debutants. So the top-sire/damsire criterion could not be fully applied to these UK races — it's possible a qualifying horse was missed there.
- **France Flat racing for 30–31 Dec unconfirmed.** France Galop's own site 404'd on direct date URLs and didn't have a Nov–Dec 2026 flat programme indexed; Geny.com (which had indexed a 29 Dec Cagnes-sur-Mer jumps-only card) was unreachable from this session (DNS blocked); hippodrome-cotedazur.fr was also unreachable (DNS blocked, flagged by the environment as needing to be allow-listed). Sporting Life's dated racecard pages appeared to serve cached/stale content (both the 30 Dec and 31 Dec URLs returned what looked like 29 Dec listings). I could not establish whether any French Flat meeting runs on either date — treat France as unconfirmed, not "confirmed dark."
- **USA scope confirmed dark/closed:** Santa Anita and Aqueduct do not appear anywhere in Horse Racing Nation's national overview for either 30 or 31 Dec (both dark); Keeneland, Churchill Downs, Saratoga and Del Mar are out of season. Only Belmont Park and Gulfstream Park (31 Dec only — both are dark on 30 Dec per the same source) had action in scope.
- **2nd-career-start check not possible.** The Belmont trainer-follow horses (Ready Set Roll, Wall Street Mogul, Claim the Throne) run in Maiden Special Weight races, which can include first- or second-time starters, but Horse Racing Nation's entries page doesn't show prior-start counts and no past-performance writeups turned up for these three in search. They're placed in The Rest (trainer-follow only) rather than bumped to Top Tier, since the 2nd-start criterion couldn't be verified either way.
- No Notebook horses (Gstaad, Bow Echo, Sovereignty) appear in any card found this cycle.
