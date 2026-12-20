# Hoop Lab: notes for Claude

NBA research site for Josh (joshwilliams332): trends, hit rates, matchups, and the projection model behind the daily
picks. Live at https://joshwilliams332.github.io/nba-research/. Hoop Lab is the core; Mingus Lab is the umbrella
name, with NFL Lab beside it. The repo is public and held to a professional standard: clean, tested code, an
up-to-date README, and PRs with clear descriptions.
Josh mostly checks the site on his phone, so every change gets checked at ~390px wide as well as desktop.
The look is inspired by Outlier, but it uses its own name and branding; never copy another product's logos or marks.
User-facing labels are our own (Nov 23, 2026): game tabs Lines · Trends · Matchup, "Behind the number", "How {OPP}
defends {stat}" (the player page's "{Stat} vs {OPP}" card has PRA · PTS · REB · AST chips on combo stats, `st.dvpStat`), DEF RANK, BOOK %, "Value only"; the Props sort bar starts at L10. Don't reintroduce Outlier's wording.

## How work ships
- Branch, PR into `main`, merge. Merging deploys via `.github/workflows/update-and-deploy.yml` (also runs 5x/day
  around NBA games and on "Run workflow"). Runs on other branches build data but skip the deploy.
- `tests.yml` runs `python3 -m unittest discover -s tests` and `node --test tests/*.test.js` on PRs.
- `site/data/` is generated and git-ignored. `store/` is the cache, kept on the `data` branch (box scores by game,
  scoreboard days, prop snapshots, injuries, `samples/` of raw ESPN JSON for checking field shapes).
  Local dev: clone the `data` branch into `store/`, then `python3 scripts/build_data.py --offline`.
- This cloud sandbox can't reach ESPN or The Odds API; GitHub Actions can. Check real runs via the Actions logs.

## Data
- ESPN site API (no key): scoreboard per ET day (games, records, quarter scores, DraftKings game lines),
  summary per final game (box score; `pickcenter` as a line fallback), injuries. Our abbreviations are the
  standard ones (GSW, NYK, NOP, SAS, UTA, WAS); `ALIASES` maps ESPN's.
- The Odds API (`ODDS_API_KEY` repo secret, free tier 500 credits/month): props only. One morning pull per ET day
  after 10:00 ET (`store/odds/props/YYYY-MM-DD.json`), 1 credit per game per market. `daily_budget()` spreads what's
  left (minus a reserve) over the days left in the month; `plan_per_game()` gives every game the same number of markets
  and spends what's left on one more market for as many games as it covers (about 2 stats a night on ~17/day), in
  `market_order(today)`: rebounds / assists / threes / points take turns as the first market, one a day (since
  Nov 11, 2026; points went first every day before, and the model's leans on real lines hit 56-59% on reb / ast / threes
  vs 52% on points). The pre-tip points-only "close" pull (`build_close`, `-close.json`) is off (`CLOSE_PULL = False`)
  since Nov 11: it spent a second credit per game on points, about a third of basketball's credits. Old close files
  still feed line movement / CLV for their days. The key is shared with the Mingus football site:
  `OTHER_SPORTS_CREDITS` (0 since Nov 15, 2026: Josh gave the Odds API to basketball and NFL picks use ESPN's free
  DraftKings lines without prices; was 140, and 200 before Nov 11; repo variable `ODDS_OTHER_SPORTS_CREDITS` overrides it) is held back pro rata for the days left in the
  month, so basketball can't eat football's share. Whatever football spends shows up in the remaining count
  automatically. Limiting to one sportsbook doesn't save credits (up to 10 books = 1 region), so all US books are
  pulled and DraftKings is shown first.
- Seasons are named by their ending year like ESPN (2026-27 = 2027). Last season + this season are loaded.

## Conventions
- All hit-rate math lives in `site/assets/common.js` (`outcome`, `tally`, `windowRates`, `applyFilters`,
  `lineResults`, `teamSplits`) and is unit tested in `tests/common.test.js`.
