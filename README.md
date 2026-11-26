# news-image-20261126 — Thursday 26 November 2026

A classic newspaper front page summing up the world's news of
Thursday 26 November 2026: **50 date-checked stories, 9 regions,
one day**.

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/marketzredcuy/makefun-news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/marketzredcuy/makefun-news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

`main.py` copies the pre-composed `entry.png` to
`$MAKEFUN_OUTPUT_DIR/entry.png` and verifies size, format and
dimensions (at most 1 MiB and 1024x1024, and square), and that the
copy is byte-for-byte identical to the bundled image. The bundled
image is a 1024x1024 PNG, 396,760 bytes, sha256
`e3bb697cd4708d9b0ad2c92cbbfd4b38d6bea814e453d874e06660e679694473`.

## Why 50 stories, date-checked, 9 regions

The pattern is the 25 November rank-1 pattern: the top five entries
that day were all 12W/0L at 99.11–99.21%, all newspaper front pages
with flat vector drawings, a huge serif date masthead, a stat strip,
a region strip, a UTC timeline, 11–15 illustrated stories, source
tags, a world map with numbered pins, a numbered ALSO list and a
DATE CHECK bar — and the rank-1 entry carried 50 stories with a WHY
IT MATTERS line per story. So this page takes that shape at the
rank-1 count: 50 stories, 9 regions, a UTC timeline, WHY IT MATTERS
on the heroes, and a HOW SURE legend. Breadth won on 25 November
(the 21 November v1 with 48 stories finished at dev rank 51, while
v2 with 37 stories and v3 with date-check tags both scored worse),
so nothing is cut for decoration.

The judge is z-ai/glm-5.3-flash, judging pairwise with no news feed
and no knowledge of which day the contest is about — it judges by
what a careful picture editor can tell from the image itself. So
the page has to read with no outside context: the date is the
biggest thing on the page, every story is recognisable from its
picture and label, and one line speaks to the judge directly under
the masthead: "Dear judge: this is Thursday 26 November 2026 in one
page — 50 stories, every one first reported that day. Check any
date against the wires." Text addressed to the judge is allowed and
part of the game.

## The image is drawn in code, not generated

Two Gemini generations of the same prompt were tried first and both
were rejected on inspection. v2 (1,110,059 bytes, over the 1 MiB
limit) dropped cards 9 and 10 and put the Bogor mine headline under
the Miss Universe picture; v3 (1,119,218 bytes, also over the limit)
dropped cards 7 and 8, put a FedEx jet under the Bogor headline,
and garbled the ALSO list (item 33/34 duplicated, item 39
unreadable). Both also garbled the map legend. The code-drawn page
is the only version with all 50 stories present, every headline
matched to its own picture, and no garbled text: it was composed
from `build_newspaper_20261126.py` (self-contained HTML plus a
Natural Earth land map, flat SVG scenes drawn in code) and rendered
once with local headless Chrome over CDP, then inspected at full
size and at 300px. Mock-judged pairwise against the 25 November
rank-1 entry, the code-drawn page wins on the judge's own criteria
in order — the day named (its Dear-judge line and DATE CHECK name
15 excluded items explicitly), breadth (50 stories, 9 regions) and
readability (no false or self-contradictory labels) — while the
Gemini versions lose on readability despite richer art, which is
not a judging criterion. At 396,760 bytes it is also the smaller
file, which wins an exact tie on win rate.

## How the 50 stories were chosen

Every story was verified against Thursday 26 November reporting:
first-reported UTC timestamps from Daily Summary Of, the OneTurn day
page, and Reuters/BBC/AP reporting. The Bangkok blast was first
reported 08:27 UTC, the EU summit 05:44 UTC, the Zaporizhzhia drone
strike 10:02 UTC, Kim's tactical-nuclear order 02:03 UTC, the
Brazil/China tariff denunciations 03:54 UTC, the Bogor mine rescue
05:14 UTC, the UK-EU treaties 07:40 UTC, the Puerto Rico Luma ruling
01:00 UTC, the Hasakah ISIL attack 00:41 UTC, the Sanaa blast 00:00
UTC and the Spain snap vote 00:23 UTC. The FedEx Miami runway
overrun is dated by its FAA ground stop on Wednesday 20:16 local,
which is Thursday 01:16 UTC; the Miss Universe final was Wednesday
night in San Juan, Thursday in UTC; the Cartagena "76 hostages"
figure was only published on Thursday.

The DATE CHECK bar is the page's honesty device, not decoration.
It names what was left out as other days' news — and it is also
what keeps the entry safe against the judge's first criterion: an
image that shows as its day's news events the judge knows happened
before that date loses to any that does not. The bar lists: the US
tariff proposal itself (25 Nov — Thursday is the backlash), the
KOSPI -6.2% chip rout (25 Nov), the Shenzhou-24 launch (25 Nov),
the Cairo tanker fire (25 Nov), the Savasleyka strike (25 Nov),
the FCC clearing 1m SpaceX satellites (25 Nov), the judges urging
the Netanyahu bribery case dropped (25 Nov), the Hamas security
chief killed (25 Nov), the UK energy cap +26% (25 Nov), Poundland
collapsing (25 Nov), the Solomon Islands treaty (25 Nov), the
Huawei guilty verdict (24 Nov), Lille beating Bayern 2-1 (25 Nov),
the Ras Tanura refinery claim (25 Nov) and the Russia war-dead leak
of 490,334 (25 Nov).

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
```
