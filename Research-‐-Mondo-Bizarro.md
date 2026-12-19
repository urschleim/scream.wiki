# How `mondo-bizarro` produces `11213`

## The code

```scheme
1 : (define (mondo-bizarro)
2 :   (let ((k (call/cc (lambda (c) c))))
3 :     (display 1)
4 :     (call/cc (lambda (c) (k c)))
5 :     (display 2)
6 :     (call/cc (lambda (c) (k c)))
7 :     (display 3)))
8 :
9 : (mondo-bizarro)
```

## Key mechanism

The `let`-binding `call/cc` captures a *restart* continuation **K**. Invoking **K** with a value `v`
re-runs the body from the top of the `let` with `k = v`.

The two in-body `call/cc` expressions save local "resume here" continuations and hand them to `k`.
Whoever holds `k` decides where execution jumps next.

## Step-by-step trace

| Step | Line | `k` | Action | Output | Description |
|------|------|-----|--------|--------|------------|
| 1    | 1    |     | `(define ...)` |  | Defines mondo-bizarro |
| 1    | 9    | K   | `(mondo-bizarro)` |  | Executes mondo-bizarro |
| 1    | 2    | K   | `(let ...)` |  | Create and call cont->2 : k = cont->2 |
| 1    | 3    | K   | `(display 1)` | `1` | |
| 2    | 4 | K | first `call/cc` captures **C1**, calls `(K C1)` → restart `let` with `k = C1` | | |
| 3    | | C1 | `(display 1)` | `1` | |
| 4    | | C1 | first `call/cc` captures **C2**, calls `(C1 C2)` → resume after first `call/cc`, `k = K` | | |
| 5 || K | `(display 2)` | `2` | |
| 6 || K | second `call/cc` captures **C3**, calls `(K C3)` → restart `let` with `k = C3` | | |
| 7 || C3 | `(display 1)` | `1` ||
| 8 || C3 | first `call/cc` captures **C4**, calls `(C3 C4)` → resume after second `call/cc`, `k = K` | | |
| 9 || K | `(display 3)` | `3` ||


| Step | `k` | Action | Output |
|------|-----|--------|--------|
| 1 | K | `(display 1)` | `1` |
| 2 | K | first `call/cc` captures **C1**, calls `(K C1)` → restart `let` with `k = C1` | |
| 3 | C1 | `(display 1)` | `1` |
| 4 | C1 | first `call/cc` captures **C2**, calls `(C1 C2)` → resume after first `call/cc`, `k = K` | |
| 5 | K | `(display 2)` | `2` |
| 6 | K | second `call/cc` captures **C3**, calls `(K C3)` → restart `let` with `k = C3` | |
| 7 | C3 | `(display 1)` | `1` |
| 8 | C3 | first `call/cc` captures **C4**, calls `(C3 C4)` → resume after second `call/cc`, `k = K` | |
| 9 | K | `(display 3)` | `3` |

**Total output: `1` `1` `2` `1` `3` → `11213`**

## Explanation of the continuation jumps

- **Step 2 → K(C1)**: The restart continuation **K** is invoked, so the `let` body reruns from the
  top with `k` rebound to **C1**.
- **Step 4 → C1(C2)**: **C1** resumes execution *just after* the first `call/cc` (with the
  environment as it was when **C1** was captured, so `k = K`). The passed value **C2** is
  discarded. Execution falls through to `(display 2)`.
- **Step 6 → K(C3)**: The restart continuation **K** is invoked again, rebooting the `let` body
  with `k = C3`.
- **Step 8 → C3(C4)**: **C3** resumes execution *just after* the second `call/cc` (with `k = K`).
  The passed value **C4** is discarded. Execution falls through to `(display 3)`, after which the
  function returns normally.
