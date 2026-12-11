k# Problem 01: Find the Largest Element

## Problem Statement

Given an array of integers, find the largest element.

## Example

**Input:** `[3, 8, 2, 10, 5]`

**Output:** `10`

## Approach

Use a single traversal. Initialize the largest variable with the first element and compare it with every remaining element.

## Logic

1. Initialize `bada` with the first element.
2. Traverse the array from index 1.
3. Compare each element with `bada`.
4. Update `bada` if a larger element is found.
5. Return `bada`.

## Java Solution

```java
class LargestElement {
    public static int findLargest(int[] nums) {
        int bada = nums[0];

        for (int i = 1; i < nums.length; i++) {
            if (nums[i] > bada) {
                bada = nums[i];
            }
        }

        return bada;
    }

    public static void main(String[] args) {
        int[] nums = {3, 8, 2, 10, 5};
        System.out.println(findLargest(nums));
    }
}
```

## Time Complexity

**O(n)** — We traverse the array once.

## Space Complexity

**O(1)** — We use one extra variable.

## Key Learning

Finding the maximum element using a single traversal.

