# Q7 — Sum of First N Natural Numbers Using Recursion

## Problem Statement

Given a positive integer `n`, calculate the sum of the first `n` natural numbers using recursion.

\[
1 + 2 + 3 + \cdots + n
\]

## Example

**Input:**
```text
5
```

**Output:**
```text
15
```

**Explanation:**

\[
1 + 2 + 3 + 4 + 5 = 15
\]

## Approach

Use recursion to add the current number to the sum of all previous natural numbers.

- Base case: When `a == 0`, return `0`.
- Recursive case: Return `a + recback(a - 1)`.

## Java Solution

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int strt = sc.nextInt();

        System.out.println(recback(strt));
    }

    public static int recback(int a) {
        if (a == 0) {
            return a;
        }

        return a + recback(a - 1);
    }
}
```

## Dry Run

Input: `n = 4`

### Going Down — Recursive Calls

| Function Call | Operation |
|---|---|
| recback(4) | 4 + recback(3) |
| recback(3) | 3 + recback(2) |
| recback(2) | 2 + recback(1) |
| recback(1) | 1 + recback(0) |
| recback(0) | Returns 0 |

### Coming Back — Returning Values

| Function Call | Calculation | Return |
|---|---|---:|
| recback(0) | 0 | 0 |
| recback(1) | 1 + 0 | 1 |
| recback(2) | 2 + 1 | 3 |
| recback(3) | 3 + 3 | 6 |
| recback(4) | 4 + 6 | 10 |

**Final Output:**
```text
10
```

## Flow of Execution

```text
recback(4)
    |
    4 + recback(3)
              |
              3 + recback(2)
                        |
                        2 + recback(1)
                                  |
                                  1 + recback(0)
                                            |
                                            Returns 0
                                  |
                                  Returns 1
                        |
                        Returns 3
              |
              Returns 6
    |
    Returns 10
```
## Screenshort


![Accepted Submission](ss/rec7.png)

## Complexity Analysis

- **Time Complexity:** O(n) — Each number from `n` to `0` is processed once.
- **Space Complexity:** O(n) — Recursive calls occupy the call stack.

## Key Learnings

1. A recursive function can return a value instead of printing it.
2. The base case stops further recursive calls.
3. `a + recback(a - 1)` adds values while recursion returns.
4. Recursive calls go downward, but addition happens while coming back.

## Final Conclusion

Successfully solved Q7 using a single-parameter recursive method.

**Score: 10/10**
