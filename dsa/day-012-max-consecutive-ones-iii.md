# Day 012 — Max Consecutive Ones III

**Pattern:** Sliding window

## Problem

Given a binary array and an integer `k`, flip at most `k` zeros to ones.
Return the maximum number of consecutive ones you can get.

Example: nums = [1,1,1,0,0,0,1,1,1,1,0], k = 2 → answer 6.

## Approach

Slide a window that may contain at most `k` zeros — those are the flips.
Extend the right end; count zeros inside; whenever zeros exceed `k`,
shrink from the left until back within budget. Every valid window is a
candidate answer, so track the largest size seen.

## Complexity

- Time: O(n) — each pointer moves at most n steps.
- Space: O(1).

## Code (JavaScript)

```js
function longestOnes(nums, k) {
  let left = 0, zeros = 0, best = 0;
  for (let right = 0; right < nums.length; right++) {
    if (nums[right] === 0) zeros++;
    while (zeros > k) {
      if (nums[left] === 0) zeros--;
      left++;
    }
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

## Test run

```
longestOnes([1,1,1,0,0,0,1,1,1,1,0], 2) → 6
longestOnes([0,0,1,1,0,0,1,1,1,0,1,1,0,0,0,1,1,1,1], 3) → 10
```
