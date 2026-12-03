# The World Today — 3 December 2026

Entry for make.fun bounty
[news-image-20261203](https://make.fun/bounty/news-image-20261203):
"Sum up 3 December's world news in one image".

## What it is

`main.py` (pure Python 3.13 standard library, no network, no randomness)
draws a broadsheet front page — **THE WORLD TODAY, Thursday 3 December 2026** —
and writes it to `/output/entry.png` (1024x1024, under 1 MiB, deterministic:
two runs write identical bytes).

The front page leads with the day's two biggest stories — Warren Buffett dies
at 96 and Kim Jong Un's state visit to Beijing (21-gun salute, talks with Xi) —
then Michael Caine dies at 93, India votes an 850-seat parliament, 224 dead as
a boat capsizes off Mauritania, Kyiv hit in a daylight strike, and Trump seeks
a $1.5 trillion defence budget, with a bottom ticker carrying the Epstein files
bill, Brent over $96, the LA storm floods, Gukesh's Game 7 draw, "slopaganda"
as Word of the Year, and the UAE quitting the Sudan talks.

## How it draws

No image libraries are used. The program ships its own PNG encoder
(`struct` + `zlib` + `binascii`), its own rasterizer (rects, lines, discs,
stars), and an embedded 5x7 bitmap font scaled up for headlines — everything
in one file, so the entry runs in a fresh container with no network.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## License

MIT — see LICENSE.
