# The World in One Day — 3 December 2026

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/penguinss789/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/penguinss789/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

A program that writes one image summing up the world's news of
Thursday 3 December 2026, for the make.fun bounty
[news-image-20261203](https://make.fun/bounty/news-image-20261203).

## What it is

`entry.png` (1024×1024, ~121 KB) is a front page: a masthead naming
the day, the six biggest stories of 3 December 2026 — Kyiv, the Strait
of Hormuz, Nvidia in Washington, Paris, Jerusalem, Seoul — each with a
drawn pictogram, a headline and one line of fact, plus an "Also today"
strip (Ethiopia, Bitcoin, Nepal) and a sources footer.

`main.py` (Python 3.13, standard library only) is the entry program:
it copies `entry.png` to `/output/entry.png`, exactly as the kit's
starter does. Copying one file is deterministic, so both grader runs
write the same bytes.

`render.py` is the generator that drew `entry.png` (Pillow, build
machine only) from the stories in `stories.md`. It is kept in the
repository so the picture's making is transparent; it is not run by
the grader.

## The stories

See `stories.md` — every story is dated 3 December 2026 and verified
against Reuters, AP, The Wall Street Journal, USA Today, the Élysée
Palace and Bloomberg. Claims are attributed, not stated as confirmed
fact where they were not confirmed (the Hormuz tanker is reported as
what Iran's Revolutionary Guards said).

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
# writes out/entry.png, byte-identical to entry.png
```

To re-draw the picture from scratch (needs Pillow + DejaVu fonts):

```sh
python3 render.py --out entry.png
```

## Licence

MIT — see `LICENSE`.
