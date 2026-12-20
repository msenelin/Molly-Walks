# Molly Walks v0.9

A portrait mobile-friendly endless walk starring Molly.

## Controls
- **AVOID**: jump over an approaching obstacle (puddle, person, cat or dog).
- **INVESTIGATE**: sniff or collect a point object (food, bone, stick, pigeon, squirrel, friend or shop).
- The relevant button highlights when an encounter enters the interaction window. Every encounter requires a reaction; missed obstacles cost a heart, while missed point opportunities pass by.

## Environments
The route cycles through five colorful city-street panoramas in the same illustrated style.

## Publish with GitHub Pages
Upload `index.html`, `README.md`, and the complete `assets` folder to the repository root. In **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.

No build step is required.


Additional illustrated assets: burger stand, cat, German shepherd, bone and stick are included in `assets/`.


Version 0.9 changes
- Every hazard and collectible is anchored to one shared ground baseline; transparent sprite padding is trimmed.
- Cat and German shepherd each use one normal and one reaction sprite; bone and stick each use one single sprite.
- The pigeon interaction uses a single grounded pigeon; it only flies after Molly investigates it.
- Shop investigation popups read: 🌸 Flowers!, 🍦 Ice cream!, 🍔 Burgers!, and ☕ Coffee!. The Ice cream label belongs to the game/tobacco shop.
- Added two city-street backgrounds, for five city scenes in total.
