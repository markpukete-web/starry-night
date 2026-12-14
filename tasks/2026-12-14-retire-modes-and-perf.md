# The retired modes removed, and where the frame time goes (2026-12-14)

Mark, 2026-12-14 evening: "delete half the codebase without breaking anything, improve performance for this project."
The branch is `chore/retire-modes`, local only, in the worktree `starry-night-retire`. Nothing is pushed.

## The answer

Half the codebase cannot go without breaking something. An import graph from `src/main.tsx` reaches 21,118 of
`src`'s 22,494 lines once the four retired `?mode=` routes are cut. The 1,477 lines it does not reach are the only
source code no visitor runs. H4 (#56, 2026-11-15) had already removed the dead exports inside reached files. The
other routes to half are the tests, the records and gate-passed features. Deleting the tests removes the proof of
"without breaking anything". The records are cited by path from `CLAUDE.md` and `tasks/`. The features are Mark's.

The deletion buys visitors almost nothing: the retired modes were already lazy chunks that no visitor fetched
(`tasks/2026-10-30-perf-review.md` finding 7). Where the time goes is measured below.

## What went

- The retired routes: `?mode=painting` (any `mode` that was not `diorama`, `canopy` or `relief`), `?mode=canopy` and
  `?mode=relief`. Every visit now opens the diorama, and `mode` is ignored. Ten files in `src/scene`
  (`StreamlineSky`, `FrontCanopySky`, `ReliefExperience`, `LivingPainting`, `CanopyForegroundMatte`,
  `CanopyExperience`, `reliefContract`, `canopyContract`, `skyFraming`, `frontCanopyMapping`) and
  `src/dev/leva-stub.ts`.
- Their tests: `scripts/front-canopy-mapping.test.ts` (3 cases), `scripts/relief-contract.test.ts` (5 cases) and the
  `?mode=relief` assertion in `scripts/arrival.test.ts`. `index.html`'s boot script no longer reads `mode`, so it and
  `App.tsx` still decide the curtain by one rule.
- `leva` and `@react-three/postprocessing`. Nothing else imported them. The lockfile lost 57 packages. Vite's alias
  of `leva` to the stub went with it.
- `sky-tuning.json`'s `churnSpeed` and `flowAmount`, which only `LivingPainting` read. The tuning writer's allowlist
  keeps the alive tuner's eight keys. The other twelve sky keys stay in the file, read by `PaintingFlowSky3D.tsx`.
- `VisitorChrome`'s sky props are required now: its one caller always passes them.
- `.canopy-shell` and `.relief-shell` in `src/index.css`, and the README's three mode rows.
- Three lessons that named the removed code: `LivingPainting`'s base flow, the `leva` stub alias, and the `leva` knob
  that rebuilt the strokes. The archive keeps them (`tasks/archive/2026-10-30-lessons.md`).

Net: `src` −1,529 lines, `scripts` −76, the lockfile −804.

Kept on purpose: `public/reference/signed-flow.png` (`extend-reference.ts` reads it to bake `signed-flow-filled.png`)
and `flow-field.png` (Phase 0's named output, item 20 of the audit). The browser checks still set `mode=diorama` in
their URLs. The app ignores it, so they are unchanged.

## The proof

- `npx tsc -b`, `npm run -s lint` and `npm run -s typecheck:scripts` exit 0.
- `npm run -s test:sky` with `reference/derived` present: 522 of 522, none skipped. `main` gave 530 of 530. The
  difference is the 8 cases of the two deleted files.
- The 11 pinned frames (`scratch/audit-2026-11-14/slices/capture-set.sh`): the branch's r1 and r2 both equal `main`'s
  r1 byte for byte, and `main`'s equal `scratch/a11-gate/frames/r1.sha`. A first run of the branch's set failed r2's
  pinned-clock self-check at stop 2 with another session compiling. The re-run passed every capture.
- The build, both trees installed from the same lockfile (Vite 8.3.8): the diorama's start scripts were three files,
  1,295,148 bytes (361,131 gzipped), and are one file of 1,292,529 bytes (359,171 gzipped). The street's chunk is 95
  bytes smaller. The sky's worker is byte-identical. The main checkout's `node_modules` still holds Vite 8.0.16,
  against the lockfile's 8.3.8 since `0502fd9`. A first base build there showed the worker 1,311 bytes larger: that
  was the toolchain, not the deletion. The 11 frames above compare the branch (8.3.8) with that 8.0.16 base, and they
  match.
- Browser checks on the branch's build: `check-reduced-motion` PASS, `check-viewport-camera` PASS,
  `check-failure-paths` ALL PASS. `check-portal` failed case 1 on its first run ("over a house the cursor is  and the
  hint hidden", read 400 ms after a hover) while another session was compiling. It passed every case on the re-run,
  and on `main`'s build. The hint lives in `DioramaExperience.tsx`, which the branch does not touch.
- A DOM read (`dom-read.mjs`, clicks at each control's drawn centre): on the branch all 8 cases pass. The sky toggle
  builds the light sky and relabels, compare-to-original shows its placard with `painting.jpg` and hides it again,
  `?tune=1` opens the tuner, and `?mode=painting`, `canopy` and `relief` land on the diorama. The screenshot shows the
  title, the placard and all five dock buttons. On `main`, the control, the first five cases pass and the read stops at
  `?mode=painting` with exit 1: the flat route never sets `__skyReady`, so it timed out after 60 s. So the read can
  fail.
- Raw files: `scratch/retire-2026-12-14/` (logs, frame hashes, perf JSON, the probe and check scripts).

## Where the frame time goes

Production builds of `main` (`da7d033`) in a detached worktree, one shader change each, never committed.
`capture-diorama.mjs --perf --unlocked --dpr 2`, so the desktop draws 2400 × 1350. Two rounds, interleaved. Another
session was compiling Swift on one of 15 cores during the runs.

| Variant | Desktop p50, round 1 and 2 (ms) | Phone viewport p50 (ms) |
|---|---|---|
| As shipped | 11.4, 11.0 | 3.4, 2.6 |
| Moving strokes drawn flat, the shader returns at once | 7.0, 6.5 | 2.6, 2.6 |
| The stroke outline and its discards kept, no lanes or lighting | 7.7, 7.7 | 2.6, 2.6 |
| No sky (`debug=stage`, the October review) | 2.2 | |

The one clean difference is shipped minus outline-only: about 3.4 ms is the bristle lanes and the raking light. The
flat variant is not a floor for the other two, because it draws every fragment with no discard, and the no-sky row is
October's. So the rest of the moving strokes' cost, about 5 ms, is their overlapping area and outline, not split
further. At the phone viewport, with a quarter of the pixels, the three variants read the same: the cost is per pixel,
not per vertex. No same-pixel change was tried.

The main thread is not the limit. A CPU profile (`Profiler`, 6 s, settled, a build without minification) reads
0.6 ms of JavaScript a frame on the diorama and 1.5 ms in the street at stop 0. With the CPU slowed 4× and a phone
viewport, the street reads 3.7 ms, the automatic walk running. three.js's `getParameters` and `getProgram` run every
frame in the street, about 0.1 ms on the desktop. Its cause is not found: `src` sets no material `needsUpdate`, fog,
render target or instanced mesh, and `plainGeometry` gives every colour attribute 3 components. It is the one
same-pixel candidate found, and at that size it is optional.

## For Mark

Mark's word, 2026-12-14 evening: "Yes go ahead with all your recommendations". So:

1. The deletion: committed, pushed and opened as a PR for Codex's review and a Vercel preview. Merging is Mark's.
2. The measured levers in the diorama change pixels: a cheaper lane and light shader (up to 3.4 ms of 11.2 on this
   Mac) or fewer or narrower moving strokes. Either is a spike behind a URL switch for Mark's eye at 1:1, never a
   default. A same-pixel rewrite of the shader's arithmetic was not tried, and float reordering usually moves some
   pixels by one level. Decided: not now. The diorama meets its bar on every measured device, and the lanes are the
   brushstroke look the bar protects. It comes back only if a real device reads the diorama under 60 fps.
3. No settled scene misses a locked bar on a measured device. The diorama reads 11.2 ms on this Mac and 60 fps on
   Mark's iPhone, and the street reads 60 there once settled (lesson 2026-10-30). Finding 3 of the October review, the
   street's start-up dip and the failures on a first load, was closed with no change on 2026-11-15 (Mark: "Close
   them, go with your recommendations", `a89d873`). No performance item is open.
4. Lossless re-compression of the six data PNGs a visitor downloads: zlib's `Z_FILTERED` strategy with `memLevel` 9
   saves 137,805 bytes of 3,529,131 (3.9%, 1.4% of a cold visit), every decoded pixel identical. It puts about 3.4 MB
   of new binary files into git history, so it is Mark's call (lesson 2026-11-14, "Ask before a large binary").
   Decided: skipped, parked for the next re-bake of the assets.
5. The main checkout's `node_modules` lagged the lockfile (Vite 8.0.16 against 8.3.8). Decided: `npm ci` there.
