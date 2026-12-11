# LeetCode 1920: Build Array from Permutation

## Problem
Given a zero-based permutation `nums`, build an array `ans` where:

`ans[i] = nums[nums[i]]`

Return the resulting array.

## Approach: Array Traversal

1. Find the length of the input array and store it in `n`.
2. Create a new array `ans` of size `n`.
3. Traverse the input array using a single loop.
4. Store `nums[i]` in `index`.
5. Use `nums[index]` to calculate the required value and store it in `ans[i]`.
6. Return the resulting array.

## Java Solution

```java
class Solution {
    public int[] buildArray(int[] nums) {

        int n = nums.length;
        int[] ans = new int[n];
        int index = 0;

        for (int i = 0; i < n; i++) {
            index = nums[i];
            ans[i] = nums[index];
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

| i | nums[i] | index | nums[index] | ans[i] |
|---|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 1 | 2 | 2 | 1 | 1 |
| 2 | 1 | 1 | 2 | 2 |
| 3 | 5 | 5 | 4 | 4 |
| 4 | 3 | 3 | 5 | 5 |
| 5 | 4 | 4 | 3 | 3 |

**Output:**
```text
[0, 1, 2, 4, 5, 3]
```

## Complexity Analysis

- **Time Complexity:** O(n) — We traverse the array once.
- **Space Complexity:** O(n) — We create a new array of size `n`.

## Key Learning

- Understand nested array indexing: `nums[nums[i]]`.
- Use a temporary variable (`index`) to make the logic easier to understand.
- Avoid unnecessary nested loops when a single operation is sufficient.

## Screenshot

Add your LeetCode submission screenshot here:

`screenshots/1920_leetcode.png`
