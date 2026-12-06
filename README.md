# Blossoming Sekai Card Service (retired)

This service is retired and the repository is archived. It no longer runs, and
`sekaicard.azaken.com` has been taken down.

## What replaced it

[Blossoming Sekai's Miku](https://github.com/Azaken1248/Blossoming-Sekai-s-Miku) now draws the ID
cards itself:

- `/card` in Discord renders the card inside the bot, with no extra service.
- `GET https://sekaiapi.azaken.com/api/v1/users/:discordId/card.png` serves the same card as a PNG,
  with `ETag` and `304` answers, and follows each member's profile privacy.
- Share links are `https://sekaiapi.azaken.com/share/user/:discordId`.

## What this service did

An Express app that opened the website's profile page in headless Chrome (puppeteer), took a
screenshot of the ID card and cached it on disk. Its routes were `GET /api/card/:id`,
`POST /api/regenerate/:id`, `GET /api/health`, `GET /api/cache/status` and a regeneration page at
`/regenerate`.

It was retired because every card needed a full browser render, the cache lived on one disk, and
the only caller was Miku. Rendering in Miku removed the network hop, the browser and the second
deployment.
