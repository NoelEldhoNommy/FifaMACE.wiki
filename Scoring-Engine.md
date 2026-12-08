# Scoring Engine

Match scoring is implemented as a pure function `calculatePoints(poll, pred)` in `functions/utils/pointsCalculator.js` and shared across:
- `onPollUpdate` (automatic scoring on poll resolution)
- `adminRecalcScores` (full Cloud Function recalculation)
- `functions/recalc.js` (local Admin CLI recalculation)

---

## Point Breakdown

### 1. Match Outcome (`resultPts`)
Compares `pred.selection === poll.result`:
- **Standard / Group Match (`!poll.isKnockout`):** `+1` point (`isCorrect = true`)
- **Knockout Match (`poll.isKnockout`):** `+2` points (`isCorrect = true`)

### 2. Exact Scoreline Bonus (`scorePts`)
Awarded only when **both** the exact score (`Number(pred.scoreA) === Number(poll.finalScoreA)` and `Number(pred.scoreB) === Number(poll.finalScoreB)`) **and** `pred.selection === poll.result` match:
- **Standard / Group Match:** `+3` points (`isPerfect = true`, total `4` pts before MotM)
- **Knockout Match:** `+4` points (`isPerfect = true`, total `6` pts before penalties & MotM)

### 3. Knockout Penalty Shootout Bonus
When `poll.isKnockout` is `true`, the real FT+ET score is a draw (`Number(poll.finalScoreA) === Number(poll.finalScoreB)`), the user picked the winning team (`pred.selection === poll.result`), and the user predicted a FT+ET draw (`Number(pred.scoreA) === Number(pred.scoreB)`):
- `+3` points if `Number(pred.penScoreA) === Number(poll.penScoreA)`
- `+3` points if `Number(pred.penScoreB) === Number(poll.penScoreB)`

### 4. Man of the Match (MotM) Priority Bonus
If the resolved poll includes `poll.motmTeam` and `poll.motmJersey`, the user's 3 ranked MotM picks are checked in priority order (awarding at most the highest matching priority):

| Priority Choice | Standard Match | Knockout Match |
| :--- | :--- | :--- |
| **1st Choice (`motm1Team`/`motm1Jersey`)** | `+8` pts | `+10` pts |
| **2nd Choice (`motm2Team`/`motm2Jersey`)** | `+6` pts | `+8` pts |
| **3rd Choice (`motm3Team`/`motm3Jersey`)** | `+4` pts | `+6` pts |

*(MotM bonus points can still be earned even if the match winner/score prediction was wrong.)*

---

## Deduplication & Weekly Champions
- Before awarding points, `onPollUpdate` and `adminRecalcScores` deduplicate predictions per `(pollId, userId)` pair by keeping the latest `timestamp`.
- After a poll resolves, `recalcWeeklyChampions()` scans resolved polls whose `closeTime` is within the last 7 days and writes users ranked by count of `isPerfect === true` predictions to `liveStats/weeklyChampions`.

---

## Unit Tests
Run `npm test` to execute `functions/tests/pointsCalculator.test.js`, which verifies:
1. Standard match exact score (`1 + 3 = 4`)
2. Knockout match exact score (`2 + 4 = 6`)
3. Knockout draw with partial penalty match (`2 + 4 + 3 = 9`)
4. MotM 2nd-choice match with wrong result (`6`)
5. Completely wrong prediction (`0`)
