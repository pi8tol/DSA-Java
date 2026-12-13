# Q2. Print N to 1 Using Recursion

**Difficulty:** Easy  
**Platform:** Recursion Practice  
**Topics:** Recursion, Base Case, Recursive Calls, Call Stack

## Problem Statement

Given an integer `N`, print all numbers from `N` down to `1` using recursion.

You must print the numbers in decreasing order.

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
5
4
3
2
1
```

**Explanation:**

The recursive function prints the current value of `n` before calling itself with `n - 1`.

This prints numbers in decreasing order.

---

# Approach 1: Recursion Using Call Stack

## Logic

The main idea is to print the current value of `n` before making the recursive call.

After printing, call the function with `n - 1`.

This continues until `n` becomes `0`, where the base case stops the recursion.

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
4. Otherwise, print the current value of `n`.
5. Call `recback(n - 1)`.
6. Repeat until the base case is reached.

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

        System.out.println(n);
        recback(n - 1);
    }
}
```

## Dry Run

**Input:** `N = 5`

### Phase 1: Going Down (Recursive Calls)

| Function Call | Action | Next Call |
|---|---|---|
| `recback(5)` | Prints 5 | `recback(4)` |
| `recback(4)` | Prints 4 | `recback(3)` |
| `recback(3)` | Prints 3 | `recback(2)` |
| `recback(2)` | Prints 2 | `recback(1)` |
| `recback(1)` | Prints 1 | `recback(0)` |
| `recback(0)` | Base case reached | Returns |

### Phase 2: Coming Back (Returning)

Since the print statement is before the recursive call, all numbers have already been printed.

The function calls simply return without executing any additional print statements.

**Output:**

```text
5
4
3
2
1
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

![Accepted Submission](ss/rec2.png)

---

## Key Learnings

- Understanding the base case in recursion.
- Printing before making a recursive call.
- Using `n - 1` to decrease the number.
- Understanding how the call stack works.
- Learning why placing the print statement before the recursive call prints numbers in decreasing order.
- Understanding the difference between printing before and after a recursive call.

# Final Conclusion

Recursion can print numbers in decreasing order without using loops.

The important concept is to place the print statement before the recursive call.

**Key idea:**

- Going down: `5 → 4 → 3 → 2 → 1 → 0`
- Printing: `5 → 4 → 3 → 2 → 1`

Unlike Q1, where printing happens while returning, Q2 prints while going down.

**Preferred approach:** Print before the recursive call.
