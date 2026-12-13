# Q3. Print Hello N Times Using Recursion

**Difficulty:** Easy  
**Platform:** Recursion Practice  
**Topics:** Recursion, Base Case, Recursive Calls, Call Stack

## Problem Statement

Given an integer `N`, print `"Hello"` exactly N times using recursion.

**Constraints:**
- Use recursion.
- Do not use loops.
- Print Hello exactly N times.

## Example 1

**Input:**
```text
5
```

**Output:**
```text
Hello
Hello
Hello
Hello
Hello
```

**Explanation:**

The recursive function calls itself with decreasing values of N until it reaches the base case.

While returning from the recursive calls, it prints `"Hello"` once for each call.

---

# Approach 1: Recursion Using Call Stack

## Logic

The main idea is to call the recursive function with `n - 1` before printing `"Hello"`.

This makes the function reach the base case first.

After reaching the base case, the recursive calls start returning, and each call prints `"Hello"`.

## Base Case

```java
if(n == 0) {
    return;
}
```

When `n` becomes `0`, the function stops calling itself and returns.

## Steps

1. Pass the input number N to the recursive function.
2. Check whether `n == 0`.
3. If true, stop recursion using `return`.
4. Otherwise, call `recback(n - 1)`.
5. After the recursive call finishes, print `"Hello"`.

## Java Solution

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int ab = sc.nextInt();

        recback(ab);
    }

    public static void recback(int n) {
        if(n == 0) {
            return;
        }

        recback(n - 1);
        System.out.println("hello");
    }
}
```

## Dry Run

**Input:** `N = 5`

### Phase 1: Going Down (Recursive Calls)

| Function Call | Next Call |
|---|---|
| `recback(5)` | `recback(4)` |
| `recback(4)` | `recback(3)` |
| `recback(3)` | `recback(2)` |
| `recback(2)` | `recback(1)` |
| `recback(1)` | `recback(0)` |
| `recback(0)` | Base case reached |

At `n = 0`, the function returns without printing anything.

### Phase 2: Coming Back (Returning)

Each recursive call resumes and executes:

```java
System.out.println("hello");
```

| Returning Function | Action |
|---|---|
| `recback(1)` | Prints Hello |
| `recback(2)` | Prints Hello |
| `recback(3)` | Prints Hello |
| `recback(4)` | Prints Hello |
| `recback(5)` | Prints Hello |

**Output:**

```text
Hello
Hello
Hello
Hello
Hello
```

## Complexity Analysis

Let N be the input number.

| Complexity | Value |
|---|---|
| Time | O(N) |
| Auxiliary Space | O(N) |

**Time Complexity: O(N)**

The function makes N recursive calls. Each call performs constant-time work.

**Auxiliary Space: O(N)**

Each recursive call occupies a separate stack frame. The maximum recursion depth is N.

## LeetCode Submission Screenshot

![Accepted Submission](ss/rec3.png)

---

## Key Learnings

- Using recursion to repeat an operation N times.
- Understanding the base case.
- Making recursive calls using `n - 1`.
- Printing while returning from recursive calls.
- Understanding how each recursive call maintains its own stack frame.
- Understanding that identical output can be produced by printing before or after recursion.

# Final Conclusion

Recursion can be used to print a message N times without using loops.

The important concept is to make N recursive calls and use the base case to stop recursion.

**Key idea:**

- Going down: `5 → 4 → 3 → 2 → 1 → 0`
- Coming back: Prints Hello 5 times.

**Preferred approach:** Recursive call followed by the print statement.
