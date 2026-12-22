# Day 003 — Minimum Number of Days to Make m Bouquets

**Pattern:** Binary search on answer (Striver A2Z)

## Problem

You are given an array `bloomDay`, where `bloomDay[i]` is the day the
i-th flower blooms. To make one bouquet you need `k` **adjacent** flowers
that have already bloomed, and each flower can be used in only one bouquet.
Return the minimum number of days needed to make `m` bouquets, or `-1`
if it is impossible.

**Example**

```
Input:  bloomDay = [1, 10, 3, 10, 2], m = 3, k = 1
Output: 3
```

By day 3, the flowers at positions 0, 2 and 4 have bloomed, so three
single-flower bouquets can be made. On day 2 only two flowers have bloomed.

## Approach

The answer lies between the earliest and latest bloom days. For a candidate
day `d`, checking whether `m` bouquets can be made is a single linear scan:
count runs of consecutive flowers with `bloomDay[i] <= d`, and every full run
of length `k` contributes one bouquet. If a day works, every later day also
works, so the feasibility check is monotonic — binary search for the smallest
feasible day. If `m * k` exceeds the number of flowers, return `-1` upfront.

## Complexity

- **Time:** O(n · log(max − min)) — one O(n) check per binary-search step.
- **Space:** O(1) extra.

## Code (JavaScript)

```js
function minDays(bloomDay, m, k) {
  const n = bloomDay.length;
  if (m * k > n) return -1;

  const canMake = (day) => {
    let bouquets = 0;
    let run = 0;
    for (const bloom of bloomDay) {
      if (bloom <= day) {
        run++;
        if (run === k) {
          bouquets++;
          run = 0;
        }
      } else {
        run = 0;
      }
    }
    return bouquets >= m;
  };

  let lo = Math.min(...bloomDay);
  let hi = Math.max(...bloomDay);
  while (lo < hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (canMake(mid)) hi = mid;
    else lo = mid + 1;
  }
  return lo;
}

console.log(minDays([1, 10, 3, 10, 2], 3, 1));       // 3
console.log(minDays([7, 7, 7, 7, 12, 7, 7], 2, 3)); // 12
console.log(minDays([1, 2, 3], 2, 2));               // -1
```

## Test run

```
$ node day-003.js
3
12
-1
```
