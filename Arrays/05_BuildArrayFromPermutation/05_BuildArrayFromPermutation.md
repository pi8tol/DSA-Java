# LeetCode 1920: Build Array from Permutation

## Problem
Given a zero-based permutation `nums`, build an array `ans` where:

`ans[i] = nums[nums[i]]`

Return the resulting array.

## Approach: Array Traversal

1. Create a new array `ans` with the same length as `nums`.
2. Traverse the input array using a single `for` loop.
3. Use `nums[i]` as an index to access another element in `nums`.
4. Store `nums[nums[i]]` in `ans[i]`.
5. Return the resulting array.

## Java Solution

```java
class Solution {
    public int[] buildArray(int[] nums) {
        int[] ans = new int[nums.length];

        for (int i = 0; i < nums.length; i++) {
            ans[i] = nums[nums[i]];
        }

        return ans;
    }
}
```

## Example

**Input:**
```text
nums = [0, 2, 1, 5, 3, 4]
```

**Dry Run:**

| i | nums[i] | nums[nums[i]] | ans[i] |
|---|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 1 | 2 | 1 | 1 |
| 2 | 1 | 2 | 2 |
| 3 | 5 | 4 | 4 |
| 4 | 3 | 5 | 5 |
| 5 | 4 | 3 | 3 |

**Output:**
```text
[0, 1, 2, 4, 5, 3]
```

## Complexity Analysis

- **Time Complexity:** O(n) — We traverse the array once.
- **Space Complexity:** O(n) — We create a new array of size n.

## Key Learning

- Understand nested array indexing: `nums[nums[i]]`.
- Use a single loop when each output element can be calculated independently.
- Avoid unnecessary nested loops.

## Screenshot

Add your LeetCode submission screenshot here:

`screenshots/1920_leetcode.png`
