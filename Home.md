Welcome to the last_valley wiki!

Here’s a proposed backlog for **The Last Valley**, ordered so each theme builds on the previous one. Each numbered item is one issue.

Scope: **Godot 4, 2D hex map, one player, two AI nations, one city each, and 15–20 minute matches.** Start with placeholder art and one handcrafted map.

## Theme 1 — A playable board

**LV-01 — Create the project and interactive hex map**
- Create a separate Godot project with plains, forests, hills, and impassable mountains.
- Add camera pan/zoom, tile selection, and a panel showing terrain information.
- **Done when:** every tile can be selected accurately, including after moving and zooming the camera.

**LV-02 — Place nations, capitals, and territory**
- Define three nations with distinct colours and starting capitals.
- Track tile ownership and display readable borders.
- Keep gameplay state separate from map rendering.
- **Done when:** selecting a tile shows its owner, and each nation has a clearly identifiable starting territory.

**LV-03 — Implement the turn cycle**
- Rotate turns through the player and two initially passive rivals.
- Give each nation one economic action per turn; unit movement has its own allowance.
- Show the current turn, active nation, and remaining action.
- **Done when:** End Turn completes a full round and reliably resets allowances.

**Checkpoint:** You can inspect a board and advance a match through turns.

## Theme 2 — Explore the valley

**LV-04 — Add scouts and hex movement**
- Give each nation a starting scout.
- Implement traversable neighbours, terrain movement costs, and pathfinding.
- Show reachable tiles and a movement preview.
- **Done when:** scouts follow legal paths, spend movement correctly, and cannot cross mountains or occupied tiles.

**LV-05 — Add exploration and visibility**
- Distinguish unexplored, explored, and currently visible tiles.
- Reveal terrain around friendly territory and units.
- Hide enemy units outside current visibility.
- **Done when:** scouting reveals useful land while previously explored terrain remains visible.

**LV-06 — Build the handcrafted valley**
- Arrange starting areas, fertile land, mountain passes, and a central landmark.
- Ensure all nations can reach the centre and have room for early growth.
- **Done when:** a scouting playthrough reveals meaningful expansion choices and multiple approaches to the centre.

**Checkpoint:** Exploring and choosing where to expand already feels purposeful.

## Theme 3 — Grow your nation

**LV-07 — Implement food, production, and population**
- Calculate income once per nation turn and show its sources.
- Use food to grow population; use population to set army capacity.
- Store yields, growth thresholds, and costs in editable resources.
- **Done when:** advancing turns produces predictable income and population growth, with no duplicate payouts.

**LV-08 — Claim adjacent territory**
- Allow claiming an unowned tile adjacent to friendly territory.
- Charge production and consume the nation’s economic action.
- Show eligible tiles, cost, and reasons a claim is unavailable.
- **Done when:** expansion updates borders, visibility, and income correctly.

**LV-09 — Construct farms, mines, and watchtowers**
- Allow one improvement per eligible owned tile.
- Farms generate food, mines generate production, and watchtowers extend vision and provide a defensive bonus.
- Show costs and effects before construction.
- **Done when:** each improvement has a working benefit and invalid placements are explained.

**Checkpoint:** You can build a functioning economy and expand toward contested land.

## Theme 4 — Fight for territory

**LV-10 — Recruit soldiers and replacement scouts**
- Recruit at the capital using production and the economic action.
- Apply population-based army capacity and handle blocked spawn tiles.
- Show unit cost, capacity use, and movement availability.
- **Done when:** recruitment respects every limit and newly created units follow a consistent activation rule.

**LV-11 — Implement combat**
- Let soldiers attack adjacent enemies using a defined movement/action cost.
- Add health, retaliation, terrain defence, and watchtower defence.
- Show predicted damage before committing an attack.
- **Done when:** battles resolve consistently, defeated units disappear cleanly, and scouts cannot initiate attacks.

**LV-12 — Make battlefield interactions readable**
- Distinguish selection, movement, attack targets, and exhausted units.
- Add brief movement and damage feedback.
- Prevent conflicting inputs while actions resolve.
- **Done when:** a battle at a mountain pass can be understood and controlled without debug information.

**Checkpoint:** Expansion, recruitment, and tactical combat work together.

## Theme 5 — Rival nations and a complete match

**LV-13 — Give rivals economic decisions**
- Have AI nations use the same legal actions and costs as the player.
- Score expansion, improvements, and recruitment according to current needs.
- Apply the same visibility rules to AI decisions.
- **Done when:** both rivals develop their territory without illegal actions or stalled turns.

**LV-14 — Give rivals movement and combat decisions**
- Add scouting, defence of threatened territory, and movement toward the landmark.
- Choose legal attacks using simple strength and defence estimates.
- **Done when:** rivals contest the centre, respond to nearby enemies, and finish their turns reliably.

**LV-15 — Implement victory, defeat, and restart**
- Define landmark control as occupying its tile with a soldier.
- Count five consecutive rounds of control; reset progress when control is lost.
- Display every nation’s progress and provide a result screen with restart.
- **Done when:** either the player or an AI can win, including after interrupting another nation’s countdown.

