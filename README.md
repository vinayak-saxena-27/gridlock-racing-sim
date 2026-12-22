# Gridlock racing league

A single-file browser racing league simulator. Open `index.html` in any browser; no build step.

- More entries than grid slots: knockout qualifying sends the slowest cars home.
- Top-down 2D race playback on 22 procedurally drawn fictional circuits, with safety cars, pit stops and retirements.
- Sprint weekends, driver and constructor standings, a driver market, and teams that enter, withdraw or get rebranded.
- 22-round seasons drawn from 32 circuits (12 core, the rest rotate), six of them sprint weekends.
- Tracks from 3.3 to 7 km in four styles (flowing, technical, high-speed, street), races of 240 to 320 km.
- Fuel concepts chosen each season: light cars are quickest and best over a season, but six long, fast tracks are too thirsty for them. Top teams mostly run light, the midfield splits, and backmarkers usually go heavy to steal points on the thirsty tracks.
- Lap-one turn-one pileups, driver and team flags.
- In-season R&D: steady upgrades, rare breakthroughs that rivals copy (or stewards ban), and late-season switches to next year's car.

- Economy: budget comes from prize money, sponsors and owner money, with development spending capped at 130M. Struggling teams are usually sold (investment groups, title sponsors, manufacturer takeovers) and renamed; they fold only when no buyer is found. Team names come in varied styles and profiles list former names.
- Click any driver or team for a profile: ratings, rating progression, season form, career history, income breakdown.
- Lap chart after every race, mid-race rain with tyre gambles, and crash injuries with substitute drivers.
- Junior ladder: Velo Cup (16-17) and Apex Series (18-21) with their own standings. Top teams run academies and loan juniors to smaller teams for experience, then recall them when they are ready.
- Race reports with a headline and the storylines (maiden wins, drive of the day, turn 1 pile-ups, heavy-car steals, title lead changes).
- Title-fight and constructors' points charts, teammate head-to-heads, and season awards (Driver of the Year, Rookie of the Year, Overachievers) and a records book.
- The league has a back story: veteran drivers and established teams start with career wins and titles.
- Race strategy: soft, medium and hard tyres with different pace, wear and a cliff past their life. Pit walls optimise one- to three-stop strategies per track and pick with an error that shrinks with their rating. Undercuts, covering stops, cheap safety-car stops and weather calls rebuild plans mid-race. Tyre stints show in the timing tower and results.
- Team orders: late in the season, a team swaps its drivers when the one behind is still in the title fight and the one ahead isn't. Drivers still in contention themselves sometimes refuse. At any time a team may let a clearly faster driver past to chase the car ahead, and the place is handed back if the pass does not come within six laps. Late in the season, drivers out of the title race defend harder against their team-mate's rival.
- Driver personalities: aggression (more passes, more crashes), team play (obeying team orders) and media style (post-race quotes). Moving over, refusing orders, losing to a team-mate and breakdowns wear down a driver's relationship with the team, which can end a contract early or make the driver easier to poach.
- Media: about 3 post-race quotes per race from 17 situations, in three tones, without repeats; press headlines; a popularity rating that brings sponsor money and sways smaller teams' signings; a Fan Favourite award. Personalities shift with age.
- Varied points: most rounds pay the top ten; deep-points rounds pay to P12, bonus rounds add pole and fastest-lap points, and crown events pay 30 for the win, down to P14, plus both bonuses. Drivers stop late for softs to chase the fastest-lap point.
- Circuits in six styles (flowing, technical, high-speed, street, hairpin, mixed) with generated hairpins, chicanes and esses. Every corner is numbered and typed, some are named, and each has a braking zone. Crashes and overtakes happen at specific corners, weighted by type and braking, and are logged per corner: red crash glows on the map, danger zones in circuit facts, and a circuit guide on the calendar tab.
- Stewards: overtaking contact (punctures, broken wings, crashes) judged as racing incident or blame with 5/10s penalties, track-limits strikes, unsafe releases, engine grid penalties and rare post-race disqualifications. Penalties are applied at the flag.
- Feuds: repeated clashes and ignored team orders build heat between two drivers; hot pairs race harder, collide more and fill the headlines. A Paddock section under Standings shows feuds, the stewards' room and the season's headlines.
- Contracts: most expiring deals are renewed; drivers move when too good for their team, after a falling-out, with age, or when a loan ends. Typically 4 to 8 drivers change teams each winter.
- Rumour mill (Driver market tab): rumours between rounds built from real market pressures, about a third come true, each marked as came true or wide of the mark.
- Press conferences after each race: 11 question types picked from each driver's situation, answered in the driver's tone, with consequences for mood and rumours.
- Ratings out of 100 with a soft ceiling: car and driver gains shrink near the top, so 95+ takes a dominant car or a generational driver. Wider spread between front and back. Eight driver ratings (pace, racecraft, consistency, qualifying, wet, tyres, starts, defending) and team R&D and pit crew on top of car, reliability and strategy. Budgets limit which drivers a team can afford. Every driver and team is editable from its profile. Older saves are converted to the new scale on load.
- Bigger junior ladder (20 in the Velo Cup, 18 in the Apex Series) and seven team academies. Bottom teams favour rookies, so 2 to 3 debut each season, mostly at the back of the grid. Academy loans end after two seasons or at 23.
- Driver moves are mostly upward: drivers re-sign unless a stronger team has room or the relationship breaks down. Race winners almost always stay; buyouts need a willing driver (clearly stronger team, no buyouts straight after signing, recent movers and happy winners rarely move). Car order is sticky year to year, anchored to budget, R&D and reputation: top teams stay in the top half, the midfield flips, backmarkers struggle.
- More circuit variety: new triangle, dogbone and fold-back layout families, rounded hairpins, no sawtooth chicanes.
- More chaos with a wider spread: a per-race chaos level (clean races through to carnage), spins and gravel trips, multi-car pile-ups, risky safety car restarts and final laps, and red flags with a free tyre change and a standing restart. About 3.5 crash retirements per race on average, from 0 to 15.
- Regulation eras: every 4 to 7 seasons a new rule set (ground effect, hybrid power, cost cap, high downforce, high-degradation tyres, lightweight cars) changes overtaking, tyre wear, field spread, reliability and mistakes. Rules are announced a season ahead and teams split effort between this year and next; contenders start late, backmarkers go all-in. The reset depends on resources, preparation and concept luck, sometimes with a loophole others copy. Eras are listed in History with their top team and driver.
- Technical directors: each team has a rated design chief with a specialty (aero, power units, chassis) that adds to R&D and matters most when the rules change. Rich teams poach star designers.
- Pay drivers: some drivers bring sponsorship; cash-strapped teams trade speed for money, so most pay drivers race at the back.
- Pundit predictions before each season, judged at the end: surprise package, biggest flop, and whether the title pick came good.
- Driver form: results above or below what the car should give build or drain confidence (up to about 0.1s a lap). Fades over a few races, steadier for consistent drivers, mostly resets in winter. Shown as Hot streak / In form / Out of form / Slump, with streak headlines and press questions.

Saves live in the browser's localStorage.