- Game-line trends are judged against the current game's number (team's last 10 vs tonight's spread / total),
  the way most prop tools show them. ATS / O/U records on the Matchup tab use each game's own closing line.
- With no sportsbook line, a player gets a "typical" line: floor(L10 average) + 0.5, always labeled as such.
- Insights (`site/assets/insights.js`, tested in `tests/insights.test.js`): kept when a side hits >= 75% over >= 5 games,
  ranked by Wilson lower bound, best 2 per player stat / team market (one per split family). Player splits reuse
  `applyFilters` + windows, and each card links to player.html with the same filters as URL params (loc, rest, role,
  without, win) so the numbers match. Typical lines are only used when no props were pulled at all, and are marked.
- Installable app: `site/manifest.webmanifest`, icons in `site/assets/icons/`, service worker `site/sw.js`
  (pages and data network-first with cached fallback + "Offline · data from …" banner; assets cache-first by
  their ?v= URL; the deploy stamps sw.js's VERSION with the commit). When adding a page or a script, add it to
  `PAGES` / `ASSETS` in sw.js so it works offline from the first visit.
- Projection model (`site/assets/model.js`, tested in `tests/model.test.js`): minutes x per-minute rate x opponent
  (DvP, half strength, capped) x pace, teammate-out adjustment weighted by the share of recent games the teammate
  played (avoids double counting), negative binomial for the chances. Retuned Nov 2, 2026 (PR "roster fixes"):
  `mateStrength` 0.5 -> 0.3 and `otherTeamWeight` 0.6 (previous-team games count less), both better on 2025-26,
  2026-27 and real lines. Tested and rejected: treating rotation players who missed the team's last few games as out
  when ESPN doesn't list them (made projections worse at K = 2, 3 and 5), and skipping picks with a key teammate out and
  under 5 games without him (those spots did no worse on real lines); the digest names them as "thin evidence" instead.
  **Real-line check, Nov 17, 2026 (2,955 graded lines Oct 28 - Nov 16, `scripts/experiments/line-anchor.js`):** by log
  loss the model's own chances (0.700 first week, 0.713 since) are worse than a coin flip (0.693) and the books' no-vig
  chances (0.684 / 0.689); its biggest disagreements with the books lose most (15-20 points apart: 39% since Nov 3).
  Tested and rejected: shorter half-lives, wider dispersion, halving its confidence. Anchoring on the books' line
  (book mean + k x (model - book)) helps on the tuning week at k 0.1-0.3 but not on the held-out weeks (only rebounds
  held up, barely), so the current model adds nothing over the books. Rebuild plan: keep the books' line as the
  baseline and add one tested adjustment at a time (shot-volume points, implied team total / blowout risk, starters
  and minutes, opponent injuries, a later lock after injury news); ship only what beats the books on held-out weeks.
  **Step 2, Nov 17 (`scripts/experiments/features.js`, every player-game of 2025-26 and 2026-27, scored on the actual
  result; past prop lines aren't available):** shot-volume points (2PA / 3PA / FTA per minute x make rates shrunk to the
  league, 75% mixed with the old projection, x1.05; tuned on 2025-26) improved points in both seasons (log score
  +0.010 / +0.009, MAE 4.81 -> 4.79 this season) and on real points lines (0.6931 -> 0.6921) but still trails the books
  (0.6911). Rejected: implied team total from the spread / total (worse every stat), blowout minutes cut on big spreads
  (no change), this-season-only games (worse). The model over-projects points this season by ~0.8 (unexplained yet).
  **Step 3, Nov 17 (`scripts/experiments/minutes.js`, same player-games):** projected minutes miss by ~4.9 (2025-26) /
  5.3 (this season); starters play ~0.8-1.0 more than projected, bench players ~0.7 (last season) / 1.9 (this season)
  fewer, which is most of this season's points over-projection. A last-game starter +3% / bench -4% or -8% correction
  helps points and assists but hurts rebounds and threes last season (not shipped); last-game role minutes and a
  back-to-back cut don't help. Knowing tonight's starters (only known near tip, from the box score here) is the biggest
  gain found: log score +0.011 / +0.027 points, +0.006 / +0.015 assists, +0.005 / +0.012 rebounds; knowing which
  regulars sat adds about +0.002-0.004. So the late news the books trade on is where the model loses; a later lock
  with lineups is the next thing to test (old pre-tip points pulls, Nov 1-10, give closing lines to score against).
  **Step 4, Nov 17 (`scripts/experiments/late-lock.js`, 604 pre-tip points lines Oct 28 - Nov 10):** closing lines are
  sharper than morning lines on the same props (log loss 0.6876 vs 0.6916; 220 of 466 lines moved). Against the close
  (0.6900) the model alone only gets worse; the model with tonight's starters, nudging the books' line 10-20%, scores
  0.6896-0.6897: level with the close, within noise. **Conclusion after steps 1-4: no input found beats the books; a
  later lock would make our numbers about as good as the closing line, not better.** One positive (`scripts/experiments/line-moves.js`,
  272 points props whose line moved before tip): when the model leans 5% / 10% / 15%+ off the morning books, the line
  moves its way 64% / 64% / 72% of the time (closing line value), yet those sides still lost on results. Small sample;
  CLV is the usual long-run sign of an edge, so tracking it is worth it. ESPN's free DraftKings NBA prop lines could
  supply closing lines without credits (as NFL Lab does). `scripts/backtest.js` (workflow step) writes
  `site/data/model.json` for `model.html`. Node loads the helpers via `Object.assign(globalThis, require(...))`;
  never declare common.js names with `var`/`const` in other asset files (they share one global scope in the browser).
- Line movement / CLV (`site/assets/lines.js`, tested in `tests/lines.test.js`): props.json props carry `open` and
  `close` as `[line, over, under, book]` (shown line = close once it exists); `closelines.json` is the close history
  (player -> game -> stat). Games keep `open` (first line seen) next to `line`. CLV = your line vs the close, in
  points and in no-vig probability (`clv()`); movement tags only show when the line or no-vig price moved.
- Picks tracker (`site/assets/picks.js`, `site/picks.html`, tested in `tests/picks.test.js`): localStorage key
  `hooplab.picks`, graded from logs.json box scores (`gradePick`), units/ROI from American odds, CLV from
  closelines when present, JSON export/import, canvas share cards. Parlays (`type: 'parlay'`, `makeParlay`,
  `gradeParlay`): built on My picks from 2+ open saved picks, legs copied, price from the legs or what the book shows,
  optional profit boost %; graded like a book (any losing leg loses it; void/push legs drop out and the price is rebuilt;
  all drop out = push). "Hoop Lab model picks" card (collapsible): the model's record since `RECORD_START`, today's
  picks with one-tap add, and "See all picks" with every past day graded, grouped by week for the last 4 weeks (newest open) and by month (with its weeks inside) before that (`historyGroups`, same on the NFL card) (`site/data/digest.json` = today + history,
  written by `digest.js` each run before the deploy). Every saved pick and parlay has an edit button (✎, `editPick`): the price and book you actually got, units, and the line (singles) or boost (parlays); grading and the record use the edits. The parlay builder takes open or already-graded singles (`combineIntoParlay`) and by default removes them, for logging a parlay after the fact at your book's price. Your graded picks are grouped into one drop-down per day; open /
  closed state is kept in `hooplab.picksOpen`. "My picks" is the 5th bottom-nav item;
  Standings lives behind the trophy button in the header.
- Teammate-out splits ("+2.3 PTS without him") stay off list views (Props cards, game-page rows) and don't move
  typical lines: Josh found them noisy (bench players, few games). They live collapsed under the player page's
  "Lineup & injuries" section, with numbers only at 5+ games without him; the Without filter covers the rest.
  The projection model's own teammate-out adjustment is separate and stays (it's backtested).
