# Revise Computing – Student Games Arcade

Live at https://studentgames.revisecomputing.co.uk

Plain static site, no build step. Vercel redeploys on every push to `main`.

## Add a game
1. Create `games/<slug>/index.html` (the whole game in one HTML file; extra assets go in the same folder).
2. Add an entry to `games.json`:
   ```json
   { "slug": "my-game", "title": "My Game", "by": "Student name",
     "description": "One or two sentences.", "genre": "Platformer",
     "thumbnail": "thumb.png" }
   ```
   `by` and `thumbnail` are optional. Newest `added` shows first.
3. Commit and push.

## Share image
`og.png` (1200x630) is the preview LinkedIn and other sites show. Regenerate it when the featured games change.

Links back to revisecomputing.co.uk carry `utm_source=studentgames` so the visits show up in analytics.
