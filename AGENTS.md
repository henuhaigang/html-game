# AGENTS.md

## Project

Pure HTML/CSS/JS game — no build tools, no package manager, no bundler. All files are static and served directly in a browser.

## Key constraints

- **No dependencies** — do not add `package.json`, npm scripts, or any build step unless the user explicitly requests one.
- **No transpilation** — write code compatible with modern browsers (ES2020+). Do not use TypeScript, JSX, Sass, etc. unless asked.
- **Single-file or minimal structure** — keep the file count low. A single `index.html` with inline `<style>` and `<script>` is acceptable for small games. Split only when a file grows beyond ~500 lines.
- **Entry point** — `index.html` is the only file a user opens. Everything must load from it.
- **No server required** — the game should work with `file://` protocol. Avoid fetch/XHR for local assets; use inline data or relative paths that resolve without CORS issues.

## Conventions

- Use `<canvas>` for rendering unless the game is DOM-based (e.g., card games, puzzles).
- Keep game loop logic in a single `requestAnimationFrame` cycle.
- Inline small assets (sprites < 5 KB, sounds < 20 KB) as base64 data URIs to avoid file:// CORS problems.
- Name files descriptively: `game.js`, `renderer.js`, `input.js`, etc. — no nested directories unless the scope grows significantly.