**Checkpoint:** A complete player-versus-AI match is playable from start to finish.

## Theme 6 — Make it a usable prototype

**LV-16 — Save and resume a match**
- Save terrain, ownership, improvements, units, exploration, economy, turn state, and victory progress.
- Support saving between resolved actions.
- Use isolated temporary saves during validation.
- **Done when:** loading restores the same visible situation and available actions.

**LV-17 — Add first-match guidance**
- Explain the objective, economic action limit, movement, and combat through brief contextual hints.
- Add clear tooltips and feedback for unavailable actions.
- **Done when:** a new player can complete their opening turns without external instructions.

**LV-18 — Balance and package the prototype**
- Play complete matches and tune costs, income, movement, combat, and landmark timing.
- Check starting-position fairness and whether matches approach the target duration.
- Produce a desktop build with restart and basic audio/display controls.
- **Done when:** the exported build supports a complete match without blocking problems.

For each issue, validate its changed interaction and nearby behaviour. At the final milestone, play through a complete exported match. Keep diplomacy, technology trees, multiple cities, procedural maps, multiplayer, and capital conquest outside this first backlog.

<head></head><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>The first slice should be<span class="Apple-converted-space"> </span></span><strong><span>a tiny, complete match</span></strong><span>: expand, build, recruit, fight, and win. That means taking the smallest useful pieces from several themes instead of completing the backlog theme by theme.</span></p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>I’d make it one implementation issue:<span class="Apple-converted-space"> </span></span><strong><span>“Playable greybox match.”</span></strong></p><h3 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>What you can play</span></h3><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>Start with a fixed<span class="Apple-converted-space"> </span></span><strong><span>7×7 hex map</span></strong><span>, your capital, one rival capital, and a central landmark. Use coloured hexes, simple unit markers, and a small information panel.</span></p><div style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><div><div>
System | First-slice behaviour
-- | --
Economy | One resource: production. Capitals generate some each turn.
Construction | One building: a mine that increases production.
Expansion | Spend production to claim an adjacent unowned tile.
Recruitment | Spend production to create a soldier at your capital.
Turns | One economic action: claim, build, or recruit. Each soldier can move or attack.
Movement | One adjacent hex per turn; mountains block movement.
Combat | Fixed damage and visible health. No defence modifiers or retaliation yet.
Rival | Recruits when possible, moves toward the landmark, and attacks adjacent enemies.
Victory | Hold the landmark for five consecutive rounds.
Interface | Resource count, selected tile/unit information, action buttons, End Turn, and Restart.

</div></div></div><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>Keep the entire board visible. Food, population, scouts, fog, saving, and polished art can arrive after this loop is enjoyable.</span></p><h3 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>How to build it</span></h3><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>Produce it in five runnable increments within that issue:</span></p><ol start="1" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong><span>Board and selection.</span></strong><span><span class="Apple-converted-space"> </span>Launch directly into the map. Click tiles, see ownership, and restart.</span></li><li><strong><span>Economy and turns.</span></strong><span><span class="Apple-converted-space"> </span>End Turn generates income. Claim land and build mines, with costs and action limits enforced.</span></li><li><strong><span>Soldiers and combat.</span></strong><span><span class="Apple-converted-space"> </span>Recruit, move, attack, and remove defeated units. Use a stationary enemy to check combat initially.</span></li><li><strong><span>Rival turns.</span></strong><span><span class="Apple-converted-space"> </span>Add a simple opponent using the same action rules as the player.</span></li><li><strong><span>Win and replay.</span></strong><span><span class="Apple-converted-space"> </span>Add landmark control, the countdown, results, and immediate restart.</span></li></ol><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>Each increment should leave the project launchable. That lets you try movement or expansion while the remaining pieces are still being built.</span></p><h3 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>Make iteration cheap</span></h3><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>Keep costs, income, health, damage, and the victory countdown in<span class="Apple-converted-space"> </span></span><strong><span>one tuning resource</span></strong><span>. Keep the map handcrafted and easy to edit. Use a small shared rules layer for player and AI actions so their behaviour stays consistent.</span></p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>Create this as a<span class="Apple-converted-space"> </span></span><strong><span>separate Godot project</span></strong><span><span class="Apple-converted-space"> </span>that opens straight into a match when you press Run. A short README should explain launching and controls. Placeholder graphics are sufficient, but selection, legal actions, and action feedback must be clear.</span></p><h3 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>When the slice is finished</span></h3><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>You should be able to:</span></p><ul style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><span>Launch and take your first action immediately.</span></li><li><span>Choose between investing in income and recruiting troops.</span></li><li><span>Encounter a rival actively contesting the landmark.</span></li><li><span>Win or lose, then restart without reopening the game.</span></li><li><span>Change a balance value and replay quickly.</span></li></ul><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><span>Run the project’s basic checks and manually play a complete match before calling it done.</span></p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-size: medium; font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong><span>The first iteration question is:</span></strong><span><span class="Apple-converted-space"> </span>“Does spending production on another mine feel like an interesting risk when the rival is approaching the centre?” If that decision works, the larger economy and exploration systems have something solid to build on.</span></p>