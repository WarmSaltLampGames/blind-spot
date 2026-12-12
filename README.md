# Blind Spot

Sneak up behind the cameras and cut them down. A top-down arcade game for phone (touch and drag to steer) and keyboard (WASD or arrows).

By Warm Salt Lamp Games.

## Play it

Once GitHub Pages is on, the game lives at `https://<your-username>.github.io/blind-spot/`.

## Put it on your iPhone

1. Open the link above in **Safari**.
2. Tap **Share**, then **Add to Home Screen**, then **Add**.
3. Launch it from the home screen once while online. After that it works offline.

## Publish or update it

1. Upload every file in this folder to the root of the `blind-spot` repository (keep the `icons` folder).
2. In the repository: **Settings → Pages → Build and deployment**, source **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
3. For an update, upload the new `index.html`, and change `VERSION` in `sw.js` (for example `blindspot-v2`) so phones fetch the new build.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game |
| `manifest.webmanifest` | App name, colors and icons for the home screen |
| `sw.js` | Offline support |
| `icons/` | App icon at every size, plus `icon.svg` to edit |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
