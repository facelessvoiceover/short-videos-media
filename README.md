# short-videos-media

Public hosting for the ShortFactory videos (the code lives in the private repo `Short-Videos`).
Each finished video is committed to `main` as `<id>.mp4` (at most 19 MB) and served by jsDelivr:

    https://cdn.jsdelivr.net/gh/facelessvoiceover/short-videos-media@<commit sha>/<id>.mp4

Always pin the full commit sha. Do not rewrite history: scheduled posts hold links with these shas.
