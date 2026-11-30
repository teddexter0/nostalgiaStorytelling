# nostalgiaStorytelling

An independent childhood television archive and the frontend for [CineScope’s Nostalgia Storytelling](https://cine-scope-red.vercel.app/nostalgia-storytelling/index.html).

Search TVmaze, pick an episode or write a scene from memory, and save what it taught you. Six suggestions are ranked using editorial theme tags, an optional theme filter and matching CineScope ratings/watchlist activity when the companion is opened on CineScope. Guest reflections stay in the current browser. CineScope reflections use the signed-in user’s private Firestore archive through same-origin APIs.

Serve this directory with any static HTTP server. The three application files, catalog and icon are also mirrored at `public/nostalgia-storytelling/` in [CineScope](https://github.com/teddexter0/cineScope) for the same-origin session and data API. To update the integration, copy `index.html`, `styles.css`, `app.mjs`, `catalog.mjs` and `rewind.svg` together. Node can run `node --check app.mjs` and `node --check catalog.mjs`.

Show and episode metadata are sourced from [TVmaze](https://www.tvmaze.com/api) under CC BY-SA. Editorial reflections link to their episode sources.
