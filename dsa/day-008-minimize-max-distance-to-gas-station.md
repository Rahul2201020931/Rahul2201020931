# Day 008 — Minimize Maximum Distance to Gas Station

**Pattern:** Binary search on answer (Striver A2Z)

## Problem

Gas stations sit at sorted positions along a road. You may add `k` new
stations anywhere (not necessarily at integer positions). After adding them,
look at the largest distance between two neighbouring stations. Place the
new stations so that this largest distance is as small as possible, and
return that minimized maximum distance.

**Example:** `stations = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]`, `k = 9` → `0.5`
(One new station in the middle of each of the nine gaps halves every
distance to 0.5.)

## Approach

For a candidate distance `d`, a gap of length `gap` needs
`ceil(gap / d) - 1` new stations inside it so that no piece exceeds `d`.
Summing that over all gaps tells us whether `k` stations are enough for
`d`. Feasibility is monotonic — if `d` works, every larger distance works
too — so binary search the smallest feasible `d` between `0` and the
largest existing gap. Since the answer can be fractional, run a fixed
number of iterations (100 is far more than double precision needs) instead
of an integer loop condition.

## Complexity

- **Time:** O(n · iterations), one linear feasibility check per step;
  100 iterations give precision well beyond 1e-6.
- **Space:** O(1) extra.

## Code (JavaScript)

```js
function minMaxDistance(stations, k) {
  const needed = (d) => {
    let count = 0;
    for (let i = 1; i < stations.length; i++) {
      const gap = stations[i] - stations[i - 1];
      count += Math.ceil(gap / d) - 1;
      if (count > k) return count;
    }
    return count;
  };
  let lo = 0, hi = 0;
  for (let i = 1; i < stations.length; i++) {
    hi = Math.max(hi, stations[i] - stations[i - 1]);
  }
  for (let iter = 0; iter < 100; iter++) {
    const mid = (lo + hi) / 2;
    if (needed(mid) <= k) hi = mid; else lo = mid;
  }
  return Math.round(hi * 1e6) / 1e6;
}

console.log(minMaxDistance([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 9)); // 0.5
console.log(minMaxDistance([1, 13, 17, 23], 5)); // 3
console.log(minMaxDistance([1, 5], 3));           // 1
```

**Test run output:**

```
0.5
3
1
```
