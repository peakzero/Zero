# Zero

A single-file game launcher by Peak. Open `index.html`.

- `index.html` – the launcher (UI, theming, feed loader).
- `games.json` – the feed: one entry per game/slide. Fetched from this repo's `main` branch.
- `games.example.json` – schema example.
- `media/<game-id>/` – `logo.png`, `poster.jpg`, and optional gameplay clips (`*.webm`).

Entry fields: `id`, `title`, `tagline` (`\n` = line break), `videos[]`, `poster`, `logo`, `art`, `url`, `accent`.
Relative paths resolve against `games.json`.

Melatonin is by Half Asleep, ported to WebGL by Zaddy, used with permission (non-commercial).
