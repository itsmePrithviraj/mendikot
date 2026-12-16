# Multiplayer: how the pieces work

Private four-player tables run on Cloudflare Workers, SQLite-backed Durable Objects and plain WebSockets (no Socket.IO or Colyseus). They share the React interface and the rules engine with offline practice.

| File                          | Role                                                         |
| ----------------------------- | ------------------------------------------------------------ |
| `server/index.ts`             | Worker entry: static app, origin check, rate limits, routing |
| `server/room.ts`              | `GameRoom` Durable Object: storage, sockets, alarms          |
| `server/room-model.ts`        | Pure room logic, unit-tested without a runtime               |
| `server/session.ts`           | Guest session tokens and cookies                             |
| `server/http.ts`              | JSON responses and capped body reading                       |
| `src/multiplayer/protocol.ts` | Message types and limits shared by client and server         |
| `src/multiplayer/useRoom.ts`  | Browser connection: join, socket, reconnect, retries         |
| `src/game/view.ts`            | The private per-player game view                             |

## Run it on your computer

```sh
npm ci
npm run check:server
npm run dev:online
```

Open http://localhost:8787 and choose **Create a room** or **Join a room**. `dev:online` builds the frontend, then runs Cloudflare's local runtime through Wrangler. No Cloudflare login is needed for this local server. Wrangler watches backend changes; run `npm run build` after changing frontend files. `npm run dev` remains the hot-reloading offline-practice frontend on Vite.

For four players on one computer, use four separate browser profiles or isolated browser contexts. Tabs in the same browser profile share a session cookie and therefore represent the same player, not four players. Opening the same seat in another tab replaces its previous connection rather than creating a second player.

Local Durable Object storage lives in `.wrangler/`, which is ignored by Git. Restarting Wrangler with that directory intact preserves saved rooms. Clearing the directory deletes local test rooms. Local and deployed storage are separate.

## Stage 1: the Worker is the front door

`server/index.ts` receives requests:

- `GET /api/health`: a small health response.
- `POST /api/rooms`: generate a random room code and create a room.
- `POST /api/rooms/:code/join`: join an available seat or recover the existing session.
- `GET /api/rooms/:code`: the authenticated player's current snapshot.
- `GET /api/rooms/:code/socket`: upgrade to an authenticated WebSocket connection.

Everything outside `/api/` is served from the built React application. One deployed Worker serves both frontend files and backend requests on the same origin. The service worker explicitly excludes `/api/` from its navigation fallback; online snapshots must never come from an offline cache.

The Worker uses a **binding** named `ROOMS` to reach Durable Objects. A binding is a connection Cloudflare provides to a configured resource; it is not a public API key.

## Stage 2: a Durable Object owns each room

`server/room.ts` defines `GameRoom`; the decisions it makes live in `server/room-model.ts` as pure functions. The Worker uses `env.ROOMS.getByName(code)` to find the object for that particular room code. Every player at that table reaches the same logical object.

The object stores the full authoritative state: player credentials, seats, readiness, game, revision, accepted-action IDs, and deadlines. Its storage is SQLite-backed; this implementation uses the typed key/value storage API on that SQLite storage. We do not need a separate database service for these room snapshots.

`wrangler.jsonc` declares:

- `main`: the Worker entry file.
- `assets`: where the built frontend files are located.
- `durable_objects.bindings`: the name and exported class for our rooms.
- `migrations`: the initial creation of the SQLite-backed object class. This is a Cloudflare class/storage migration, not a migration of local practice saves. Do not edit an already-deployed migration to rename or reset a class; add a new migration when needed.
- `ratelimits`: coarse guest room-creation and connection-attempt throttles.

`wrangler types` generates runtime and binding types in `worker-configuration.d.ts`. The generated file is ignored; `npm run check:server` regenerates it before checking the backend.

## Stage 3: identify players without accounts

Creating or joining a room gives the browser a random 256-bit token in a room-scoped, HttpOnly, SameSite=Strict cookie (also Secure on HTTPS). JavaScript cannot read that token. The server stores its SHA-256 hash, and derives the player's seat from that session. A client-supplied seat cannot impersonate another player.

