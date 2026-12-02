# TERRITORY v2.0 — STATION DOMINION

TERRITORY has been rebuilt around station champions and muscular character duels. The previous polygon territory-claiming gameplay, four-colour team system, and old BOT territory capture loop are not used by this frontend.

## Deploy

1. Unzip this package.
2. Upload the **contents** of `TERRITORY_v2.0/` to the root of the existing GitHub repository.
3. Keep the folder structure: `index.html` and `assets/fighter.png` must be side by side as shown.
4. Commit and push. Vercel should deploy the new `index.html` from the repository root.

The Supabase URL and publishable key are already configured in `index.html`. The publishable key is intended for browser use; no service-role key is included.

## Implemented in this build

- Dark, mobile-first station-war interface and Leaflet map.
- 40 Tokyo station hubs with influence circles (not claimed polygons).
- Adult, shirtless muscular fighter artwork.
- Supabase Auth sign-in / sign-up.
- Fighter creation and one home station per fighter.
- 200 BOT fighters, five initial BOT entrants per station.
- BOT stat progression every 15 minutes.
- Virtual protein item pickup with server-side 75 m proximity check.
- Protein item replenishment every 30 minutes.
- Training items that improve fighter attributes and station rating.
- Station local ranking, weekly champion / runner-up fields, and weekly rivalry flow.
- Station-to-station duels restricted to equal or one-rank-higher independent stations.
- A station defeated in an inter-station duel becomes a subordinate station; its local champion remains in place.
- Winner station rank promotion to the defeated station's rank when the winner beats a higher-rank station.
- Subordinate station independence gauge and independence duel flow.
- Support-power allocation from a suzerain station to its subordinate stations.
- GPS walk recording and expedition activity.

## Supabase backend

The v2 schema and functions have already been applied to project `ejinnfazjryfgpawndfw` in `ap-northeast-1`. The database was changed additively. Legacy tables such as `territories`, `bot_territories`, `territory_lines`, and the four legacy teams were **not deleted**; v2 does not query them.

New tables:

- `game_stations`
- `game_fighters`
- `game_station_entries`
- `game_station_relations`
- `game_duels`
- `game_independence_wars`
- `game_items`
- `game_inventory`
- `game_activity`
- `game_support`

Game RPCs include `game_join_station`, `game_start_local_rivalry`, `game_start_duel`, `game_resolve_bot_duel`, `game_accept_duel`, `game_resolve_accepted_duel`, `game_start_independence`, `game_start_independence_duel`, `game_record_activity`, `game_collect_item`, `game_train`, and `game_allocate_support`.

Scheduled jobs:

- `territory-v2-bot-training` — every 15 minutes.
- `territory-v2-protein-respawn` — every 30 minutes.
- The legacy GPS-line expiry cleanup remains active. The old BOT territory capture resolver remains disabled.

## Current limitations / next development pass

- The station catalogue is a 40-station Tokyo prototype. Base ranks and influence radii are gameplay placeholders, not a verified official passenger-volume ranking.
- BOTs have seeded profiles and automated training/rivalry behavior; richer BOT personalities, travel patterns, and match tactics are future work.
- Human-vs-human duels use a challenge / accept flow; the combat result is currently an attribute-based simulated resolution, not a real-time action combat engine.
- The weekly champion lock is in place, but the weekly runner-up qualification and BOT scheduling still need broader playtesting.
- The fighter art is one initial champion concept; individual faces, body types, animations, and progression stages remain to be designed.
- GPS walk / expedition rewards are prototype values and require anti-cheat hardening before public launch.

## Safety and privacy

The frontend only contains a Supabase publishable key. Database writes are routed through authenticated RPCs and the v2 tables have RLS enabled. Do not add a service-role key to this file.
