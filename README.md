# Revise Computing – Student Games Arcade

Live at https://games.revisecomputing.co.uk

Plain static site, no build step. Vercel redeploys on every push to `main`.

## Add a game
1. Create `games/<slug>/index.html` (the whole game in one HTML file; extra assets go in the same folder).
2. Add an entry to `games.json`:
   ```json
   { "slug": "my-game", "title": "My Game", "by": "Student name",
     "description": "One or two sentences.", "genre": "Platformer",
     "controls": "Keyboard", "accent": "#3fb6ff", "added": "YYYY-MM-DD",
     "thumbnail": "thumb.png" }
   ```
   `by` and `thumbnail` are optional. Newest `added` shows first.
3. Commit and push.
