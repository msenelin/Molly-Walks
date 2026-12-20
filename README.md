# Molly Walks

A portrait-format, mobile-first cartoon dog-walking game. Molly encounters visual distractions along a colorful city street. Every event needs a quick player reaction.

## Controls

Use the large hand-and-leash button beneath the game:

- **1 tap:** hold the leash.
- **2 taps:** distract Molly with a treat.
- **4 quick taps:** say “NO!” — leash and treat together.

The event timer runs while an obstacle is active. If the player does nothing, Molly makes her own choice: she may eat street food, chase a squirrel, bark at birds, jump up at a passer-by, or startle a child.

## Sound

Sound effects are generated in the browser with the Web Audio API. The game includes Molly's barks, an angry reaction, a crying reaction, tummy rumbles, and reward sounds. Tap the speaker icon to mute or unmute.

## Run locally

Open `index.html` in a browser. For local testing, a simple static server is recommended because browsers may restrict some file-based asset loading.

## Publish with GitHub Pages

1. Upload `index.html`, `README.md`, `.nojekyll`, and the complete `assets/` folder to the repository root.
2. In **Settings → Pages**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then save.

The game is designed for a narrow, portrait mobile screen. No build step or external library is required.
