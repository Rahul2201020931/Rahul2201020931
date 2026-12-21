# Day 002 — Capacity To Ship Packages Within D Days

**Pattern:** Binary search on answer

## Problem

Packages with given weights must be shipped in order within `days` days.
Each day the ship carries a consecutive batch whose total weight does not
exceed its capacity. Find the minimum ship capacity that gets everything
shipped within `days` days.

Example: weights = [1,2,3,4,5,6,7,8,9,10], days = 5 → answer 15.
Batches: [1,2,3,4,5], [6,7], [8], [9], [10] — max load 15.

## Approach

Feasibility is monotonic: if a capacity works, every larger capacity also
works. So binary-search the capacity between the heaviest single package
(lower bound — it must fit) and the total weight (upper bound — one day).
For a candidate capacity, greedily pack each day as full as possible and
count the days needed; if that count is within `days`, try smaller,
otherwise go bigger.

## Complexity

- Time: O(n log(sum)) — each feasibility check is one pass.
- Space: O(1).

## Code (JavaScript)

```js
function shipWithinDays(weights, days) {
  const feasible = (cap) => {
    let used = 1, load = 0;
    for (const w of weights) {
      if (load + w > cap) { used++; load = 0; }
      load += w;
    }
    return used <= days;
  };
  let lo = Math.max(...weights), hi = weights.reduce((a, b) => a + b, 0);
  while (lo < hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (feasible(mid)) hi = mid; else lo = mid + 1;
  }
  return lo;
}
```

## Test run

```
shipWithinDays([1,2,3,4,5,6,7,8,9,10], 5) → 15
shipWithinDays([3,2,2,4,1,4], 3)          → 6
shipWithinDays([1,2,3,1,1], 4)            → 3
```
