# 1480. Running Sum of 1d Array

**Difficulty:** Easy  
**Topic:** Arrays  
**Approach:** In-place Prefix Sum

## Approach

Use an in-place prefix sum approach. Start traversing the array from index 1 because the first element is already its own running sum.

For every index, add the current element to the previous element, which already stores the previous running sum.

## Logic

1. Start the loop from index 1.
2. Add `nums[i - 1]` to `nums[i]`.
3. Update `nums[i]` with the calculated sum.
4. Continue until the end of the array.
5. Return the modified array.

## Java Solution

```java
class Solution {
    public int[] runningSum(int[] nums) {
        for (int i = 1; i < nums.length; i++) {
            nums[i] = nums[i] + nums[i - 1];
        }
        return nums;
    }
}
```

## Time Complexity

**O(n)** — We traverse the array exactly once.

## Space Complexity

**O(1)** — We modify the original array without creating an additional array.

## Key Learning

Learned how to calculate prefix sums using an in-place approach and reduce extra space usage.

## LeetCode Submission Screenshot

![LeetCode Accepted Submission](screenshots/1480_leetcode.png)
