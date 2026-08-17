# Coil

Coil is a neon, grid-locked serpent game built with Canvas 2D and vanilla JavaScript. It includes a deterministic simulation surface at `window.__coil` for testing and automation, generated pixel-art snake sprites, generated sound effects, and a sequenced music bed.

## Run

```bash
npm ci
npm run dev
```

For a static production bundle:

```bash
npm run build
npx vite preview
```

The build is emitted to `dist/` and uses relative URLs so it can be served from a sub-path. The game is keyboard-only: Arrow keys or WASD steer; Enter/Space select menus; Escape/P pauses; M toggles sound. Backtick toggles the diagnostic overlay.