- Daily picks digest (`scripts/digest.js`, tested in `tests/digest.test.js`; called "social posts" before Oct 30; workflow step after the backtest, never blocks
  the deploy): best bets lock once per day on the first run at 10 AM ET+ (the morning props run, so prices are fresh; was 4 PM
  until Oct 31) or 3h before the first tip, into
  `store/digest/YYYY-MM-DD.json` + `.png` (moved from `social/` once, automatically) (card drawn by the runner's Chrome); the recap (`-recap.json/.png`) is
  written once every pick's game is final, with `modelCheck()` (season win rate vs claimed chance, ROI, CLV, side/stat splits,
  observations) in its for-Josh notes; `status.json` says what the last run did. Locked files are never rewritten
  (honest public record); the counted record starts at `RECORD_START` (2026-10-29; 10/28 was an unposted test night). `WITHDRAWN` lists picks pulled before posting and before tip (with the reason); they stay in the locked file but leave the post, recap and record. Never add one after a pick was posted or its game started. Pick chance = 30% model + 70% books' no-vig consensus (`fairPrice`), skip when they differ
  by 20+ points (model missing news), skip anyone on the injury report; >= 54% and >= 3% edge at the posted price,
  max 5, one per player, two per game; prices -200 to +180. Grading reuses picks.js (`gradePick`, `summarize`).
  Emails list the picks plainly for Josh to bet (no post copy, thread replies or card image since Nov 7, 2026, when he
  stopped posting them; locked files still keep `post` and the PNG). A 12:07 PM EST backup run and extra runs at 11:13, 11:43 AM, 1:13 and 2:13 PM EST (Nov 15, after GitHub skipped
  every run from 9:32 AM to 3:03 PM on Nov 14) cover a late or skipped 10:37 AM run. Delivery: scheduled Claude tasks email Josh (12:23 PM ET picks, 5:53 PM ET heads-up if a -check.json
  exists, or the day's picks email (including a no-plays one) if they locked after the midday email gave up,
  4:41 AM ET recap, after the 3:47 AM EDT / 2:47 AM EST data run grades the late games) following
  `.claude/agents/pick-digest.md`. Public wording (README, workflow, PRs) describes it as automated emails to Josh, not
  social media posting (the repo is public). Nothing auto-posts.
