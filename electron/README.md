# Chess Electron UI

Electron UI game for the Chess Engine.

<div align="center">
    <img style="width: 500px;" src="https://davisliu2006.github.io/images/other-projects/chess.webp">
</div>

## Scripts

```sh
# setup (PowerShell)
scripts/setup
# setup (bash)
source scripts/setup.sh

# run electron server with built react app
npm run start

# run react app dev server only
npm run react-start
```

## Structure

`react-app` — React app implementation which gets embedded into the Electron app

- `src` — React implementation source
    - `assets` — App assets
    - `components` — Reusable React components such as `GameView` and `Board`
    - `css` — Stylesheets
    - `game` — Game state definitions
    - `include` — Generic shared definitions
    - `App.tsx` — Main React page
    - `index.tsx` — React entrypoint

`main.js` — Electron entrypoint

`preload.js` — Loads `../napi_wrapper` into `react-app` using Electron `contextBridge`

### Dependencies

Depends on `../napi_wrapper` for the chess engine integration.