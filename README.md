# Video-Calling-App-Backend

Real-time room signaling server for a WebRTC video calling application (guided project — room signaling backend, distinct from media streaming). Paired with [`Video-Calling-App-Frontend`](https://github.com/dilshazhussain832/Video-Calling-App-Frontend).

## Tech Stack

- **Runtime & Language:** Node.js, TypeScript 5
- **Server & Real-Time Signaling:** Express 5, Socket.IO 4, UUID
- **Configuration & Tooling:** `dotenv`, TSLint, Nodemon, Concurrently

## Project Structure

- `src/index.ts` — Express + HTTP + Socket.IO server entry point with CORS configuration and `roomHandler(socket)` registration
- `src/config/serverConfig.ts` — Server environment configuration
- `src/handlers/roomHandlers.ts` — In-memory room state (`rooms: Record<string, string[]>`) and Socket.IO room signaling handlers
- `src/interfaces/IRoomParams.ts` — TypeScript interface for room/peer parameters

## Socket.IO Events (`src/handlers/roomHandlers.ts`)

- **`create-room`**: Generates a UUIDv4 `roomId`, joins the socket to the room, initializes the room participant list, and emits `room-created` with `{ roomId }`.
- **`joined-room` (`{ roomId, peerId }`)**: Adds `peerId` to the room, joins the socket to `roomId`, listens for `ready` to broadcast `user-joined` (`{ peerId }`) to other participants in the room, and emits `get-users` (`{ roomId, participants }`).

## Scripts (`package.json`)

- `npm run build` — Runs `prebuild` (`tslint -c tslint.json -p tsconfig.json --fix`) and compiles TypeScript via `tsc`
- `npm run watch` — Watches and compiles TypeScript (`tsc -w`)
- `npm start` — Runs `prestart` (`npm run build`) then starts the compiled server via `nodemon .`
- `npm run dev` — Runs `npm run watch` and `npm start` concurrently

## PeerJS Note

When pairing this signaling backend with [`Video-Calling-App-Frontend`](https://github.com/dilshazhussain832/Video-Calling-App-Frontend), also run a local PeerJS server (as noted in `src/handlers/roomHandlers.ts`):

```bash
peerjs --port 9000 --key peerjs --path /myapp
```
