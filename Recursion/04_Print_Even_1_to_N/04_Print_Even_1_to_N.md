# Q4. Print Even Numbers from 1 to N Using Recursion

## Problem Statement

Given an integer `N`, print all even numbers from `1` to `N` in increasing order using recursion.

### Example

**Input:**
```text
7
```

**Output:**
```text
2
4
6
```

## Approach

We use recursion to reach the base case first. While returning from recursive calls, we check whether the current number is even.

If the number is even, we print it.

## Logic

1. Take input `N`.
2. Call the recursive function `recback(N)`.
3. If `n == 0`, stop recursion using `return`.
4. Call `recback(n - 1)`.
5. After the recursive call returns, check `n % 2 == 0`.
6. If true, print `n`.

## Java Code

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

        if(n % 2 == 0) {
            System.out.println(n);
        }
    }
}
```

## Dry Run

**Input:** `N = 7`

### Phase 1: Recursive Calls (Going Down)

```text
recback(7)
    |
recback(6)
    |
recback(5)
    |
recback(4)
    |
recback(3)
    |
recback(2)
    |
recback(1)
    |
recback(0)
    |
  return
```

### Phase 2: Returning from Recursion

| Function Call | Condition | Action |
|---|---|---|
| recback(1) | 1 % 2 == 0 | Skip |
| recback(2) | 2 % 2 == 0 | Print 2 |
| recback(3) | 3 % 2 == 0 | Skip |
| recback(4) | 4 % 2 == 0 | Print 4 |
| recback(5) | 5 % 2 == 0 | Skip |
| recback(6) | 6 % 2 == 0 | Print 6 |
| recback(7) | 7 % 2 == 0 | Skip |

### Final Output

```text
2
4
6
```

## Flow of Execution

```text
        recback(7)
            |
        recback(6)
            |
        recback(5)
            |
        recback(4)
            |
        recback(3)
            |
        recback(2)
            |
        recback(1)
            |
        recback(0)
            |
          return
            |
       Check n = 1
         Skip
            |
       Check n = 2
        Print 2
            |
       Check n = 3
         Skip
            |
       Check n = 4
        Print 4
            |
       Check n = 5
         Skip
            |
       Check n = 6
        Print 6
            |
       Check n = 7
         Skip
```

## Complexity Analysis

- **Time Complexity:** `O(N)` — Each number from N to 1 is processed once.
- **Auxiliary Space Complexity:** `O(N)` — The recursion stack stores up to N function calls.

## LeetCode Submission Screenshot

![Accepted Submission](ss/rec4.png)

## Key Learnings

1. The base case stops recursion when `n == 0`.
2. `recback(n - 1)` makes recursive calls until the base case is reached.
3. Statements after the recursive call execute during the return phase.
4. `n % 2 == 0` checks whether a number is even.
5. Printing after the recursive call produces increasing order.

## Final Conclusion

Successfully solved the problem using recursion without loops.

**Result:** Correct solution — 10/10.

