# LOCAL EVAL — Friday 5 PM Hotfix (u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)

Label: LOCAL EVAL (judge proxy by the builder). NOT a DEV/server score —
the bounty runs blind rounds; no live dev score exists before submit.

## Method
- 12 candidates from 3 commit-message mechanisms: conventional `fix:` with a
  Friday-hour kicker (F1, F3, F5, F7, F8, F12), imperative + specific breakage
  (F2, F4, F6, F10, F11), dry understatement (F9).
- Rubric screen: 1–5 on the judge brief's 5 criteria in order, weights
  5,4,3,2,1 (max 75). Top 5 to round-robin.
- Round-robin pairwise, both orders (symmetric assumption — text judge),
  margin 1–5, game score 0.5 + margin/10 for the winner. Win share = mean.
- Iteration: 3 new mechanisms per iteration vs incumbent; adopt only if a
  challenger wins head-to-head. Stop after 2 iterations with no improvement.
- Deliberately avoided lines close to live competitor entries seen in the
  feed (e.g. "revert Friday retry storm", "unblock 12,417 stuck carts").

## Rubric (max 75)
| id | score | line |
|----|-------|------|
| F3 | 71 | fix: revert Friday deploy, restore checkout for the weekend |
| F5 | 71 | fix(checkout): restore the carts Friday's deploy ate at 5pm |
| F12 | 71 | fix: revert the deploy that broke checkout at 5pm Friday |
| F1 | 69 | fix: restore checkout before Friday traffic finishes it off |
| F2 | 69 | fix(payments): stop double-charging before the weekend notices |
| F8 | 69 | fix: bring checkout back before the weekend finds it down |
| F10 | 69 | fix: restore orders table; Friday migration dropped it |
| F6 | 67 | fix: stop the checkout 500s before Friday night does |
| F7 | 66 | fix: restore password resets; the weekend starts in an hour |
| F11 | 63 | fix: kill the 5pm migration that dropped the orders table |
| F9 | 62 | fix: patch the 5pm leak; prod holds until Monday |
| F4 | 60 | fix: unbreak login; the 5pm deploy took it down with it |

## Round-robin top 5 (win share)
- F2: **0.675** — beats F3 m2, F5 m1, F12 m2, F1 m2
- F5: 0.575 — beats F3 m1, F12 m2, F1 m1
- F3: 0.500 — beats F12 m2, F1 m1
- F1: 0.425 — beats F12 m1
- F12: 0.325

v1 pool winner: **F2 @ 0.675**. Note: F2 ranked only joint-4th on rubric but
won the round-robin — its breakage (double-charging = money) is the most
specific and highest-stakes, and "before the weekend notices" is the
wittiest hour-drawn kicker.

## Iteration 1 vs F2 (0/3 won)
- G1 (stop charging cards twice before Friday notices): loses m1 — "double-charging" is one harder word.
- G2 (fix(auth): restore logins; Friday deploy locked everyone out): loses m1 — explicit but less witty.
- G3 (stop charging customers twice; Friday deploy's parting gift): loses m1 — wordier, "parting gift" slightly cute.

## Iteration 2 vs F2 (0/3 won)
- H1 (halt duplicate charges before the weekend notices): loses m1 — "stop double-charging" punchier.
- H2 (refund the double charges; Friday deploy billed twice): loses m1 — refund is cleanup, hotfix wants "stop".
- H3 (kill the 5pm double-charge before the weekend): loses m1 — "before the weekend" flatter than "before the weekend notices".

## Freeze
Two consecutive iterations with no improvement → **final line = F2** (62 chars).
v1 (0.675) vs final (0.675): same line; the maximise loop confirmed it against
6 further mechanisms. Reproduce: `python3 ../local-eval.py`.