- Live scores (`site/assets/live.js`, tested in `tests/live.test.js`): while a game is on (or tipping within 10 min),
  index / game / picks pages poll ESPN's public scoreboard (and the summary box score for games on screen) from the
  browser every 25 s; pauses when the tab is hidden, stops when nothing's live, gives up after 3 failed checks and keeps
  the data job's snapshot. No Odds API credits, no server. Game page: live header, "Now 19 / 24.5" on prop rows, live
  Box score tab (mid-game only already-cleared stats are green). My picks: "Now" stat, and a pick whose game ended
  before the data job saved the box score is settled from the live final instead of reading as void.
- Teammates and injuries: `injuryStatus()` (common.js) reads ESPN's note for "Day-To-Day" entries ("is doubtful for
  Thursday's game" -> Doubtful); `outMates`, `injuryTag` and the picks use it. Player page: a "Without" chip row under
  the stat tabs lists teammates on today's injury report; one tap = only games he missed (same `without` filter, kept in
  the URL), with the game count and an amber note under 8 games. Picks (`digest.js`): skip a side when a rotation
  teammate (15+ min) is questionable / doubtful / day-to-day, or is out and the side hit under 50% in 5+ games without
  him. After the lock, `checkPicks` writes `YYYY-MM-DD-check.json` (heads-up notes: status changes since the lock, a
  close line that moved against the pick) and the 5:53 PM heads-up task emails it when it exists.
