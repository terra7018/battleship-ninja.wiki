# Battleship Ninja Wiki

Browser-based Battleship against an AI opponent. Pure client-side HTML/CSS/JavaScript, no build step, no backend.

- **Play:** https://terra7018.github.io/battleship-ninja/
- **Code:** https://github.com/terra7018/battleship-ninja
- **[Bug Log](Bug-Log)** — every bug found so far, its cause, its fix, and how it was verified.

## Layout

| File | Contents |
|------|----------|
| `index.html` | Page structure: setup controls, both boards, fleet status, battle log, win/loss overlay |
| `style.css` | Styling and responsive layout (boards stack below ~760px) |
| `game.js` | All game state, placement rules, shot resolution, AI, rendering |
| `test/placement.test.js` | jsdom tests for setup-phase placement and repositioning |
| `test/ai-turn.test.js` | jsdom tests for the AI turn delay, on a virtual clock |
| `test/layout.test.js` | Chrome DevTools protocol test asserting board cell geometry |

## Tests

```bash
npm install
npm test                       # placement + AI turn tests
python3 -m http.server 8099 &
npm run test:layout            # or: node test/layout.test.js <url>
```

`test/layout.test.js` accepts a URL, so it can be run against the deployed site as a post-deploy check.

## Deployment

GitHub Pages, deployed from `main` at the repository root. Merging to `main` publishes; allow a minute or two for the Pages build, and disable the browser cache when verifying, since stale `style.css` has produced false failures.
