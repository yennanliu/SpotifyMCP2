---
Step 1 — Get Spotify credentials

1. Go to https://developer.spotify.com/dashboard and log in
2. Click Create app
3. Fill in any name/description, set Redirect URI to exactly http://localhost:3000/callback, check
Web API
4. Save — you'll see your Client ID and Client Secret

Step 2 — Get your refresh token

Run this in your terminal (it will open a browser):

! node /Users/jliu/SpotifyMCP2/get-refresh-token.js

It will prompt for your Client ID and Client Secret, open a browser for Spotify auth, then print
your refresh token and the full .env content to copy.

Step 3 — Create your .env file

Once you have the values, paste the output into /Users/jliu/SpotifyMCP2/.env:
SPOTIFY_CLIENT_ID=...
SPOTIFY_CLIENT_SECRET=...
SPOTIFY_REDIRECT_URI=http://localhost:3000/callback
SPOTIFY_REFRESH_TOKEN=...

Step 4 — Register with Claude Desktop

Add this to ~/Library/Application Support/Claude/claude_desktop_config.json (create it if it
doesn't exist):

{
  "mcpServers": {
    "spotify": {
      "command": "node",
      "args": ["/Users/jliu/SpotifyMCP2/dist/index.js"],
      "env": {
        "SPOTIFY_CLIENT_ID": "your_client_id",
        "SPOTIFY_CLIENT_SECRET": "your_client_secret",
        "SPOTIFY_REDIRECT_URI": "http://localhost:3000/callback",
        "SPOTIFY_REFRESH_TOKEN": "your_refresh_token"
      }
    }
  }
}

Then fully quit and reopen Claude Desktop (Cmd+Q, not just close the window).


Step 5 - exit and check if MCP install installed

```
⏺ Done. Now:

1. Quit Claude Desktop completely — press Cmd+Q (not just close the window)
2. Reopen Claude Desktop

Once it's back, you should see a hammer icon (tools) in the chat input area indicating MCP tools
are loaded. You can test it by asking Claude Desktop:
1. "What's currently playing on Spotify?"
2. "Search for songs by The Beatles".
```
