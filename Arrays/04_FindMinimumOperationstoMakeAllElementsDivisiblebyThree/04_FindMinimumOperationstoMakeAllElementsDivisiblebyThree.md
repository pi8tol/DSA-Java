# Find Minimum Operations to Make All Elements Divisible by Three

**Difficulty:** Easy  
**Topic:** Arrays, Math, Modulo  
**Approach:** Modulo + Counting

## Problem

Given an integer array `nums`, in one operation, you can add or subtract 1 from any element.

Return the minimum number of operations required to make every element divisible by 3.

## Approach

Use the modulo (`%`) operator to check whether each element is divisible by 3.

- If the remainder is `0`, the element is already divisible by 3. No operation is needed.
- If the remainder is `1` or `2`, exactly one operation is needed to make it divisible by 3.
- Count the elements that are not divisible by 3.

## Logic

1. Initialize `step = 0`.
2. Traverse the array using a `for` loop.
3. Check whether `nums[i] % 3 != 0`.
4. If true, increment `step` by 1.
5. Continue until all elements are checked.
6. Return the total number of operations.

## Java Solution

```java
class Solution {
    public int minimumOperations(int[] nums) {
        int step = 0;

        for (int i = 0; i < nums.length; i++) {
            if (nums[i] % 3 != 0) {
                step++;
            }
        }

        return step;
    }
}
```

## Example

**Input:**
```java
nums = [1, 2, 3, 4]
```

**Dry Run:**

| Number | Remainder (`% 3`) | Operations |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 2 | 1 |
| 3 | 0 | 0 |
| 4 | 1 | 1 |

**Total operations:** `3`

**Output:** `3`

## Complexity Analysis

**Time Complexity: O(n)**

We traverse the array exactly once.

**Space Complexity: O(1)**

We use only one extra variable, `step`, without creating another array.

## Key Learning

- Understanding the modulo (`%`) operator.
- Checking divisibility using remainder.
- Using conditional statements to count operations.
- Simplifying multiple conditions into one condition.
- Solving array problems using mathematical observations.

## LeetCode Submission Screenshot

![LeetCode Accepted Submission](ss/3190_leetcode.png)

