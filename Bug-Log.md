# Bug Log

Every defect found in Battleship Ninja so far, what caused it, and how it was fixed. Each entry links to the PR that closed it.

| # | Bug | Area | Fixed in |
|---|-----|------|----------|
| 1 | Failed ship reposition left the ship unplaced | Setup phase, `game.js` | [#1](https://github.com/terra7018/battleship-ninja/pull/1) |
| 2 | Board cells resized when hits/misses were drawn | Grid layout, `style.css` | [#2](https://github.com/terra7018/battleship-ninja/pull/2) |
| 3 | Selected cell still looked/clicked wider than its neighbours | Cell markers and focus ring, `style.css` | [#3](https://github.com/terra7018/battleship-ninja/pull/3) |
| 4 | AI fired instantly, so turns did not feel like an opponent thinking | Turn pacing, `game.js` | [#4](https://github.com/terra7018/battleship-ninja/pull/4) |

Entry 4 was a UX change rather than a defect, but it is recorded here because it shares the same fix/verify loop.

---

## 1. Failed ship reposition left the ship unplaced

**PR:** https://github.com/terra7018/battleship-ninja/pull/1

**Symptom.** With all five ships placed, clicking a placed ship in the ship list to move it and then clicking a cell where it does not fit (overlap, or running off the board) left the ship unplaced entirely. The fleet became incomplete, **Start Game** went back to disabled, and the only hint was the status text "That placement doesn't fit".

**Cause.** `onPlayerBoardClick()` called `unplaceShip()` *before* validating the new target with `canPlace()`, and there was no rollback on the failure path:

```js
unplaceShip(side, shipIndex);
const cells = canPlace(side, i, ship.size, horizontal);
if (!cells) return;            // ship is gone at this point
```

Selecting a ship in the ship list also unplaced it immediately, so the same hole was reachable without clicking the board at all.

**Fix.** Snapshot the ship's cells, unplace only so the ship does not collide with itself during validation, and restore the snapshot when validation fails:

```js
const previousCells = ship.cells;
if (previousCells.length) unplaceShip(state.player, shipIndex);
const cells = canPlace(state.player, i, ship.size, state.horizontal);
if (!cells) {
  if (previousCells.length) placeShip(state.player, shipIndex, previousCells);
  ...
}
```

Selecting a placed ship in the list no longer unplaces it; the placement preview treats the selected ship's own cells as free.

**Verification.** `test/placement.test.js` (jsdom) covers a valid reposition, an overlapping reposition, an off-board reposition, that **Start Game** stays enabled after a failure, that selecting a placed ship does not unplace it, and that `occupancy` never leaks after 20 consecutive failed attempts.

---

## 2. Board cells resized when hits and misses were drawn

**PR:** https://github.com/terra7018/battleship-ninja/pull/2

**Symptom.** Firing at a cell made that cell — and therefore its whole row/column — grow, shifting the grid under the cursor and making neighbouring cells harder to click.

**Cause.** The board used `grid-template-columns: repeat(10, 1fr)` with no explicit rows. A `1fr` track has a `min-content` floor, so once a cell's `::after` content became the `✕` or the `•` (rendered at `1.4em`), the track grew to fit the glyph. Measuring every cell showed three distinct row heights after a few shots.

**Fix.** Pin the tracks and stop cell content from driving size:

```diff
-grid-template-columns: repeat(10, 1fr);
+grid-template-columns: repeat(10, minmax(0, 1fr));
+grid-template-rows: repeat(10, minmax(0, 1fr));
```

plus `line-height: 1`, `min-width: 0`, `min-height: 0`, and `overflow: hidden` on `.cell`, so cell size comes only from the board's `aspect-ratio: 1 / 1`.

**Verification.** New `test/layout.test.js` drives a real Chrome over the DevTools protocol, measures every cell before and after a batch of shots, and asserts a single distinct width and height. It fails against the pre-fix CSS and passes after.

---

## 3. Selected cell still looked and clicked wider than its neighbours

**PR:** https://github.com/terra7018/battleship-ninja/pull/3

**Symptom.** Reported after #2 shipped: the cell just fired at still appeared to bulge, making the cell next to it awkward to click — for missed cells as well as hits.

**Investigation.** The geometry was already correct in Chrome: cells measured a uniform 42×42 at 1280px and stayed uniform from 390px to 1280px on both boards, and a pixel scan across a miss cell showed its painted span was exactly the 42px cell box. So the remaining problem was not the grid tracks fixed in #2 but two things layered on top of the cell:

1. **The markers were still in the button's content flow.** `.cell::after` participated in layout, so intrinsic cell size depended on the glyph. Chrome absorbs that through `min-width: 0`, but a `<button>` with `appearance: auto` is treated as a form control whose `min-width: 0` is not reliably honoured in other engines — so the same glyph could still push the box out there.
2. **The highlight painted at the cell's edge.** `.cell.last-shot` used `outline: 2px solid` with `outline-offset: -2px`, and the browser's own focus ring stayed on the clicked button. Outlines are drawn outside the border box wherever the negative offset is not respected, so the selected cell read as wider and its ring crowded the neighbour.

**Fix.**

```diff
 .cell { display: block; width: 100%; height: 100%; appearance: none; }
+.cell::after { position: absolute; inset: 0; display: flex; align-items: center; justify-content: center; }

-.cell.last-shot { outline: 2px solid var(--accent); outline-offset: -2px; }
+.cell.last-shot { box-shadow: inset 0 0 0 2px var(--accent); }
+.cell:focus { outline: none; }
+.cell:focus-visible { box-shadow: inset 0 0 0 2px #fff; }
```

Markers are now painted out of flow, so no glyph can ever contribute to cell size in any engine, and every decoration is inset. Rendering is unchanged: the pixel scan of a miss cell gives the same 42px painted span with the ring inside it.

**Verification.** `test/layout.test.js` was extended to measure **both** boards (it previously measured only Enemy Waters) and to add two assertions:

- apply every state at once (`hit`, `miss`, `sunk`, `last-shot`, `ship`, `preview`, `preview-bad`) to every cell and focus one — widths and heights must equal the pristine board;
- no cell decoration may paint outside its own box: no non-zero `outline`, no non-inset `box-shadow`, no in-flow `::after` marker.

Both assertions fail against the previously deployed CSS and pass after the fix.

---

## 4. AI fired instantly

**PR:** https://github.com/terra7018/battleship-ninja/pull/4

**Symptom.** The enemy replied 650 ms after the player's shot, which reads as instantaneous and makes the exchange feel mechanical.

**Fix.** The AI now waits `AI_TURN_DELAY_MS = 3000` and counts the wait down in the status line ("Enemy is taking aim… 3 / 2 / 1"). A three-second window is long enough for the player to press **Play Again** or for the game to end mid-wait, so the pending shot became cancellable instead of fire-and-forget:

```diff
-setTimeout(aiTurn, 650);
+startAiCountdown();   // setInterval for the countdown + setTimeout for the shot
```

`cancelAiTurn()` clears both handles and is called from `newGame()` and `endGame()`, so a queued shot can never land in a fresh game and the countdown cannot keep overwriting the new status text.

**Verification.** New `test/ai-turn.test.js` (jsdom) replaces the window's timers with a virtual clock, so the delay is asserted without waiting for it: no shot at 2999 ms and exactly one at 3000 ms, the status ticking 3 → 2 → 1 → "Your turn", a shot pending at 1500 ms not landing in a game started afterwards, and one player click scheduling exactly one AI shot. Confirmed in Chrome against the deployed site: the first AI shot lands at ~3.0 s.

---

## Patterns worth remembering

- **Validate before mutating.** Bug 1 was a mutation (`unplaceShip`) performed before the check that could reject it. Either validate first, or snapshot and roll back.
- **Never let cell content size a grid track.** `1fr` has a `min-content` floor; use `minmax(0, 1fr)` and keep glyphs out of flow (`position: absolute`) so board geometry depends only on the board.
- **"Looks wider" is not always "is wider".** Bug 3 measured perfectly uniform; the culprit was decoration painted at the edge of the box plus a lingering focus ring. Assert on painted decoration, not only on `getBoundingClientRect()`.
- **A visible delay needs a cancel path.** Any timer that spans user-reachable actions (Play Again, game over) must be cleared, or stale work leaks into the next game.
- **Test against the deployed site, with the cache disabled.** A layout check against GitHub Pages once failed purely because the test browser was still serving the previous `style.css`.

## How to reproduce the checks

```bash
npm install
npm test                       # placement + AI turn tests (jsdom)

python3 -m http.server 8099 &
npm run test:layout            # Chrome DevTools protocol, local or deployed URL
```
