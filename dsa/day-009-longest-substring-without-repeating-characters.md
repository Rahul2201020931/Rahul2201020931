# Day 009 — Longest Substring Without Repeating Characters

**Pattern:** Sliding window (Striver A2Z)

## Problem

Given a string `s`, find the length of the longest substring that contains
no repeated character. A substring is a contiguous block of characters,
not a subsequence.

**Example:** `s = "abcabcbb"` → `3` (the substring `"abc"` has all distinct
characters, and no longer substring does).

## Approach

Keep a window `[left, right]` that always contains distinct characters,
and a map from each character to the last index where it was seen. Move
`right` one step at a time. If the new character was last seen inside the
current window, jump `left` to just after that previous occurrence so the
window is distinct again; if it was seen before the window started, it
does not matter. Record the new last-seen index, then update the best
length with the current window size. Each index enters and leaves the
window at most once, so the scan is linear.

## Complexity

- **Time:** O(n), one pass with O(1) map operations per character.
- **Space:** O(min(n, alphabet size)) for the last-seen map.

## Code (JavaScript)

```js
function lengthOfLongestSubstring(s) {
  const lastSeen = new Map();
  let left = 0, best = 0;
  for (let right = 0; right < s.length; right++) {
    const ch = s[right];
    if (lastSeen.has(ch) && lastSeen.get(ch) >= left) {
      left = lastSeen.get(ch) + 1;
    }
    lastSeen.set(ch, right);
    best = Math.max(best, right - left + 1);
  }
  return best;
}

console.log(lengthOfLongestSubstring("abcabcbb")); // 3
console.log(lengthOfLongestSubstring("bbbbb"));    // 1
console.log(lengthOfLongestSubstring("pwwkew"));   // 3
console.log(lengthOfLongestSubstring(""));         // 0
```

**Test run output:**

```
3
1
3
0
```
