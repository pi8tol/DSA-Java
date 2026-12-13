# Q1. Print 1 to N Using Recursion

**Difficulty:** Easy  
**Platform:** Recursion Practice  
**Topics:** Recursion, Base Case, Recursive Calls, Call Stack

## Problem Statement

Given an integer `N`, print all numbers from `1` to `N` using recursion.

You must print the numbers in increasing order.

**Constraints:**
- Use recursion.
- Do not use loops.
- Print each number on a separate line.

## Example 1

**Input:**
```text
5
```

**Output:**
```text
1
2
3
4
5
```

**Explanation:**

The recursive function calls itself with decreasing values of `N` until it reaches the base case.

While returning from the recursive calls, it prints each number.

---

# Approach 1: Recursion Using Call Stack

## Logic

The main idea is to call the recursive function with `n - 1` before printing the current value of `n`.

This makes the function reach the base case first.

After reaching the base case, the recursive calls start returning, and each call prints its own value.

## Base Case

```java
if(n == 0) {
    return;
}
```

When `n` becomes `0`, the function stops calling itself and returns.

## Steps

1. Pass the input number `N` to the recursive function.
2. Check whether `n == 0`.
3. If true, stop the recursion using `return`.
4. Otherwise, call `recback(n - 1)`.
5. After the recursive call finishes, print the current value of `n`.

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
        System.out.println(n);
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

Now each previous function call resumes and executes:

```java
System.out.println(n);
```

| Returning Function | Printed Value |
|---|---|
| `recback(1)` | 1 |
| `recback(2)` | 2 |
| `recback(3)` | 3 |
| `recback(4)` | 4 |
| `recback(5)` | 5 |

**Output:**

```text
1
2
3
4
5
```

## Complexity Analysis

Let N be the input number.

| Complexity | Value |
|---|---|
| Time | O(N) |
| Auxiliary Space | O(N) |

**Time Complexity: O(N)**

The function makes N recursive calls before reaching the base case. Each call performs constant-time work.

**Auxiliary Space: O(N)**

Each recursive call occupies a separate stack frame. The maximum recursion depth is N.

## Key Learnings

- Understanding the base case in recursion.
- Making recursive calls using `n - 1`.
- Understanding how the call stack works.
- Learning the difference between going down and coming back.
- Understanding why placing `System.out.println(n)` after the recursive call prints numbers in increasing order.

# Final Conclusion

Recursion can print numbers in increasing order without using loops.

The important concept is to place the recursive call before the print statement.

**Key idea:**

- Going down: `5 → 4 → 3 → 2 → 1 → 0`
- Coming back: `1 → 2 → 3 → 4 → 5`

The call stack allows the function to remember each value of `n` and print it while returning.

## Screenshot

![Approach 1 Accepted Submission](ss/rec1.png)