The room code is an invitation, not a seat credential. It is safe to put in the invite URL. `sessionStorage` remembers only the room code for that tab. Clearing cookies loses the ability to reclaim a reserved seat; guest identity does not transfer automatically to another device.

Mutating requests and WebSocket upgrades must carry the same origin as the game. No credentials or private hands are put in URLs, public broadcasts, or frontend local saves. The Worker reads POST bodies into memory (at most 2 KB, otherwise `413`) before forwarding them to a room.

## Stage 4: WebSockets carry requests and private snapshots

`src/multiplayer/useRoom.ts` opens the browser connection. The client submits a command:

```json
{
  "id": "unique-action-id",
  "revision": 12,
  "action": { "type": "play", "cardId": "hearts-10" }
}
```

`parseCommand` in `server/room-model.ts` checks the message shape; `applyCommand` checks it against the current room. Card legality, trump selection and scoring come from `src/game/engine.ts`.

The object runs one handler at a time, saves the new state and receipt before acknowledging the action, then sends each player a separate snapshot. The browser keeps at most one unacknowledged command.

- **Retries apply once.** The last 64 accepted IDs per player are kept; a retry of one is acknowledged without being applied again.
- **Moves need the current revision.** A card, trump, mode, seat or start command made from an older snapshot is rejected with "The table changed", and the browser receives a fresh snapshot.
- **Two commands tolerate older snapshots,** because they cannot conflict with what changed. Readiness is accepted until the roster, teams, mode or deal change (`setupRevision`), so four friends can ready up at once. Leaving only releases the sender's own seat, so it is always accepted.

`src/game/view.ts` builds that snapshot's game view. It includes only the viewer's hand, legal card IDs, the other hand counts, public trick/score information, and public turn/dealer information. Neither the other hands nor the undealt reserve leaves the backend. Seat positions and team scores are rotated so the viewer is always at the bottom, with their partner opposite and their team labeled **Us**.

The frontend never declares a move successful before the server accepts it. It does not upload a locally saved practice game as an online game.

## Stage 5: timers, disconnections, and storage

A **Durable Object alarm** is a persisted server-side wake-up time. It runs independently of whether a player's tab is visible. We use alarms to collect completed tricks after 1.7 seconds, play bot turns, release abandoned seats, and expire inactive rooms.

**Bots.** Between deals the host can fill every empty seat with a bot (`{ type: "bot", add: true }`) or remove one (`{ type: "bot", add: false, seat }`). Bots are ordinary seats flagged `bot`: always present and ready, never signed in, and reported to clients with `bot: true` so the interface labels them. When it is a bot's turn, `botAt` is set one second ahead (longer straight after a deal) and saved with the room; the alarm's `advanceTimers` plays the bot's move with the same heuristics as solo play. Bots pause while any person is disconnected. A person joining a full room takes a bot's seat, a person may also swap into a bot's seat in the lobby, and when the last person leaves the bots go too. The host's **Start deal** counts as the host's own ready.

The next required deadline (`nextDeadline`) is saved atomically with the room snapshot. When the alarm fires, `advanceTimers` applies only what is due; a retried alarm finds the trick already collected and does nothing.

The WebSocket hibernation API keeps connections on Cloudflare's network while allowing idle object execution to stop. A `ping`/`pong` auto-response maintains client health checks without waking the object for each heartbeat. The object reconstructs state from storage and connection attachments when it wakes. In-memory variables alone are never the durable save.

If a socket drops:

1. The seat is held for two minutes after disconnection is detected. Readiness is kept, so a refresh in the lobby costs nothing.
2. New card/trump moves pause while any player is away. The others see who they are waiting for and a countdown.
3. The returning browser authenticates, obtains a fresh snapshot, and reopens its socket.
4. If an action acknowledgement was lost, the browser resends the same action ID.
5. If a player does not return in time, an active deal ends without a winner; their seat is released and the remaining players can refill the table.

