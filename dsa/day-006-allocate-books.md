# Day 006 — Allocate Books

**Pattern:** Binary search on answer (Striver A2Z)

## Problem

Given an array `books` where each element is the number of pages in a book, and
`students` students, allocate books so that:

- every student gets at least one book,
- each book goes to exactly one student, and
- books are allocated in contiguous order.

Minimise the maximum number of pages assigned to any single student. If there
are more students than books, return `-1`.

**Example:** `books = [12, 34, 67, 90]`, `students = 2` → `113`
(Student 1 gets `12 + 34 + 67 = 113`, student 2 gets `90`.)

## Approach

The answer (the smallest possible maximum pages) always lies between the
largest single book and the sum of all books. That range is monotonic: if a
limit `X` works, every larger limit also works. So binary search the limit.

For a candidate limit, greedily hand books to the current student while they
fit; when the next book would exceed the limit, move to the next student.
Greedy is optimal here because taking as many books as possible for the
current student can never hurt the remaining students. If the number of
students needed is within budget, try a smaller limit; otherwise raise it.

## Complexity

- **Time:** O(n · log(sum − max)) — each check is one pass over the books.
- **Space:** O(1) extra.

## Code (JavaScript)

```js
function allocateBooks(books, students) {
  if (students > books.length) return -1;

  const canAllocate = (limit) => {
    let count = 1;
    let pages = 0;
    for (const book of books) {
      if (pages + book <= limit) {
        pages += book;
      } else {
        count++;
        pages = book;
      }
    }
    return count <= students;
  };

  let low = Math.max(...books);
  let high = books.reduce((a, b) => a + b, 0);
  while (low <= high) {
    const mid = Math.floor((low + high) / 2);
    if (canAllocate(mid)) high = mid - 1;
    else low = mid + 1;
  }
  return low;
}
```

## Test run

```
allocateBooks([12, 34, 67, 90], 2) → 113
allocateBooks([10, 20, 30, 40], 2) → 60
allocateBooks([5, 5], 3)           → -1
```
