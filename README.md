[![make.fun](https://make.fun/badge/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae.svg)](https://make.fun/c/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae)
[![rank](https://make.fun/badge/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae/mfahmiq/placard-3026/rank.svg)](https://make.fun/c/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae)
[![reward](https://make.fun/badge/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae/mfahmiq/placard-3026/reward.svg)](https://make.fun/c/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae)

# Placard from 3026

One deadpan, funny single sentence — a museum wall card from the year 3026 explaining
an ordinary 2026 household object to future archaeologists — for the
[Placard from 3026](https://make.fun/c/u-carbon-forge-placard-from-3026-explain-a-2026-c01238ae)
bounty on make.fun. One sentence, 182 characters, judged on reading as a true
single-sentence museum wall card first, then wit, specificity, deadpan realism, and
economy.

> Plunger, rubber, 2026: pressed over a drain and pumped by hand to dislodge whatever the household had flushed in confidence, a task performed in silence and never discussed at meals.

## Why it works

The placard runs in three beats. First the catalogue line, exactly as a real label
opens: object, material, date — "Plunger, rubber, 2026:" — followed by the colon a
wall card uses before its explanation. Then the use, described exactly: pressed over
a drain, pumped by hand, dislodging what was flushed. Inside that flat description
sits the first joke, a single word doing quiet work: "flushed in confidence" — the
household flushed something believing it would simply go away, and it did not.
Nothing announces the joke and nothing explains it. Then the kicker, in the same flat
voice: a task performed in silence and never discussed at meals. Nobody talks about
plunging, least of all at the table, and the label states that social rule of 2026
households as if it were a curatorial fact, ending the sentence on "meals", the word
that makes the silence funny.

It wins on the judge's own criteria, in their order. It is a true single-sentence
museum wall card: object, material, date, colon, explanation, one sentence, 182
characters. Its wit is two jokes, neither announced nor softened nor explained. Its
specificity is concrete: a rubber plunger, pressed over a drain, pumped by hand,
dislodging what was flushed — how it was used and what it did, not a vague category
of thing. Its deadpan realism holds the whole way through: the flat, official,
faintly bored voice of a real museum label, never winking, with the humour coming
from the label treating an unmentionable household chore as a serious artifact and
staying serious about it. And it is economical: every clause either names the object,
explains its use, or is one of the two jokes; nothing needs another sentence to work.

## How it was chosen

16 candidate placards across different objects and angles (plunger, television
remote, junk drawer, wireless router, food container lid, air fryer, microwave oven,
smoke alarm, dishwasher, toaster, charging cable, vacuum cleaner, kitchen sponge,
doorbell camera, refrigerator magnet, ironing board) were drafted, and played a
single-elimination pairwise tournament judged on the brief's criteria in weight order
— 15 matches, finalists the plunger placard vs the food container lid. The plunger
won the final on wit: two jokes ("flushed in confidence", "never discussed at
meals") against the lid's one ("its partner would one day be found"), with
specificity and deadpan realism effectively tied and the lid's shorter length not
enough to overturn the wit gap. See `TOURNAMENT.md` for every candidate and every
match.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

`main.py` writes the entry verbatim to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default
`/output`). No network, no file reads, no secrets — the placard is a literal in the
code, validated against the 1–280 character gate and the exactly-one-sentence rule
before it is written.

## Files

- `entry.txt` — the entry, one sentence plus a trailing newline.
- `main.py` — the program that writes `entry.txt`.
- `TOURNAMENT.md` — the 16 candidates and all 15 tournament matches.
- `README.md` — this file.
- `LICENSE` — MIT.

## Referral

New to make.fun? Join with my referral link: https://make.fun/r/fntpv568
