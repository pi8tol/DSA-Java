# 3300. Minimum Element After Replacement With Digit Sum

**Difficulty:** Easy  
**Platform:** LeetCode  
**Topic:** Arrays, Digit Manipulation

## Problem Statement

You are given an integer array `nums`.

Replace every element in the array with the sum of its digits.

Return the minimum element in the array after all replacements.

## Example 1

**Input:**
```text
nums = [10, 12, 13, 14]
```

**Output:**
```text
1
```

**Explanation:**

After replacing each number with its digit sum:

- 10 → 1
- 12 → 3
- 13 → 4
- 14 → 5

Updated array: `[1, 3, 4, 5]`

Minimum element = `1`.

## Example 2

**Input:**
```text
nums = [1, 2, 3, 4]
```

**Output:**
```text
1
```

## Example 3

**Input:**
```text
nums = [999, 19, 199]
```

**Output:**
```text
10
```

**Explanation:**

- 999 → 27
- 19 → 10
- 199 → 19

Updated array: `[27, 10, 19]`

Minimum element = `10`.

## Approach

1. Create a new array `newarr` to store the digit sums.
2. Traverse the original array using a `for` loop.
3. Use a `while` loop to extract each digit.
4. Use `% 10` to get the last digit.
5. Use `/ 10` to remove the last digit.
6. Add the extracted digits to calculate the digit sum.
7. Store the digit sum in `newarr`.
8. Reset `ans` to zero before processing the next number.
9. Traverse `newarr` to find the minimum element.
10. Return the minimum value.

## Java Solution

```java
class Solution {
    public int minElement(int[] nums) {
        int sum=0;
        int ans=0;
        int[] newarr= new int[nums.length];
        for(int i=0;i<nums.length;i++){
            while(nums[i]!=0){
                sum=nums[i]%10;
                nums[i]=nums[i]/10;
                ans+=sum;
            }

            newarr[i]=ans;
            ans=0;
        }
        int smalls=newarr[0];
        for(int j=1;j<newarr.length;j++){

            if(smalls>newarr[j]){
                smalls=newarr[j];
            }
        }
        return smalls;

    }
}
```

## Dry Run

**Input:** `nums = [999, 19, 199]`

| Number | Digit calculation | Digit sum |
|---|---|---:|
| 999 | 9 + 9 + 9 | 27 |
| 19 | 9 + 1 | 10 |
| 199 | 9 + 9 + 1 | 19 |

After processing:

`newarr = [27, 10, 19]`

Minimum element = `10`.

**Output:** `10`

## Complexity Analysis

Let:
- N = Number of elements in the array.
- D = Maximum number of digits in an element.

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(N × D) | Each element's digits are processed once, followed by a minimum-finding traversal. |
| Space | O(N) | A new array stores the digit sums. |

## Key Learnings

- Extracting digits using `% 10`.
- Removing digits using `/ 10`.
- Calculating digit sums using a `while` loop.
- Resetting accumulator variables for each iteration.
- Finding the minimum element using a separate traversal.
- Using arrays to store intermediate results.

## Optimization Learned

The solution can be optimized to O(1) auxiliary space by calculating each digit sum and updating the minimum immediately, without creating `newarr` or using a second loop.

**Note:** This submission uses the original array directly while extracting digits, so it modifies `nums`.

## LeetCode Submission

![Accepted Submission](ss/3300_leetcode.png)
