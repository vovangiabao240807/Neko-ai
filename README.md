# Caro Legends

MVP website for 15x15 Gomoku:
- Account registration/login (bcrypt password hashing), SQLite persistent accounts/progress.
- Online casual/ranked matchmaking using Socket.IO.
- Ranked rating, leaderboard, match history.
- Daily missions and claimable coin rewards.
- Local PvE endless-floor mode with five AI difficulty settings.

## Run locally
1. Install Node.js 20+.
2. In this folder run `npm install`.
3. Run `npm start`.
4. Open http://localhost:3000 in two browser windows/devices to test matchmaking.

## Important notes
- Online matchmaking requires the server to be running and reachable by all players. Deploy this Node app to a host that supports persistent storage and WebSockets.
- The included PvE opponent is a lightweight heuristic AI, not a deep-learning engine. Floors are unbounded and difficulty/floor influence its move selection.
- This is an MVP foundation, not a production-ready competitive service. Before public launch, add rate limiting, CSRF protection, stronger session storage, server-side game timeouts, reconnect handling, anti-cheat validation, moderation/reporting, backups, and HTTPS.
- Set `SESSION_SECRET` to a long random secret in production. Keep the SQLite database on persistent storage.
- Current matchmaking pairs the next two players in the same mode; it does not yet use rating-range matching.
- Ranked rating adjustment is currently a fixed +25/-20 and should be tuned after playtesting.
