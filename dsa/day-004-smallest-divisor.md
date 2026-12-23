# Day 004 — Find the Smallest Divisor Given a Threshold

**Pattern:** Binary search on answer (Striver A2Z)

## Problem

Given an array `nums` and an integer `threshold`, choose a positive divisor
`d`. For each number, divide it by `d` and round the result up, then sum all
the rounded values. Return the smallest divisor for which this sum is less
than or equal to `threshold`.

**Example**

```
Input:  nums = [1, 2, 5, 9], threshold = 6
Output: 5
```

With divisor 5 the rounded values are 1, 1, 1 and 2, summing to 5, which is
within the threshold. Any smaller divisor gives a sum above 6.

## Approach

As the divisor grows, each rounded quotient can only stay the same or
decrease, so the total sum is monotonically non-increasing in `d`. That makes
the feasibility check ("is the sum at most `threshold`?") monotonic: once a
divisor works, every larger divisor also works. Binary search the divisor in
the range `1..max(nums)` for the smallest feasible value, evaluating the sum
in one linear pass per step. The upper bound `max(nums)` always works because
every quotient then rounds up to 1.

## Complexity

- **Time:** O(n · log(max(nums))) — one O(n) check per binary-search step.
- **Space:** O(1) extra.

## Code (JavaScript)

```js
function smallestDivisor(nums, threshold) {
  const sumAt = (d) => nums.reduce((s, x) => s + Math.ceil(x / d), 0);
  let lo = 1;
  let hi = Math.max(...nums);
  while (lo < hi) {
    const mid = lo + Math.floor((hi - lo) / 2);
    if (sumAt(mid) <= threshold) hi = mid;
    else lo = mid + 1;
  }
  return lo;
}

console.log(smallestDivisor([1, 2, 5, 9], 6));            // 5
console.log(smallestDivisor([44, 22, 33, 11, 1], 5));     // 44
console.log(smallestDivisor([21212, 10101, 12121], 1000000)); // 1
```

## Test run

```
$ node day-004.js
5
44
1
```