- **NFL Lab / Mingus Lab (Nov 3, 2026; plan in the Mingus project, `claude/plans/nfl-lab.md`).** The site is branded
  Mingus Lab with a Hoop Lab / NFL Lab switch in the header (`shell(active, 'nfl')` on NFL pages, `NAV_NFL`; My picks
  is shared and keeps the last sport; header mark and Games icon are a football on NFL pages; NBA page titles say "NBA").
  Data: `scripts/build_nfl.py` (workflow step, never blocks the deploy). **This season comes from ESPN** like the NBA
  (`scripts/nfl_espn.py`, tested in `tests/test_nfl_espn.py`, cached in `store/nfl/espn/`: weekly scoreboards with
  DraftKings lines + prices, line history `lines.json` -> games' `open` / `lh`, box scores -> logs and team totals with
  third down / red zone, the injury report, and DraftKings player prop LINES from ESPN's core odds feed (no prices;
  rows `src: 'espn'`, filling players Mingus Football didn't price; files freeze at kickoff = closing line). When DraftKings moves off a line Mingus Picks priced, the row keeps the priced line and odds (like Hoop Lab, every shown line has a price) and gets `now` = DraftKings' current line; pages show "DraftKings now 231.5 ↓" in amber via `nflNowText`, and the ladder adds that rung tagged "DK now". A paid odds plan would price the moved line too). ESPN ids map
  to nflverse gsis ids via roster `espn_id`; players carry `eid`. Live scores: `nflStartLive` in nfl.js (games list and
  game page; "Now" on prop rows), reusing live.js helpers. nflverse release CSVs cover last season and are the fallback
  (schedules with lines and prices, team + player weekly stats,
  weekly rosters for IR / reserve, injury reports). Also reads Mingus Football's checkouts (main: `site/data/teams.json`;
  `data` branch: `model/projections/`) and, since the Nov 3 fantasy / picks split, **Mingus Picks**
  (`joshwilliams332/mingus-picks`, `data` branch: `odds/props/<game>.json`, `picks/`; `--picks-data`, falling back to
  mingus's old copies while a folder is missing). We read the football repos, never edit them (one chat per repo);
  mingus-picks does every NFL Odds API pull and NFL Lab never calls the Odds API. nflverse `spread_line` is positive when home is favored; ours
  (`home_spread`) is the home team's number. Output in `site/data/nfl/` (meta, games, teams, teamstats, players, logs,
  props, proj). No Odds API credits. Logic in `site/assets/nfl.js` (names prefixed `nfl`, tested in `tests/nfl.test.js`;
  data build tested in `tests/test_build_nfl.py`), styles in `site/assets/nfl.css`.
  Pages: `nfl.html` (week tabs, cards with L10 strips vs this week's number), `nfl-game.html` (Game lines + Breakdown;
  Player props: compact rows -> ladder (`nflLadder`: yardage every 5 yards on the .5, counting stats every 1, the real line always included and the only priced rung) -> player page, typical lines labeled when no props were pulled; Matchup =
  offense vs defense ranks, common opponents, last 5 ATS / O/U), `nfl-player.html` (stat tabs by position, book or
  typical line, H2H / L5 / L10 / L20 / season / last season, chart, supporting stats, defense vs position rank +
  players vs that defense, game log, Mingus projection box), `nfl-props.html` (week's props, sort bar, stat and side
  filters in `hooplab.nflprops`), `nfl-players.html`, `nfl-trends.html` (this week's `nflGameInsights` across games, Trends in the NFL bottom nav; the game page has Odds (Game lines / Player props with stat chips) · Insights · Matchup like Hoop Lab, plus a Box score tab once a game starts that a finished game opens on: team stats, then passing / rushing / receiving per team from logs (`nflBoxScore`), the live ESPN box score while it's on or before the data job saves it, stats green / red vs that game's prop line). Defense-vs-position ranks: 1 = allows the most (soft for an
  over); team Matchup ranks: 1 = best. **Shared My picks (Phase 3):** picks with `sport: 'nfl'` (stats in
  `NFL_PICK_STATS`, kept equal to `NFL_STATS` by a test) are saved from bookmarks on the NFL props page, game-page
  ladder rungs and the player page line card, and graded by `gradeNflPick()` (open until the game is final and its
  week's nflverse stats are in; void if the stats are in and he has no row). Parlays can mix sports (legs keep
  `sport`). My picks shows two model cards (Hoop Lab; NFL Lab = Mingus Football's locked picks from `nfl/picks.json`,
  test nights excluded, graded here), the current sport's card first, and a By sport breakdown. Next: Phase 4 NFL
  trends and a passing-zone chart.
