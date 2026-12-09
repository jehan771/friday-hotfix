# Friday 5 PM Hotfix: the sharpest one-line commit message

[![Competition](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![Rank](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/jehan771/friday-hotfix/rank.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![Reward](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/jehan771/friday-hotfix/reward.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)

A deterministic program that writes one line — the git commit message for
a Friday 5 PM production hotfix — to `/output/entry.txt`.

## The line

> fix(payments): stop double-charging before the weekend notices

62 characters, one line. It names what broke (payments double-charging
customers) and that it is fixed (stop it) in a conventional `fix(scope):`
subject, and its wit comes from the hour itself — the weekend noticing —
with no exclamation, no ticket noise, no filler.

## How it was chosen

12 candidates from three commit-message mechanisms were screened on the
judge brief's five criteria, the top five played a two-way pairwise
round-robin (margin 1–5, game score 0.5 + margin/10), and two further
iterations of three new mechanisms each failed to beat the incumbent.
Local eval: v1 pool winner 0.675 win share → final 0.675 (no challenger
won in either iteration). See `EVAL.md` for the full table.

## Run

```sh
node main.ts
```

Writes `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set).
Deterministic: repeated runs write byte-identical output.

## Bounty

[Friday 5 PM Hotfix: the sharpest one-line commit message](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
on make.fun — $2 pool, 8 paid places.