A hard network loss may take a heartbeat interval to detect. There is no human turn timer while everyone remains connected in this initial friends-only version. Explicitly leaving an active deal ends it immediately for all players. The host role moves to another remaining player when the host's seat is released, and the lobby `notice` says who left. The dealer keeps rotating across abandoned deals. A finished deal's result stays visible to those who remain until a newcomer joins; newcomers always start in the lobby.

Opening the room in a second tab moves the seat there (the old socket closes with code `4001`). The old tab stops reconnecting and offers **Play here instead**. Opening an invite link in a browser that already holds a seat goes straight back to it.

Rooms expire after 24 hours without an accepted game/lobby action. This is short-lived room storage, not a permanent match history, account system, or leaderboard. Session cookies also have a 24-hour lifetime from issuance.

## Stage 6: interface

- `RoomLobby.tsx`: create/join form, invitation sharing, team seats, readiness, host start controls, and the in-game room sheet.
- `OnlineApp.tsx`: online table orchestration and connection state; it reuses the existing cards, table, score, sound, haptic, and settings components.
- `App.tsx`: selects practice or multiplayer. Local practice saving and bots remain separate.
- `TableIdentity`: supplies real player names and connection states instead of the practice bot names.

All four seats must be filled. Each human must be connected and each guest must be ready. The host starts the deal. Between deals a player can take an empty seat or swap with a bot. Changing teams or mode resets guest readiness. For a rematch guests ready up again and the dealer rotates.

## Verify

```sh
npm test
npm run check:server
npm run build
npx playwright install chromium
npm run test:e2e
npm run test:online
```

The online browser suite uses four isolated cookie jars against the real local Workers/Durable Objects runtime. It exercises both full game modes, private views, refresh recovery, rematches, authentication, duplicate messages, replacement tabs, leaving, and responsive room screens. A separate test stops and restarts the runtime with persisted storage, then verifies player identities, hands, and action deduplication survive. It is separate from the offline/PWA browser suite. CI runs both.

## Deploy to your Cloudflare account

[Mendikot on Cloudflare](https://mendikot-multiplayer.prithvirajgokule0607.workers.dev) serves the frontend and the room API on one origin. The initial November 4 deployment used commit `5bf9b26`. Four isolated browser sessions completed both modes with private hands, refresh recovery and rematches. A four-device playtest remains open.

### Automatic releases

Set `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` in [GitHub Actions secrets](https://github.com/itsmePrithviraj/mendikot/settings/secrets/actions). Use a [Cloudflare deployment token](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/) scoped to the account that owns `mendikot-multiplayer`. Keep the token out of the repository.

After checks pass, a push to `main` publishes the Worker, built site and room class together. Pull requests only run checks. The release job skips superseded commits and warns if credentials are missing. After adding credentials, run [Check game](https://github.com/itsmePrithviraj/mendikot/actions/workflows/ci.yml) manually on `main` to trigger a release without another commit. A manual run fails if secrets are missing.

The job compares the [live health response](https://mendikot-multiplayer.prithvirajgokule0607.workers.dev/api/health) with the Git commit and checks that the homepage references the expected JavaScript file. Check the **Verify the live Worker and website** step to confirm publication. Vercel builds the interface separately and does not run the Durable Objects backend.

### Manual fallback

From a clean checkout of the tested `main` commit, select the account that owns the Worker.

```sh
npx wrangler login
npx wrangler whoami
npm run deploy
```

Before public promotion, review the account's usage and budget settings and run a real four-device playtest. Rate limiting is deliberately modest: guest creation is limited per IP to approximately 12/minute and join/socket attempts to 120/minute per Cloudflare location; users behind the same network share those counters. Each socket also permits at most 40 messages per 10 seconds (valid or not; then it closes with `4008`), with a 2 KB message cap. A rejected command resyncs only its sender. These are basic abuse controls, not matchmaking, a global billing cap, or a solution to players sharing cards outside the application.

## Official references

- [Workers](https://developers.cloudflare.com/workers/)
- [Durable Objects](https://developers.cloudflare.com/durable-objects/)
- [WebSockets and hibernation](https://developers.cloudflare.com/durable-objects/best-practices/websockets/)
- [Durable Object alarms](https://developers.cloudflare.com/durable-objects/api/alarms/)
- [Rate limiting](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/)
