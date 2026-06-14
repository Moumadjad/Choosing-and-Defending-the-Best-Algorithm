# Greedy vs Brute Force

## 1. Problem

The system must select the **maximum number of non-overlapping tasks** a delivery driver can complete.

Each task has:
- `start`: start time
- `end`: end time

---

## 2. Test Data

```js
const tasks = [
  { start: 1, end: 3 },
  { start: 2, end: 5 },
  { start: 4, end: 6 },
  { start: 6, end: 7 },
  { start: 5, end: 9 },
  { start: 8, end: 10 }
];
```

---

## 3. Solution 1 — Brute Force

**Principle:** Test every possible combination and keep the best valid solution.

```js
function isValidSet(set) {
  const sorted = [...set].sort((a, b) => a.end - b.end);
  for (let i = 1; i < sorted.length; i++) {
    if (sorted[i].start < sorted[i - 1].end) return false;
  }
  return true;
}

function bruteForce(tasks) {
  let best = [];
  const n = tasks.length;

  for (let mask = 0; mask < (1 << n); mask++) {
    let subset = [];
    for (let i = 0; i < n; i++) {
      if (mask & (1 << i)) subset.push(tasks[i]);
    }
    if (isValidSet(subset) && subset.length > best.length) best = subset;
  }

  return best;
}
```

**Complexity:**
| | |
|---|---|
| Time | O(2ⁿ) |
| Space | High — all subsets stored in memory |

---

## 4. Solution 2 — Greedy (recommended)

**Principle:** Always pick the task that finishes earliest.

```js
function greedy(tasks) {
  const sorted = [...tasks].sort((a, b) => a.end - b.end);
  const result = [];
  let lastEnd = -Infinity;

  for (const task of sorted) {
    if (task.start >= lastEnd) {
      result.push(task);
      lastEnd = task.end;
    }
  }

  return result;
}
```

**Complexity:**
| | |
|---|---|
| Time | O(n log n) — dominated by the sort |
| Space | O(n) |

---

## 5. Performance Test (10,000 tasks)

```js
function generateTasks(n) {
  const tasks = [];
  for (let i = 0; i < n; i++) {
    const start = Math.floor(Math.random() * 10000);
    const end = start + Math.floor(Math.random() * 50) + 1;
    tasks.push({ start, end });
  }
  return tasks;
}

const bigTasks = generateTasks(10000);

console.time("Greedy");
greedy(bigTasks);
console.timeEnd("Greedy");

// Do not run brute force on large inputs — it will hang
// console.time("Brute Force");
// bruteForce(bigTasks);
// console.timeEnd("Brute Force");
```

---

## 6. Comparison

### Performance

| Algorithm | Time Complexity | Suitable for large inputs? |
|---|---|---|
| Greedy | O(n log n) | Yes |
| Brute Force | O(2ⁿ) | No |

> Greedy is vastly more suited for real-time scheduling.

### Maintainability

| | Greedy | Brute Force |
|---|---|---|
| Readability | Simple and clear | Complex |
| Scalability | Robust | Does not scale |
| Production use | Recommended | Avoid |