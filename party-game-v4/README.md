# Assassin — secret social missions

A mobile-friendly party game. Requires Node.js 18+; no npm dependencies, no Firebase account. All guests use the same URL. The host uses `/host`.

## Run on your Mac
1. Install Node.js if needed: https://nodejs.org/
2. Unzip the project and open Terminal in its folder.
3. Run `HOST_PASSWORD='replace-with-your-own-private-password' npm start`.
4. Open http://localhost:3000/host and sign in. Guest page: http://localhost:3000/.

## Make it accessible at the party
Deploy the project to a Node.js hosting service (for example Render or Railway) using the start command `npm start`. Set `HOST_PASSWORD` to a private strong password in the service's environment settings. Use one server instance and a persistent volume; set `DATA_FILE` to a writable path on that volume (e.g. `/data/game.json`). Without persistent storage, restarting or redeploying can lose game data. The server uses the platform's `PORT` variable. Use HTTPS. Pricing/availability varies by provider.

Alternatively, run on a laptop on the same Wi-Fi as every guest: find the laptop's local IP address, and share `http://YOUR_LOCAL_IP:3000/`. This only works if Wi-Fi allows devices to communicate and the firewall permits connections. Keep the laptop awake. Test on another phone first.

On the host Game tab, select Show joining QR code. The URL defaults to the current origin; replace localhost with the actual guest URL, then select Update QR code. Test the QR on cellular data if publicly hosted.

## Host workflow
Open `/host`, edit or bulk paste missions in Missions (use `{target}` for the guest name), then share the guest URL. Start once two or more have registered. Late arrivals can join until registration closes. Close registration before declaring a winner. End game manually to award the highest-scoring active player(s) if time runs out. Reset clears players and history but keeps the mission bank.

Guest sessions are stored in the browser; clearing site data or switching phones loses access. Duplicate names are blocked. The live leaderboard exposes names, scores and active status to guests; tell participants before joining. No other players' assignments are exposed through the guest API. Use friendly social tasks only and respect opt-outs. Delete the data file after the event to remove stored names and game history.

## Design notes
Updates poll the server approximately every 1.8 seconds. Single-process server serializes mutations and checks assignment versions to prevent stale completions. Late joins/revivals insert into the target circle, which changes one existing target. The completing player's current assignment is preserved when possible (not possible if they are the only active player). A dispute does not freeze play. Reversal revives the eliminated player with a fresh mission and deducts one point. Once the game ends, disputes cannot be submitted or resolved. Keep registration open until you are ready to finalize. Mission bank exhaustion blocks a new assignment until the host adds more missions. Use at least several dozen distinct missions for a large party. Host authentication is intentionally minimal for a small private event; do not use this as a public production service.

Tested API flows locally; public hosting and real multi-device browser tests still need to be done.
