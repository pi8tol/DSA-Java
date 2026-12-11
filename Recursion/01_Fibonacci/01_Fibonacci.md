# 509. Fibonacci Number

**Difficulty:** Easy  
**Topic:** Recursion, Math  
**Approach:** Basic Recursion

## Problem

Given an integer `n`, calculate the `n`th Fibonacci number.

The Fibonacci sequence starts with `0` and `1`. Every next number is the sum of the two preceding numbers.

**Formula:**
- `F(0) = 0`
- `F(1) = 1`
- `F(n) = F(n - 1) + F(n - 2)` for `n > 1`

## Approach

Use recursion to calculate the Fibonacci number.

- Check the base cases for `n == 0` and `n == 1`.
- If neither base case matches, recursively calculate the previous two Fibonacci numbers.
- Add both results and return the sum.

## Logic

1. If `n == 0`, return `0`.
2. If `n == 1`, return `1`.
3. Call `fib(n - 1)` to calculate the previous Fibonacci number.
4. Call `fib(n - 2)` to calculate the Fibonacci number before that.
5. Add both results and return the answer.

## Java Solution

```java
class Solution {
    public int fib(int n) {
        if (n == 0) {
            return 0;
        }

        if (n == 1) {
            return 1;
        }

        return fib(n - 1) + fib(n - 2);
    }
}
```

## Example

**Input:** `n = 4`

**Calculation:**

```text
fib(4)
= fib(3) + fib(2)
= 2 + 1
= 3
```

**Output:** `3`

## Complexity Analysis

**Time Complexity: O(2^n)**

Each recursive call can generate two more recursive calls, resulting in repeated calculations.

**Space Complexity: O(n)**

The maximum depth of the recursive call stack is proportional to `n`.

## Key Learning

- Understanding recursion and recursive function calls.
- Identifying base cases.
- Breaking a problem into smaller subproblems.
- Applying the Fibonacci recurrence formula.
- Understanding how recursive calls return values.

## LeetCode Submission Screenshot

![LeetCode Accepted Submission](ss/509_leetcode.png)

