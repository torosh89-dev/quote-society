# The Quote Society

A lightweight, Wordle-inspired daily historical quote guessing game.

## Play locally
Download or clone this repository, then open `index.html` in a modern browser. This prototype is self-contained and does not require a build step, framework, package manager, API key, or backend.

## Publish with GitHub Pages
1. Create a GitHub repository, such as `quote-society`.
2. Upload the files in this project to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)`, then save.
6. GitHub Pages will provide a public website URL when deployment finishes.

## Game rules
- A historical quote is shown each day.
- Guess the author in five attempts.
- After an incorrect guess, clues compare profession, gender, era, and region.
- Matching traits are shown in green.

## Customising the game
The starter quote bank and game logic are currently contained in the `<script>` section near the bottom of `index.html`. Add or edit entries in the `people` array. Each entry uses these fields:

- `name`
- `gender`
- `era`
- `profession`
- `region`
- `quote`
- `source`

The current quote rotation is a front-end prototype. Adding or reordering entries can change which answer is selected for a date. A production release should use a fixed date-to-quote schedule and a larger, carefully fact-checked quote database.

## Prototype limitations
- Guesses and statistics are not persisted between visits.
- No accounts, leaderboard, backend, or anti-cheat system.
- Some sample quotations are commonly attributed or have disputed sourcing. Verify quotations against reliable primary sources before public launch.

## Licence
MIT. See `LICENSE`.
