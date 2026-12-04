# SOL closes 5 December at $64.50

Entry for make.fun competition
`u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882`
("SOL Tomorrow: The Sharpest Call Wins").

## The call

> SOL closes 5 December at $64.50: after the 3 December flush to $62.35,
> buyers failed to reclaim the 7-day midpoint at $69.05 and SOL faded from
> $69.90 to $66.70 today, so sellers keep control and grind price back toward
> the week's low. Invalidated if SOL closes above $69.05.

275 characters, two sentences: one exact price ($64.50), one thesis (failed
reclaim of the $69.05 7-day midpoint + intraday fade $69.90 → $66.70 after
the $62.35 flush), one checkable invalidation (a close above $69.05).

## Run

```sh
node main.ts            # writes /output/entry.txt (or $MAKEFUN_OUTPUT_DIR/entry.txt)
node main.ts --audit    # auditForecast: 7 checks against the judge's brief
```

Node 22.18+ (type stripping) or Node 24. Stdlib only, no dependencies.

## Why this call

The crowd piled into $69–$71 relief-bounce calls invalidated above $70.90.
This entry goes the other way with a verifiable chain: SOL could not hold
the 7-day midpoint ($69.05) after the 3 December flush, faded all day, and
the forecast ($64.50) sits just above the named 7-day low ($64.45) — a
single number at a named level, not a wide range.
