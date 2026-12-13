# Q5. Print Odd Numbers from 1 to N Using Recursion

## Problem Statement

Given an integer `N`, print all odd numbers from `1` to `N` in increasing order using recursion.

### Example

**Input:**
```text
7
```

**Output:**
```text
1
3
5
7
```

## Approach

We use recursion to reach the base case first. While returning from recursive calls, we check whether the current number is odd.

If the number is odd, we print it.

## Logic

1. Take input `N`.
2. Call the recursive function `recback(N)`.
3. If `n == 0`, stop recursion using `return`.
4. Call `recback(n - 1)`.
5. After the recursive call returns, check `n % 2 != 0`.
6. If true, print `n`.

## Java Code

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int a = sc.nextInt();
        recback(a);
    }

    public static void recback(int n) {
        if(n == 0) {
            return;
        }

        recback(n - 1);

        if(n % 2 != 0) {
            System.out.println(n);
        }
    }
}
```

## Dry Run

**Input:** `N = 5`

### Phase 1: Recursive Calls (Going Down)

```text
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
| recback(1) | 1 % 2 != 0 | Print 1 |
| recback(2) | 2 % 2 != 0 | Skip |
| recback(3) | 3 % 2 != 0 | Print 3 |
| recback(4) | 4 % 2 != 0 | Skip |
| recback(5) | 5 % 2 != 0 | Print 5 |

### Final Output

```text
1
3
5
```

## Flow of Execution

```text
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
        Print 1
            |
       Check n = 2
         Skip
            |
       Check n = 3
        Print 3
            |
       Check n = 4
         Skip
            |
       Check n = 5
        Print 5
```

## Complexity Analysis

- **Time Complexity:** `O(N)` — Each number from N to 1 is processed once.
- **Auxiliary Space Complexity:** `O(N)` — The recursion stack stores up to N function calls.

## LeetCode Submission Screenshot

![Accepted Submission](ss/rec5.png)

## Key Learnings

1. The base case stops recursion when `n == 0`.
2. `recback(n - 1)` makes recursive calls until the base case is reached.
3. Statements after the recursive call execute during the return phase.
4. `n % 2 != 0` checks whether a number is odd.
5. Printing after the recursive call produces increasing order.

## Final Conclusion

Successfully solved the problem using recursion without loops.

**Result:** Correct solution — 10/10.
