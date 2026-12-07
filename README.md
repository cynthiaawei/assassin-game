# Assassin — secret social missions

A mobile-friendly party game originally created for my 21st birthday party. Players secretly complete social challenges to eliminate their targets and become the last agent standing.

## How to play

1. **Join:** Scan the host's QR code or open the shared game link, enter your name, and wait for the host to start.
2. **Receive your secret mission:** You will be assigned a target (another player) and a challenge to complete with them. Keep your assignment secret.
3. **Complete your mission:** Get your target to perform the challenge without giving yourself away. For example, get them to give you a high five or recommend a song.
4. **Mark it complete:** Once you have fairly completed the challenge, press **Mission completed**. Your target is eliminated, you earn one point, and you normally inherit their target and mission. The game may assign a replacement mission or introduce a queued player instead.
5. **Keep playing:** Complete more missions and avoid being eliminated. Be the last agent standing!

### Rerolls and skips

- Everyone starts with one free reroll and earns another after every three eliminations. Unused rerolls accumulate.
- Rerolling changes your mission, not your target.
- If a mission makes you uncomfortable, use **uncomfortable with this mission? skip**. Comfort skips are unlimited, do not consume rerolls, and keep your target. A replacement requires an available unused mission.
- Always respect other players' boundaries. Never pressure anyone into completing a challenge.

### Eliminations, disputes and late arrivals

- If eliminated unfairly, press **Dispute elimination** and speak to the player who eliminated you. They can reverse or uphold the elimination. If you still disagree, speak to the host, who can revive players.
- Late arrivals can join while registration is open. They enter a queue and are admitted when a spot becomes available, usually after an elimination.
- If you voluntarily leave, you can use **Rejoin game** before the game ends. Use the same browser and device to retain your session.
- The live leaderboard shows player names, scores, statuses and the remaining player count. Other players' secret assignments are not shown there.

### Winning

The last active player wins once registration is closed, the queue is empty and outstanding disputes are resolved. If the host ends the game early (for example, when the party ends), the active player with the most eliminations wins. Tied highest scores produce joint winners.

## Hosting a game

1. Open the deployed website with `/host` appended to its URL and sign in using the host password.
2. Add or edit challenges in the **Missions** tab. Use `{target}` as a placeholder for the assigned player's name.
3. Share the guest link or display the joining QR code from the **Game** tab.
4. Start the game once at least two players have registered.
5. Use the dashboard to manage players, missions, registration and disputes. Close registration when no more guests are expected.
6. End the game when appropriate, or reset it to clear players and game history while preserving the mission bank.

## Can anyone play?

Yes. Anyone with the publicly hosted guest URL can join when registration is open and the server is available. Players only need a modern web browser and an internet connection; no account, download or GitHub access is required. The host alone needs the host password.

All players in one event must use the same deployment. The application currently supports one shared game per server, not separate rooms for multiple events. To host independent simultaneous games, deploy separate instances with separate storage.

Keep the same browser/device throughout the game because player sessions are stored locally in the browser.

## Run locally

Requires Node.js 18 or later and npm.

```bash
cd party-game-v4
npm install
HOST_PASSWORD='replace-with-a-private-password' npm start
```

- Guest page: http://localhost:3000/
- Host page: http://localhost:3000/host

To play on the same local Wi-Fi, share the host computer's LAN IP address instead of localhost and ensure the firewall permits connections.

## Deploy online

Use a Node.js hosting service such as Render. Configure:

- Root directory: `party-game-v4`
- Build command: `npm install`
- Start command: `npm start`
- `HOST_PASSWORD`: a strong private password
- `DATABASE_URL`: PostgreSQL connection string for persistent storage, or configure `DATA_FILE` on a persistent writable volume
- `PORT`: supplied by the hosting provider, or defaults to 3000 locally

Use HTTPS and one application instance per game. Share the resulting public URL with guests. Without persistent storage, game progress may be lost on restart or redeployment.

This application is designed for small private events, not an unrestricted public multi-tenant service. The guest link is not an access-control mechanism: anyone who obtains it can attempt to join while registration is open. Player names and scores are visible on the leaderboard. Reset the game after an event and manage stored data appropriately.
