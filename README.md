# Hide & Seek — multiplayer GPS web app

This is a real web app project, not just a mockup. The frontend is static HTML/CSS/JavaScript and can be published with GitHub Pages. Supabase provides anonymous player identities and the private database/RPC API.

## What is included

- Create a private 8-character room code or join one.
- A live Leaflet/OpenStreetMap map with GPS player markers.
- The host draws a custom polygon play area on the map.
- The host chooses the number of seekers and game length before creating the room. The host selects the exact players who will be seekers in the lobby; the server validates and locks those choices when the game starts.
- Default game length: 4 hours.
- Seekers constantly see hiders. Hiders see other hiders and see seekers during the reveal window every 10 minutes (default 30 seconds).
- If a reliable GPS fix places a player outside the play area, that player gets a beep and a 30-second return countdown. The host sees a boundary alert.
- Host-only toolbox: start a smooth red-border shrink to a chosen final size (20–80%) over 20 minutes, or shrink the current border immediately. The timed shrink pauses and resumes with the game.
- Pause, resume, end, remove a lobby player, copy room code, and leave game.
- Location coordinates are not directly readable from the database. The SQL API returns only the location markers permitted for the signed-in player's role.

## 1. Create a Supabase project

1. Open [Supabase](https://supabase.com/) and create a project. The Free plan is enough for a small test game within its published quotas; free projects may pause after a period of inactivity.
2. In your project, open **Authentication → Sign In / Providers** and enable **Anonymous Sign-Ins**.
3. Open **SQL Editor**, create a new query, paste the entire contents of `schema.sql`, and run it.
4. Open **Project Settings → API** (or the API keys section). Copy the **Project URL** and the **publishable/anon public key**.
5. Open `config.js` and replace the two placeholder values. Do not use the `service_role` key. The public key belongs in a browser app; the database permissions and SQL functions are what protect game data.

Supabase docs: [Anonymous sign-ins](https://supabase.com/docs/guides/auth/auth-anonymous) · [Pricing](https://supabase.com/pricing)

## 2. Publish on GitHub Pages

1. Open your existing `HideAndSeek` GitHub repository.
2. Upload/replace these files in the repository's root: `index.html`, `styles.css`, `app.js`, and `config.js`. Keep `schema.sql` and `README.md` in the repository too so you have the setup files.
3. Commit the changes to the branch used by GitHub Pages (usually `main`).
4. In GitHub, open **Settings → Pages** and make sure it publishes from the root of that branch.
5. Open the published HTTPS website on your phone. The browser needs HTTPS for GPS access.

## 3. Play a test game

1. Open the website on two devices or two separate browser profiles.
2. Each player enters a name, checks the location-sharing consent box, and allows location access.
3. One player creates the room and shares the 8-character code with the others.
4. The host draws the play area by tapping/clicking at least three corners on the map. Finish the polygon by tapping/clicking its first point.
5. The host selects exactly the configured number of seekers using **MAKE SEEKER**, then presses **Start Game**. Everyone in the lobby can see the selected players; only the host can change the selection. The server verifies the selection before starting.
6. Keep the website open while playing so GPS updates can be sent. Leaving the page stops new location updates; old markers disappear from other players' maps after about 90 seconds.

## Safety and privacy notes

- Only invite friends who understand and agree that their live location is shared under the game's visibility rules.
- Use a public, agreed play area that everyone can safely reach. Do not set boundaries through roads, private property, water, construction sites, or other unsafe places. Make sure a parent/guardian knows the plan.
- A phone browser may suspend GPS updates when the screen is locked or the tab is in the background. Keep the site open and check the GPS indicator.
- GPS is approximate. This project only enforces the boundary when reported accuracy is 60 metres or better, so warnings may be delayed or absent when GPS is poor.
- The 30-second boundary warning is enforced when the player's browser sends another location update. If the phone loses signal or the page is closed, no web app can guarantee an immediate alert.
- A browser may block sound or notifications until the player has interacted with the page. The in-page alert still appears when a location update arrives.
- Anonymous accounts are tied to the browser's saved session. Clearing browser data or switching devices creates a new anonymous identity; a player may need to rejoin the room.

## Important technical details

- This app uses client polling about every 4.5 seconds rather than a persistent realtime subscription. That is simpler for GitHub Pages and small friend-group testing.
- Only `hs_get_game_state` returns other players' coordinates, and it filters them on the database server by role and game phase.
- Direct client reads and writes to `hs_games` and `hs_players` are revoked. Do not add broad read policies to these tables.
- Do not publish a Supabase service-role key. It must never be placed in frontend code.
- If you change the reveal interval from 10 minutes, update the value passed by the create-game call and the on-screen rules text together.


## Updating an existing deployment with host-selected seekers

1. Replace `app.js`, `index.html`, and `styles.css` with the updated files in this update. Keep your existing `config.js` so your Supabase URL and publishable key are not overwritten.
2. Open Supabase Dashboard → SQL Editor and run the complete updated `schema.sql`. It adds the `selected_seeker` column safely and creates the host-only `hs_set_seekers` RPC.
3. Commit and push the updated files to GitHub Pages.
4. Create a new lobby. The host must select exactly the configured number of seekers before Start Game becomes available.


## Updating with the 20-minute shrinking border

1. Replace `index.html`, `styles.css`, and `app.js` in your GitHub repository. Keep your existing `config.js`.
2. Run the complete updated `schema.sql` in Supabase SQL Editor. It safely adds the shrink fields and the host-only `hs_start_boundary_shrink` function.
3. Push the changes and reload the site on every phone.
4. Start a game as usual. Once the game is running, the host can choose a final border size (20–80%) and press **Start 20-minute shrink**. Everyone sees a notification, and the red boundary gradually contracts over 20 minutes. The GPS boundary checks use the same shrinking shape on the server. Pausing the game also pauses the shrink timer.

## Host toolbox and seeker button troubleshooting

- The host-only toolbox offers both a 20-minute shrink and an immediate shrink using the selected target size.
- The seeker selection button saves partial selections through `hs_set_seekers`; the server only requires the exact configured count when the host presses **Start Game**. The updated SQL grants that RPC to authenticated players and requests a PostgREST schema-cache reload.
- If Supabase still reports that `hs_set_seekers` is missing, run the full `schema.sql` in SQL Editor and wait for it to finish successfully before reloading the site.
