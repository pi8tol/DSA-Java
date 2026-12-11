# 1920. Build Array from Permutation

**Difficulty:** Easy  
**Platform:** LeetCode  
**Topics:** Array

## Problem Statement

Given a zero-based permutation `nums` (0-indexed), build an array `ans` of the same length where:

`ans[i] = nums[nums[i]]`

Return the array `ans`.

## Example 1

**Input:**
```text
nums = [0, 2, 1, 5, 3, 4]
```

**Output:**
```text
[0, 1, 2, 4, 5, 3]
```

**Explanation:**

- ans[0] = nums[nums[0]] = nums[0] = 0
- ans[1] = nums[nums[1]] = nums[2] = 1
- ans[2] = nums[nums[2]] = nums[1] = 2
- ans[3] = nums[nums[3]] = nums[5] = 4
- ans[4] = nums[nums[4]] = nums[3] = 5
- ans[5] = nums[nums[5]] = nums[4] = 3

## Approach

1. Create a new array `ans` with the same length as `nums`.
2. Traverse the original array using a `for` loop.
3. For every index `i`, access `nums[i]`.
4. Use that value as an index to access another element: `nums[nums[i]]`.
5. Store the result in `ans[i]`.
6. Return the new array.

## Java Solution

```java
class Solution {
    public int[] buildArray(int[] nums) {
        int[] ans=new int[nums.length];
        for(int i=0;i<nums.length;i++){
            ans[i]=nums[nums[i]];
        }
        return ans;
    }
}
```

## Dry Run

**Input:** `nums = [0, 2, 1, 5, 3, 4]`

| i | nums[i] | nums[nums[i]] | ans[i] |
|---:|---:|---:|---:|
| 0 | 0 | nums[0] = 0 | 0 |
| 1 | 2 | nums[2] = 1 | 1 |
| 2 | 1 | nums[1] = 2 | 2 |
| 3 | 5 | nums[5] = 4 | 4 |
| 4 | 3 | nums[3] = 5 | 5 |
| 5 | 4 | nums[4] = 3 | 3 |

**Final Array:** `[0, 1, 2, 4, 5, 3]`

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(N) | One traversal of the array. |
| Space | O(N) | A new array of size N is created. |

## Key Learnings

- Array indexing using values from another array.
- Understanding nested array access: `nums[nums[i]]`.
- Creating and returning a new array.
- Traversing arrays using a `for` loop.

## Optimization Learned

An in-place encoding technique can reduce auxiliary space to O(1), but it is more complex. The current solution is simple, readable, and efficient with O(N) time complexity.

![LeetCode Accepted Submission](ss/1920_leetcode.png)