- Green = hit, red = miss, grey = push. Ruled-out players are tagged (O/Q/D/P/DTD) and sink on the Props page.

## Agents (`.claude/agents/`)
- `data-checker`: runs `scripts/check_data.py` (also a workflow step; report on each run's summary page) and
  traces warnings to their cause.
- `mobile-reviewer`: screenshots pages at 390px and 1280px and reports layout problems. Run it before merging UI work.
- `trend-finder`: proposes and tests new Insight rules for `site/assets/insights.js` against real data.
- `pick-digest`: the playbook the scheduled email tasks follow (fetch the day's post from the `data` branch, send it
  to Josh as written, poll if the run is late). Cheap by design: no data rebuild, no rewriting.
- Josh asked to stop using subagents for now because of token cost (Phase 4's last three pieces were finished
  one at a time in the main session). Don't spawn agents unless he asks again.
- Phase 2 was built by parallel agents, each in its own git worktree and PR (dvp, insights, teams/polish), merged
  one at a time. Keep that pattern for independent features; give each agent its own CSS section and new files.

## Roadmap (agreed phases)
- Phase 1 (done): games, game, player, props, players pages; data pipeline + `data` branch store.
- Phase 2 (done): Insights + Trends page, defense vs position / OPP RANK, team pages, standings, visual pass,
  the three agents and `scripts/check_data.py`.
- Phase 3 "Context" (done): ESPN play-by-play kept in the store -> shot charts with zone-vs-defense, 1Q/1H stats,
  win probability, first basket (`pbp.js`); teammate-out boost + sample-adjusted hit rates; pace, implied team
  totals, no-vig fair price / best line / EV+ (`context.js`).
- Open checks from Phase 3: confirm real props drive EV+ / fair price / insights; verify shot-chart left vs right
  corner orientation; demote money-line insights on heavy favorites; shot-zone ranks include playoffs while DvP is
  regular season only.
- Phase 4 "Prove it" (done: installable app, picks tracker, pre-tip pull / CLV, projection model):
  1. Projection model (minutes x per-minute rate, adjusted for DvP and pace) with a backtest on last season, a
     calibration chart and a methodology page; projections and gap to the line on prop rows.
  2. Second, small pre-tip props pull (budgeted in `plan_markets`) for closing line value and line movement.
  3. Saved picks tracker (localStorage, no backend): auto-graded from box scores, record / units / CLV, share cards.
  4. PWA: manifest, icons, offline shell; later opt-in push alerts (needs VAPID keys in Actions secrets).
- **Update 1 (done): line breakdown page** (`site/line.html`, logic in `site/assets/gameline.js`, tests in
  `tests/gameline.test.js`). Game-line sides on the Games list and game page carry `data-go` (followed by a capture
  click handler in `shell()`, so they work inside the game card's link). Data: games keep `lh` (line history before
  tip, one entry per change) and shots.json has team offense zones under `off`. The team estimate (each side =
  average of its scoring and the opponent's allowing, last 20 games, +/-0.8 home edge) was backtested on 2025-26:
  win chances calibrated well, but spread / total leans hit only ~49% / 47% vs closing lines, so the page shows win %
  and the estimated score only, never a cover / over %, and says so. Original plan: Tapping a game line
  (money line, spread or total side) on the Games list / game page opens a breakdown for that bet, inspired by
  Outlier but with our own layout and branding (ideas are fine to borrow; never their name, logo, look-alike design,
  text, or licensed data such as RotoWire lineups). Sections:
  1. Statistics: H2H / L5 / L10 / L20 / this season / last season hit rates for that bet, for each side (tap a team to
     switch), game-by-game list (date, opponent, W/L and score, or cover / over result), same filters as player pages.
  2. Insights: the trend finder's team insights for that market.
  3. Shot chart, offense vs defense: team-level zones (where this team scores vs where the opponent allows), built
     from the play-by-play store.
  4. Lineup: "probable starters (last game)" from box-score starter flags plus the ESPN injury report (no RotoWire).
  5. Line movement: save an ESPN game-line snapshot on every workflow run (~8/day, free) and chart open -> now.
  6. Our extra: the model's win / cover / over chance next to the line.
  Cost: no new data or credits. Build directly, no subagents.
- **Update 2 (done): layered player props.** Less on screen, more on tap.
  1. Game page Player props: compact rows only ("Aaron Nesmith - Points"), stat chips kept as they are; no strips,
     chips or rates until tapped.
  Also: tapping a player's headshot or name anywhere in a prop list must open their player page (today on the game
  page the only way in is the "Full breakdown" link at the bottom of an expanded row, which Josh couldn't find).
  2. Tap a row: it expands to a line ladder for that stat (Over 4.5, 5.5, ...), each with an L10 strip, hit % and
     price (prices only where we have that line; alt lines aren't pulled because they cost credits).
  3. Open the deep page from a line with our OWN control, not Outlier's bar-chart icon: each ladder line ends in a
     "›" arrow / "Breakdown" pill (tapping the line's hit % works too). player.html opens on that stat and line. Keep
     OUR stat tabs (no FGA/FTM/etc.). Add a bottom section bar to jump between: Statistics (windows + chart),
     Supporting stats, "{Stat} vs {OPP}": (a) how this defense does against his position (allowed per game + rank,
     season and last 10, from defenseVsPosition; G/F/C buckets since ESPN rarely gives PG/SG/SF/PF, with All / G / F
     / C tabs), and (b) a list of recent players at that position who faced this opponent with just their stat that
     night (player, matchup, date, result) - no lines, odds or hit/miss marks; then "Key {OPP} {Stat} defense": team
     points / rebounds / assists allowed per game with ranks for the stats in the selected market. Shot chart vs
     defense, Key defense ranks, Probable starters + injuries, and line movement as one simple line of text
     ("Opened 10.5 -> now 11.5 ↑", morning vs pre-tip pull), no chart.
  4. Model projection: keep it off the compact list (it can be mistaken for the book line). On the deep page show it in
     its own clearly labeled box next to the real line, e.g. "Sportsbook line 10.5 (DK) · Hoop Lab projection 12.8 ·
     58% over", with a "what's this?" link to model.html.
  Build directly, no subagents. Pairs with Update 1 (same "tap the bar for the deep page" pattern for game lines).
- **Update 3 (done): Props page sorting and filters.** Sort and filters persist in localStorage (`hooplab.props.filters`, saved setups in `hooplab.props.setups`). Own design, not a clone.
  1. Sticky sort bar above the bottom nav: Opp Rank · L5 · L10 · L20 · H2H · This season · Last season. Picking one
     re-sorts the list by that hit rate (best first) and switches the chips under each card to match.
  2. Cards: player, line, price, strip, OPP RANK, IP (implied % from the odds), and (since removed, see Conventions) a
     teammate-out note ("Embiid OUT · +3.4 PTS without him").
     Tapping a card opens player.html on that stat and line.
  3. Filters sheet: stat types (multi-select), only EV+, players, games, minimum hit rate (slider, chosen window),
     odds range (slider, e.g. at least -300), opponent matchup Favorable / Neutral / Unfavorable (OPP RANK top 10 /
     middle / bottom 10), over / under, and saved filter setups (localStorage). No alt lines (they cost credits).
- Later ideas: correlation finder for same-game parlays, expected starters from ESPN depth charts, a `model-auditor`
  agent that reruns the backtest weekly, re-running the research agent monthly.
- Out of reach for now: NBA.com stats (play types, tracking) are blocked from cloud servers; The Odds API historical
  odds are paid-only, so our own daily prop snapshots on `data` are the line history.
