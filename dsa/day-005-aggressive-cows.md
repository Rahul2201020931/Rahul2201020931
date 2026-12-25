# Day 005 — Aggressive Cows

**Pattern:** Binary search on answer

## Problem

Given stall positions on a line and `k` cows, place the cows in stalls so
that the minimum distance between any two cows is as large as possible.
Return that largest minimum distance.

Example: stalls = [1, 2, 4, 8, 9], k = 3 → answer 3.
Place cows at 1, 4 and 8 — gaps of 3 and 4, minimum 3.

## Approach

Feasibility is monotonic: if cows can be placed with minimum distance `d`,
they can also be placed with any smaller distance. So binary-search `d`
between 1 and the span of the stalls. For a candidate `d`, greedily place
each next cow in the first stall at least `d` away from the previous one
and count how many fit; if at least `k` fit, try a larger distance,
otherwise go smaller. Note the midpoint rounds up here, because we are
searching for the largest feasible value.

## Complexity

- Time: O(n log(span)) — one sort plus a linear check per step.
- Space: O(1) extra.

## Code (JavaScript)

```js
function aggressiveCows(stalls, k) {
  stalls.sort((a, b) => a - b);
  const feasible = (d) => {
    let placed = 1, last = stalls[0];
    for (let i = 1; i < stalls.length; i++) {
      if (stalls[i] - last >= d) { placed++; last = stalls[i]; }
    }
    return placed >= k;
  };
  let lo = 1, hi = stalls[stalls.length - 1] - stalls[0];
  while (lo < hi) {
    const mid = lo + Math.ceil((hi - lo) / 2);
    if (feasible(mid)) lo = mid; else hi = mid - 1;
  }
  return lo;
}
```

## Test run

```
aggressiveCows([1, 2, 4, 8, 9], 3) → 3
aggressiveCows([4, 2, 1, 3, 6], 2) → 5
```
