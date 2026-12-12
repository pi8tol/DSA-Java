# 3736. Minimum Moves to Equal Array Elements III

**Difficulty:** Easy
**Platform:** LeetCode
**Topics:** Arrays, Greedy, Math

## Problem Statement

You are given an integer array `nums`.

In one move, you can increase any single element of the array by `1`.

Return the minimum total number of moves required to make all elements equal.

## Example 1

**Input:**

```text
nums = [2, 1, 3]
```

**Output:**

```text
3
```

**Explanation:**

- Increase 2 to 3 → 1 move.
- Increase 1 to 2 → 1 move.
- Increase 2 to 3 → 1 move.

Total moves = 3.

## Example 2

**Input:**

```text
nums = [4, 4, 5]
```

**Output:**

```text
2
```

**Explanation:**

- Increase the first 4 to 5 → 1 move.
- Increase the second 4 to 5 → 1 move.

Total moves = 2.

---

# Approach 1: Simulation Using While Loop

## Logic

First, find the maximum element in the array.

Then traverse the array and increase each element by `1` until it becomes equal to the maximum.

For every increment, increase the `moves` counter.

## Steps

1. Initialize `moves = 0`.
2. Find the maximum element.
3. Traverse every element.
4. Use a `while` loop until the current element equals the maximum.
5. Increase the element by `1` and increment `moves`.
6. Return the total moves.

## Java Solution

```java
class Solution {
    public int minMoves(int[] nums) {
        int moves = 0;
        int big = nums[0];

        for (int i = 1; i < nums.length; i++) {
            if (nums[i] > big) {
                big = nums[i];
            }
        }

        for (int j = 0; j < nums.length; j++) {
            while (nums[j] < big) {
                nums[j]++;
                moves++;
            }
        }

        return moves;
    }
}
```

## Dry Run

**Input:** `nums = [2, 1, 3]`

Maximum element = `3`.

| Element | Increment operations | Moves |
| ------- | -------------------- | ----: |
| 2       | 2 → 3                |     1 |
| 1       | 1 → 2 → 3            |     2 |
| 3       | Already equal        |     0 |

Total moves = `1 + 2 + 0 = 3`.

**Output:** `3`

## Complexity Analysis

Let N be the number of elements and D be the difference between the maximum and minimum values.

| Complexity      | Value                |
| --------------- | -------------------- |
| Time            | O(N × D) upper bound |
| Auxiliary Space | O(1)                 |

## LeetCode Submission Screenshot – Approach 1

```
![Approach 1 Accepted Submission](ss/3736_leetcode(1).png)
```



---

# Approach 2: Mathematical Approach Using Subtraction

## Logic

Instead of increasing every element one by one, we can directly calculate how many moves each element needs.

Every element must reach the maximum value.

## Formula

For each element:

```text
Moves needed = Maximum element - Current element
```

Total moves:

```text
Total moves = (Maximum - nums[0])
            + (Maximum - nums[1])
            + (Maximum - nums[2])
            + ...
            + (Maximum - nums[n-1])
```

In simple terms, subtract every array element from the maximum and add all the results.

## Steps

1. Initialize `big` with the first array element.
2. Find the maximum element using a loop.
3. Traverse the array again.
4. Calculate `big - nums[i]` for every element.
5. Add the result to `moves`.
6. Return `moves`.

## Java Solution

```java
class Solution {
    public int minMoves(int[] nums) {
        int big = nums[0];
        int moves = 0;

        for (int i = 1; i < nums.length; i++) {
            big = Math.max(big, nums[i]);
        }

        for (int i = 0; i < nums.length; i++) {
            moves += big - nums[i];
        }

        return moves;
    }
}
```

## Dry Run

**Input:** `nums = [2, 1, 3]`

Maximum element = `3`.

| Element | Calculation | Moves |
| ------- | ----------- | ----: |
| 2       | 3 - 2       |     1 |
| 1       | 3 - 1       |     2 |
| 3       | 3 - 3       |     0 |

Total moves:

```text
1 + 2 + 0 = 3
```

**Output:** `3`

## Complexity Analysis

| Complexity      | Value |
| --------------- | ----- |
| Time            | O(N)  |
| Auxiliary Space | O(1)  |

Each array element is processed a constant number of times. No additional array is created.

## LeetCode Submission Screenshot – Approach 2

```
![Approach 1 Accepted Submission](ss/3736_leetcode(2).png)
```

---

# Comparison of Both Approaches

| Comparison          | Simulation           | Subtraction |
| ------------------- | -------------------- | ----------- |
| Finds maximum       | Yes                  | Yes         |
| Uses while loop     | Yes                  | No          |
| Increments elements | Yes                  | No          |
| Uses subtraction    | No                   | Yes         |
| Time Complexity     | O(N × D) upper bound | O(N)        |
| Auxiliary Space     | O(1)                 | O(1)        |

# Key Learnings

- Finding the maximum element in an array.
- Using `while` loops to simulate repeated operations.
- Counting operations using a variable.
- Using subtraction to calculate operations directly.
- Understanding how mathematical optimization improves time complexity.
- Avoiding unnecessary simulation when a direct formula exists.

# Final Conclusion

Both approaches produce the correct minimum number of moves.

**Approach 1:** Simulates each increment and helps understand how the operations work.

**Approach 2:** Uses a mathematical formula to calculate the moves directly.

The subtraction approach is more efficient because it reduces the time complexity to O(N), while keeping auxiliary space at O(1).

**Preferred approach:** Approach 2 – Mathematical subtraction.

