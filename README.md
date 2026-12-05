# NEON STRIKE

A responsive neon arcade shooter built with React and Vite. Pilot through ten sectors, fight three enemy classes, collect repair and rapid-fire boosts, and track local pilot records.

## Play

Use **WASD** or the **arrow keys** to move, **Space** to fire, and **Escape** to pause or resume. Click and drag on the game field to aim and fire. Register a callsign to keep local scores and stats in this browser.

## Run locally

```sh
npm install
npm run dev
```

## Build

```sh
npm run build
npm run preview
```

Pilot profiles, high scores, and achievements live in this browser's localStorage. No account or server is required.

## GitHub Pages

The included GitHub Actions workflow builds and deploys on pushes to `main`. Vite uses `/neon-strike/` as its production base path in GitHub Actions.
