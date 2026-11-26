# Sauti Music
Web music player using the public Audius API. No ads added. No build step.

## Put it online (GitHub Pages, works from the browser)
1. Create a new public repository on github.com.
2. "Add file" > "Upload files": upload everything in this folder, then commit.
3. Settings > Pages > Deploy from a branch > main, / (root) > Save.
4. Open the link GitHub shows, in Chrome on your phone, then menu > "Add to Home screen".

## Optional
Create a free API key at api.audius.co/plans and paste it into API_KEY in app.js.
Never put the bearer token or secret in this app.

## Limits
- Catalog is Audius only (mostly independent artists).
- Offline saving appears only for songs the artist marked downloadable.
- Playlists and saved songs live in this browser; clearing site data deletes them.
- Background playback depends on the phone's browser.
