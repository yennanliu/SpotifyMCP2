# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run build           # Compile TypeScript to dist/
npm run dev             # Watch mode compilation
npm run lint            # Type-check without emitting (tsc --noEmit)
npm test                # Run Jest test suite
npm run test:watch      # Jest in watch mode
npm run test:coverage   # Jest with coverage report (70% threshold)
npm run test:integration  # Build + run both manual integration scripts
npm start               # Run the compiled MCP server
```

To run a single test file:
```bash
npx jest tests/spotify_api.test.ts
```

## Architecture

This is a **Model Context Protocol (MCP) server** that exposes Spotify playback controls as MCP tools. It runs over stdio and is registered in Claude Desktop's `claude_desktop_config.json`.

### Request flow

```
Claude Desktop → MCP stdio transport → src/index.ts (tool router)
                                            ↓
                                    src/tools/*.ts (tool handlers)
                                            ↓
                                    src/spotify_api.ts (SpotifyApiClient)
                                            ↓
                                    src/auth.ts (SpotifyAuth / token refresh)
                                            ↓
                                    Spotify Web API
```

### Key layers

- **`src/index.ts`** — MCP server entry point. Registers `ListToolsRequestSchema` and `CallToolRequestSchema` handlers, routes each tool name to its handler, and normalizes errors for MCP responses.
- **`src/spotify_api.ts`** — `SpotifyApiClient` wraps `spotify-web-api-node`. All Spotify calls go through `executeWithRetry()`, which handles automatic token refresh (401), exponential backoff for rate limits (429), and service unavailability (503).
- **`src/auth.ts`** — `SpotifyAuth` manages the OAuth2 token lifecycle: generates auth URLs, exchanges codes, refreshes tokens, and tracks expiry with a 60-second safety buffer. Tokens are stored in memory only.
- **`src/tools/`** — One file per tool group (`search.ts`, `playback.ts`, `playlist.ts`, `device.ts`). Each exported function takes a `SpotifyApiClient` and returns a formatted string for the MCP response.
- **`src/types.ts`** — Shared TypeScript interfaces (`SpotifyTrack`, `SpotifyPlaylist`, `SpotifyDevice`, `PlaybackState`, `SpotifyConfig`, etc.).

### MCP tools exposed

| Tool | File |
|------|------|
| `search_tracks` | `tools/search.ts` |
| `play_track`, `playback_control`, `get_current_playback`, `add_to_queue` | `tools/playback.ts` |
| `get_user_playlists`, `get_playlist_tracks` | `tools/playlist.ts` |
| `get_available_devices` | `tools/device.ts` |

### Environment variables (required)

```
SPOTIFY_CLIENT_ID
SPOTIFY_CLIENT_SECRET
SPOTIFY_REDIRECT_URI   # must match Spotify Dashboard (default: http://localhost:3000/callback)
SPOTIFY_REFRESH_TOKEN  # obtained once via get-refresh-token.js
```

### Token acquisition

Run `node get-refresh-token.js` to perform the initial OAuth flow and obtain a refresh token. The refresh token does not expire unless explicitly revoked.

### Claude Desktop registration

```json
{
  "mcpServers": {
    "spotify": {
      "command": "node",
      "args": ["/absolute/path/to/dist/index.js"],
      "env": {
        "SPOTIFY_CLIENT_ID": "...",
        "SPOTIFY_CLIENT_SECRET": "...",
        "SPOTIFY_REDIRECT_URI": "http://localhost:3000/callback",
        "SPOTIFY_REFRESH_TOKEN": "..."
      }
    }
  }
}
```

Always run `npm run build` before restarting Claude Desktop after code changes.

### Important constraints

- The server uses ESM (`"type": "module"` in package.json). Internal imports must use `.js` extensions even for `.ts` source files.
- Playback control tools require **Spotify Premium**.
- At least one Spotify device must be open and active for playback tools to work.
- All tool responses are plain strings; errors are returned as `isError: true` MCP responses rather than thrown.
