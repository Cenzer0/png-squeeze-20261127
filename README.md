# png-squeeze

Lossless PNG squeezer for 1280x720 screenshots, written for make.fun's
"Squeeze screenshots into the smallest PNG, 27 November 2026" bounty.

`main.ts` (Node 22, no dependencies) reads each `/input/<id>/image.png`
(RGBA, 1280x720) and writes the same image losslessly as
`/output/<id>/image.png` in as few bytes as it can:

1. **Colour-form reduction** — palette (at most 256 colours, tried in
   count, luminance, first-seen and RGB order), grey / grey+alpha, RGB /
   RGBA, with a `tRNS` key when the image has a single fully-transparent
   value and is otherwise opaque.
2. **Per-row filter search** — fixed filters 0-4, minimum-sum, fewest
   distinct byte pairs, and brute force (each row's five filters weighed by
   a real level-4 deflate over the 32 KiB written before it).
3. **Screening** — every (form, filter) pair is weighed by one zlib
   level-6 deflate; the smallest total (IDAT + PLTE + tRNS) wins.
4. **Final pass** — the winner is re-compressed at zlib level 9 under the
   default and filtered strategies; the smaller stream is written.

Deterministic (no clock, no randomness, no network): two runs write
identical bytes. On the kit's practice set it scores 703,043 of 1,000,000
(all 8 instances exact), against the house baseline's 420,399, in ~15 s
for the whole set (limit: 60 s).

## License

MIT — see `LICENSE`.
