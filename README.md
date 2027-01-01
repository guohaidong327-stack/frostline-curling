# Frostline Curling

An original, complete top-down curling game in one static file
(`game/index.html`). It plays offline in a desktop browser — no network
requests, no assets: the ice, stones and brooms are drawn on canvas and every
sound is synthesized with WebAudio.

## Play

Open `game/index.html` in Chrome, or serve it:

```
node serve.ts        # then open http://localhost:8080
```

- **1** — play vs the CPU (you are RED) · **2** — two players, hot-seat
- Move the mouse to aim (dotted line previews the curl at draw weight)
- **Q / E** or mouse wheel — in-turn / out-turn spin
- Hold mouse or **SPACE** to charge power, release to deliver
  (GUARD / DRAW / TAKE-OUT weight zones are marked on the power bar)
- While your stone slides, hold mouse / **SPACE** / **S** to sweep:
  the stone travels farther and curls less, leaving a polished brush trail
- **H** help · **M** mute · **R** new match · **Esc** cancel a charge

## Rules (simplified, real structure)

4 ends, 6 stones per team per end, alternating throws. The team with the
stone closest to the button scores one point per stone closer than the
opponent's best. The team that did not score gets the hammer (last stone)
next end; a blank end keeps the hammer; a tie after 4 ends goes to an extra
end. Stones stopping short of the hog line untouched, sliding past the back
line, or crossing a side line are removed. The CPU searches angle/power/spin
with the same physics simulation the preview uses, then executes with
club-level error — it draws, guards and takes out.

## Layout

- `game/index.html` — the whole game
- `screenshots/` — 4 real renders (`?shot=cover|play|sweep|end&seed=1`)
- `main.ts` — Node 22, standard library only: copies `game/` and
  `screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
  `/output/dossier.json` via `vendor/makefun-game.ts` (kit copy, unchanged)
- `LICENSE` — MIT

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
