

# Q6 — Multiplication Table Using Recursion

## Problem Statement

Given a number `a` and an ending multiplier `b`, print the multiplication table of `a` from `1` to `b` using recursion.

## Example

**Input:**
```text
5 10
```

**Output:**
```text
5X1:5
5X2:10
5X3:15
5X4:20
5X5:25
5X6:30
5X7:35
5X8:40
5X9:45
5X10:50
```

## Java Solution

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int a = sc.nextInt();
        int b = sc.nextInt();

        recback(a, b);
    }

    public static void recback(int a, int b) {
        if (b == 0) return;

        recback(a, b - 1);

        System.out.println(a + "X" + b + ":" + (a * b));
    }
}
```

## Approach — Recursion + Backtracking

Instead of printing before the recursive call, we first make recursive calls until `b` reaches `0`.

When the calls start returning, we print the multiplication table.

## Logic Explanation

1. Check if `b == 0`. If true, stop.
2. Call `recback(a, b - 1)`.
3. The recursion keeps decreasing `b`.
4. Once `b` reaches `0`, the calls start returning.
5. Print `a * b` during each return.

## Dry Run

Input: `a = 5`, `b = 3`

**Going down (recursive calls):**

```text
recback(5, 3)
    recback(5, 2)
        recback(5, 1)
            recback(5, 0)
                return
```

**Coming back (printing):**

| Returning call | Printed output |
|---|---|
| `recback(5, 1)` | `5X1:5` |
| `recback(5, 2)` | `5X2:10` |
| `recback(5, 3)` | `5X3:15` |

## Flow of Execution

```text
recback(5, 3)
      |
recback(5, 2)
      |
recback(5, 1)
      |
recback(5, 0)
      |
    return
      |
   Print 5X1
      |
   Print 5X2
      |
   Print 5X3
```

## Complexity Analysis

Let `n = b`.

- **Time Complexity:** `O(n)` — one recursive call and one print per multiplier.
- **Auxiliary Space Complexity:** `O(n)` — recursive call stack.

## Screenshot

![Accepted Submission](ss/rec6.png)

## Key Learnings

- `b - 1` moves recursion towards the base condition.
- Printing after the recursive call means printing happens during backtracking.
- Backtracking allows us to print in increasing order even though recursion moves backwards.
- The base condition prevents infinite recursion.

## Final Conclusion

Successfully solved Q6 using recursion and backtracking.

**Status:** Completed  
**Score:** 10/10


