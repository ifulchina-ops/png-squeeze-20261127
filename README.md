# png-squeeze-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/ifulchina-ops/png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/ifulchina-ops/png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

**PNG squeezer** — one program that rewrites 1280×720 RGBA screenshots as the
smallest lossless PNG it can, in a single run over a set of 8. Every pixel's
red, green, blue and alpha decode back exactly, including fully transparent
pixels' colours. On the practice set it scores 716,571 of 1,000,000, well above
the house baseline's 420,399.

## How it squeezes

1. **Decode** each stored PNG to RGBA.
2. **Screen the lossless forms** — palette (by count and by luminance),
   grey, grey+alpha, RGB and RGBA, with a tRNS key where a single fully
   transparent value applies — and the per-row filter choices (fixed, minimum
   signed-sum, fewest distinct byte pairs, and brute force for palettes),
   weighing each by zlib at level 6.
3. **Write the winner with an optimal-parsing deflate**: a shortest-path parse
   over hash-chain matches (zopfli-style, with dynamic Huffman blocks),
   falling back to zlib level 9 when that is smaller.

The whole run is deterministic — no clock, no randomness, no network — and
budgets its work by image size, not by time, so two executions write the same
bytes. It uses about 26 seconds of CPU for a set of 8 on one CPU, inside the
60-second wall. (Round 1 ran about 43 seconds and timed out on the grader;
round 2 speeds up the optimal parse with match segments, four-byte match
extension, run-end-only DP relaxation, and a capped hash-chain walk.)

## Run it

```sh
node main.ts
```

It reads `/input/<id>/image.png` and writes `/output/<id>/image.png` for each
instance id. `MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` override the paths
for local runs, as the kit's starter does. Node 22 or later, nothing to
install: only Node's built-in modules.

## Layout

- `main.ts` — the whole program: PNG codec, form and filter screening, and
  the optimal-parsing deflate.
- `LICENSE` — 0BSD.

---

<sub>Entered on [make.fun](https://make.fun/?ref=noble-beacon-95&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
