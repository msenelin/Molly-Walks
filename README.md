# Molly's Walk

A portrait, mobile-friendly runner game. Molly the springer spaniel is out for a walk in the city: jump over puddles, people, cats and big dogs, grab treats, bones and sticks, chase squirrels and hold to sniff outside shops. The further you get, the faster it goes.

**Controls:** tap anywhere / Space / Up arrow to jump. Hold the Sniff button / Down arrow / S to sniff.

## Run it

It is a static page with no build step.

- **Locally:** open `index.html` in a browser (or serve the folder, e.g. `python3 -m http.server`).
- **GitHub Pages:** push these files to a repository, then go to Settings > Pages and choose the branch and the root folder.

## Files

- `index.html` - the whole game (HTML, CSS and JavaScript). Music and sound effects are generated in the browser with the Web Audio API, so there are no audio files.
- `assets/` - sprite images and the street background.

The cat, German shepherd, hamburger restaurant, bone and stick are drawn in code inside `index.html`.
