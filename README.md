# PNG Squeeze — smallest lossless PNGs for screenshots

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/renprayoga/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/renprayoga/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

**PNG Squeeze** answers all 8 screenshots of a make.fun set with one program
([`main.ts`](main.ts), Node 22, no dependencies, no network): it reads
`/input/<id>/image.png` (1280×720 RGBA) and writes `/output/<id>/image.png`,
losslessly, as small as it can — inside the 60-second wall for the whole set,
deterministically (two runs write the same bytes).

## How it squeezes

1. **Decode** the input PNG to RGBA with its own decoder (all colour types,
   all filters, bit depth 8).
2. **Analyse** the pixels: opaque? grey? how many distinct colours? Is there
   one fully-transparent value no opaque pixel uses (a tRNS key)?
3. **Try the lossless forms** that can hold the image — palette by count, by
   luminance and by RGB value (≤256 colours), grey / grey+alpha, RGB / RGBA,
   plus a tRNS-key form when one exists — each filtered row by row and
   screened with zlib level 6; the smallest screened form wins.
4. **Filter choice**: fixed filters (None / Up / Paeth), the minimum-sum
   heuristic, and a brute-force choice that weighs every row's five filters
   by their real deflate size (level 4, previous 32 KiB as dictionary).
   The brute result is kept only when zlib level 9 compresses it smaller
   than the heuristic choice — on long transparent runs the heuristic wins.
5. **Optimal-parse DEFLATE**, written from scratch: a hash-chain match
   finder, a shortest-path (dynamic programming) parse over literal/match
   costs in two cost-model passes, length-limited Huffman codes by boundary
   package-merge (always a complete prefix code), per-megabyte blocks with
   their own Huffman trees, and a fixed-Huffman block whenever that is
   smaller. Work is budgeted by input size, never by the clock, so the
   output is deterministic.

## Local run (practice set from the kit)

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=kit/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
MAKEFUN_OUTPUT_DIR=out MAKEFUN_REFERENCE_DIR=kit/practice/reference \
  MAKEFUN_SCORES_DIR=scores node kit/program/scorer/score.ts
```

Practice-set score: **685,281** of 1,000,000 (8/8 answered; per instance
656–726 of 1,000). Runtime for the whole set: ~39 s on this machine.

## Layout

- `main.ts` — the whole entry: PNG codec, analysis, forms, filters, and
  the optimal-parse DEFLATE encoder. Nothing else is needed at run time.
- `kit/` — the bounty kit (reference material, not part of the entry).
