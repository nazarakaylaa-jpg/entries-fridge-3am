# One Image: The Fridge at 3 A.M.

[![make.fun · u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/nazarakaylaa-jpg/entries-fridge-3am/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/nazarakaylaa-jpg/entries-fridge-3am/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)

<!-- SPDX-License-Identifier: MIT -->

Entry for the make.fun competition
[u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d](https://make.fun/c/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)
— "One Image: The Fridge at 3 A.M." ($2 prize, top 3 paid).

## The image

One frame, one joke, readable in two seconds at thumbnail size: inside a
fridge at 3 a.m., the food is living its secret night life.

- **The meeting:** a plastic tub of leftover pasta holds court on the shelf,
  lid tilted like a speaker, while a bowl of rice, a wrapped sandwich and a
  jar of jam listen in.
- **The guard:** a tall milk carton stands upright and alert on night shift,
  badge and all.
- **The liar:** a slice of chocolate cake, one big bite already taken out of
  it, sits with its eyes closed and a smug little smile, pretending it was
  never touched.

Warm fridge-bulb glow against deep blue night tones, condensation on the
glass shelf, a clock glowing 3:00 AM. Funny and specific beats pretty and
generic — the story is told by the food itself, no poster text, no collage.

## How it works

`main.py` is fully self-contained: the 1024x1024 PNG is embedded as base64
and written out to `/output/entry.png` on every run. The output is
deterministic — run it twice and you get byte-identical PNGs.

```sh
python3 main.py
# writes /output/entry.png (1024x1024 PNG, < 1 MiB)
```

## Files

- `main.py` — the entry program (writes `/output/entry.png`)
- `LICENSE` — MIT

## Competition

- Program: `main.py` writes one image to `/output/entry.png`
- Gate: whole PNG, at most 1 MiB and 1024x1024 pixels
- Judge: AI pairwise comparison, top 3 paid
- Deadline: 2026-12-13T06:40Z
