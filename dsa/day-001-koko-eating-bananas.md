# Day 001 — Koko Eating Bananas

- **Pattern:** Binary search on answer
- **Source:** Striver A2Z sheet — Binary Search (BS on answers); LeetCode 875

## Problem

There are piles of bananas, `piles[i]` bananas in pile `i`. Koko eats at a
fixed speed of `k` bananas per hour. Each hour she picks one pile and eats up
to `k` bananas from it; if the pile has fewer than `k`, she finishes it and
waits for the next hour (she never starts a second pile in the same hour).
Given `h` hours total, find the smallest integer speed `k` that lets her
finish every pile within `h` hours.

### Example

```
piles = [3, 6, 7, 11], h = 8  ->  4
```

At speed 4 she needs `ceil(3/4) + ceil(6/4) + ceil(7/4) + ceil(11/4)`
= `1 + 2 + 2 + 3 = 8` hours. Speed 3 needs `1 + 2 + 3 + 4 = 10` hours,
so 4 is the minimum.

## Approach

The answer `k` lies between 1 and `max(piles)` — eating faster than the
biggest pile never helps, because a pile still takes at least one hour.
Feasibility is monotonic: if speed `k` finishes in time, every speed above
`k` also does; if `k` is too slow, every speed below it is too. That makes
the speed range binary-searchable:

1. `canFinish(k)` sums `ceil(pile / k)` over all piles (early-exit once the
   total passes `h`) and checks whether it is `<= h`.
2. Binary search the smallest `k` in `[1, max(piles)]` with
   `canFinish(k) == true`: when a mid works, record it and search lower;
   when it doesn't, search higher.

## Complexity

- **Time:** `O(n * log(max(piles)))` — each feasibility check is `O(n)` and
  the search halves the range each step.
- **Space:** `O(1)` extra.

## Code (JavaScript)

```js
function minEatingSpeed(piles, h) {
  const canFinish = (k) => {
    let hours = 0;
    for (const p of piles) {
      hours += Math.ceil(p / k);
      if (hours > h) return false; // early exit
    }
    return hours <= h;
  };

  let lo = 1;
  let hi = Math.max(...piles);
  let ans = hi;

  while (lo <= hi) {
    const mid = Math.floor((lo + hi) / 2);
    if (canFinish(mid)) {
      ans = mid;
      hi = mid - 1; // try a slower speed
    } else {
      lo = mid + 1; // too slow, speed up
    }
  }
  return ans;
}

console.log(minEatingSpeed([3, 6, 7, 11], 8));      // 4
console.log(minEatingSpeed([30, 11, 23, 4, 20], 5)); // 30
console.log(minEatingSpeed([30, 11, 23, 4, 20], 6)); // 23
```

### Test run

```
$ node day-001-koko-eating-bananas.js
4
30
23
```
