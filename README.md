# spotify-playlist-timer

A single-page web app that fetches a Spotify playlist and shows when each song
will play — as elapsed time from the start of the playlist, or as clock times
from a start time or finish time you choose — with a live pointer to the song
that should be playing right now.

Live at: https://myelin.github.io/spotify-playlist-timer/ (once GitHub Pages is enabled)

## Setup

1. **Enable GitHub Pages:** repo Settings → Pages → *Deploy from a branch* →
   `main` / `(root)`. The whole app is `index.html` in the repo root.
2. **Create a Spotify app** at <https://developer.spotify.com/dashboard>:
   - Add the redirect URI `https://myelin.github.io/spotify-playlist-timer/`
     (the app shows the exact URI it expects under "How do I get a Client ID?").
   - Select *Web API*.
   - Under *User Management*, add any Spotify accounts that will use it
     (apps in the Personal/development tier only work for listed users).
3. Open the page, paste the app's **Client ID**, and click *Connect*.

No server or client secret is needed: login uses Spotify's Authorization Code
+ PKCE flow and tokens are kept in your browser's localStorage.

## Features

- Paste a playlist link / URI / ID, or pick from your own playlists.
- Timing modes: *From 0:00* (elapsed offsets only), *Start at…*, *Finish at…*.
- Live "now playing" card with progress, next song countdown and time remaining.
- Nudge buttons (±1s/10s/1m) to line the schedule up with actual playback.
- Optional gap between songs (negative for crossfade).
- The fetched playlist and settings are saved locally, so a reload keeps working.

## Notes

Spotify's 2026 API changes may limit apps in the Personal/development tier to
reading the contents of playlists you own or collaborate on, and
Spotify-generated/editorial playlists are not available to third-party apps.
If a playlist won't load, copy its songs into a playlist of your own.

## Local testing

Spotify only allows `https` or loopback redirect URIs, so serve it on 127.0.0.1:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

and add `http://127.0.0.1:8000/` as a redirect URI in your Spotify app.
