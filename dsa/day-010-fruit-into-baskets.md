# Day 010 — Fruit Into Baskets

**Pattern:** Sliding window

## Problem

You have two baskets, each holding only one type of fruit. Walking along a
row of trees, find the longest contiguous stretch containing at most two
distinct fruit types. Return its length.

Example: fruits = [1, 2, 3, 2, 2] → answer 4 (the stretch [2, 3, 2, 2]).

## Approach

Slide a window with two pointers and a frequency map of the types inside
it. Extend the right end one tree at a time; whenever a third type enters,
shrink from the left until only two types remain. The window is always
valid after shrinking, so track its largest size.

## Complexity

- Time: O(n) — each pointer moves at most n steps.
- Space: O(1) — the map holds at most three types.

## Code (JavaScript)

```js
function totalFruit(fruits) {
  const count = new Map();
  let left = 0, best = 0;
  for (let right = 0; right < fruits.length; right++) {
    count.set(fruits[right], (count.get(fruits[right]) || 0) + 1);
    while (count.size > 2) {
      const n = count.get(fruits[left]) - 1;
      if (n === 0) count.delete(fruits[left]); else count.set(fruits[left], n);
      left++;
    }
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

## Test run

```
totalFruit([1, 2, 1]) → 3
totalFruit([0, 1, 2, 2]) → 3
totalFruit([1, 2, 3, 2, 2]) → 4
```
