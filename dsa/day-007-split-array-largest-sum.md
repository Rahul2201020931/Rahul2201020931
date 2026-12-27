# Day 007 — Split Array Largest Sum

**Pattern:** Binary search on answer (Striver A2Z)

## Problem

Given an integer array `nums` and an integer `k`, split `nums` into `k`
non-empty contiguous subarrays so that the largest sum of any subarray is as
small as possible. Return that minimized largest sum.

**Example:** `nums = [7, 2, 5, 10, 8]`, `k = 2` → `18`
(Split as `[7, 2, 5]` and `[10, 8]`; the larger sum is 18, and no split does better.)

## Approach

The answer must lie between the largest single element (a subarray containing
it sums to at least that) and the total sum of the array (one subarray). For a
candidate limit, greedily pack elements into subarrays without exceeding the
limit; if that needs at most `k` subarrays, the limit is feasible. Feasibility
is monotonic — if a limit works, every larger limit works too — so binary
search the smallest feasible limit.

## Complexity

- **Time:** O(n · log(sum − max)), one linear feasibility check per step.
- **Space:** O(1) extra.

## Code (JavaScript)

```js
function splitArray(nums, k) {
  const canSplit = (limit) => {
    let parts = 1, sum = 0;
    for (const n of nums) {
      if (sum + n > limit) { parts++; sum = n; } else sum += n;
    }
    return parts <= k;
  };
  let lo = Math.max(...nums), hi = nums.reduce((a, b) => a + b, 0), ans = hi;
  while (lo <= hi) {
    const mid = Math.floor((lo + hi) / 2);
    if (canSplit(mid)) { ans = mid; hi = mid - 1; } else lo = mid + 1;
  }
  return ans;
}

console.log(splitArray([7, 2, 5, 10, 8], 2)); // 18
console.log(splitArray([1, 2, 3, 4, 5], 2));  // 9
console.log(splitArray([1, 4, 4], 3));        // 4
```

**Test run output:**

```
18
9
4
```
