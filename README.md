# Molly Walks v1.1

A portrait mobile-friendly endless walk starring Molly.

## Encounter rules

### Hazards
- **Lady / child** — **AVOID** walks past safely. **INVESTIGATE** makes Molly greet them and awards 12 points. Doing nothing makes the lady angry or the child cry and costs one life.
- **Cat / German shepherd** — **AVOID** walks past safely. **INVESTIGATE** or doing nothing triggers the cat's hiss or the shepherd's bark (with sound) and costs one life.
- **Puddle** — **AVOID** makes Molly jump over it. Walking through it makes Molly soaked and costs one life.

### Point opportunities
- **Cafe / gameshop / burger stand / flower shop** — **INVESTIGATE** displays the matching scent label and awards 25 points.
- **Pigeons / squirrel** — Walking past or pressing **AVOID** has no effect. **INVESTIGATE** awards points; Molly chases them and they flee.
- **Bone / stick** — Walking past or pressing **AVOID** has no effect. **INVESTIGATE** makes Molly happy and awards points.
- Other collectible food retains its existing **INVESTIGATE** reward.

**AVOID is contextual:** it does not trigger a free/general jump. It only jumps for a puddle; for people, animals and point objects it means passing by.

## Interface
- Live bonus points are displayed in the HUD.
- The AVOID hint changes to **WALK PAST!** or **JUMP NOW!** depending on the active hazard.
- Shop scent labels: **🌸 Flowers!**, **🍦 Ice cream!** (the gameshop), **🍔 Burgers!**, and **☕ Coffee!**.

## Environments
The route cycles through five colorful city-street panoramas in the same illustrated style.

## Publish with GitHub Pages
Upload `index.html`, `README.md`, `.nojekyll`, and the complete `assets` folder to the repository root. In **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.

No build step is required.
