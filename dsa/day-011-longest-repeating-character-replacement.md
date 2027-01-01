# Day 011 — Longest Repeating Character Replacement

**Pattern:** Sliding window

## Problem

Given a string `s` of uppercase English letters and an integer `k`, you may
change at most `k` characters in the string to any other uppercase letter.
Return the length of the longest substring you can obtain that consists of a
single repeated character.

**Example:** `s = "AABABBA"`, `k = 1` → `4`
(Change one character inside `"AABA"` or `"ABBA"`-style windows to get four
equal letters in a row; no window of length 5 works with only one change.)

## Approach

Slide a window `[left, right]` over the string while keeping a frequency
count of the letters inside it. A window is valid when the number of
characters that are *not* the most frequent letter in the window is at most
`k`, because those are exactly the characters we would need to replace:
`(right - left + 1) - maxFreq <= k`.

Expand `right` one step at a time, updating the counts and `maxFreq`. While
the window is invalid, move `left` forward and decrement that letter's count.
`maxFreq` never needs to decrease: a smaller `maxFreq` could only shrink the
best window we have already found, so keeping the historical maximum is safe
and keeps the window size from ever needing to contract below the answer.
Track the largest valid window length seen.

## Complexity

- **Time:** O(n) — each index enters and leaves the window at most once.
- **Space:** O(1) — a fixed 26-entry frequency array.

## Code (JavaScript)

```js
function characterReplacement(s, k) {
  const count = new Array(26).fill(0);
  let left = 0;
  let maxFreq = 0;
  let ans = 0;

  for (let right = 0; right < s.length; right++) {
    const idx = s.charCodeAt(right) - 65; // 'A' = 65
    count[idx]++;
    maxFreq = Math.max(maxFreq, count[idx]);

    // Characters to replace = window length - most frequent letter.
    while ((right - left + 1) - maxFreq > k) {
      count[s.charCodeAt(left) - 65]--;
      left++;
    }

    ans = Math.max(ans, right - left + 1);
  }

  return ans;
}

console.log(characterReplacement("ABAB", 2));    // 4
console.log(characterReplacement("AABABBA", 1)); // 4
```

## Test run

```
$ node solution.js
4
4
```
