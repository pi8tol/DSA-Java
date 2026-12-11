# 1672. Richest Customer Wealth

**Difficulty:** Easy  
**Topic:** 2D Arrays  
**Approach:** Nested Loops

## Problem

Given a 2D array `accounts`, calculate the total wealth of each customer and return the maximum wealth.

Each row represents a customer, and each element represents the money they have in a particular bank.

## Approach

Use nested loops to calculate the total wealth of every customer.

- The outer loop traverses each customer.
- The inner loop calculates that customer's total wealth.
- After calculating the total, compare it with the maximum wealth found so far.
- Return the maximum wealth.

## Logic

1. Initialize `maxWealth = 0`.
2. Traverse each row of the 2D array.
3. Initialize `currentWealth = 0` for each customer.
4. Add all bank account balances in that row.
5. Compare `currentWealth` with `maxWealth` using `Math.max()`.
6. Return `maxWealth`.

## Java Solution

```java
class Solution {
    public int maximumWealth(int[][] accounts) {
        int maxWealth = 0;

        for (int i = 0; i < accounts.length; i++) {
            int currentWealth = 0;

            for (int j = 0; j < accounts[i].length; j++) {
                currentWealth += accounts[i][j];
            }

            maxWealth = Math.max(maxWealth, currentWealth);
        }

        return maxWealth;
    }
}
```

## Example

**Input:**
```java
accounts = [[1,2,3],[3,2,1]]
```

**Calculation:**
- Customer 1: `1 + 2 + 3 = 6`
- Customer 2: `3 + 2 + 1 = 6`

**Output:** `6`

## Complexity Analysis

**Time Complexity: O(m × n)**

We visit every element of the 2D array exactly once.

**Space Complexity: O(1)**

We use only two variables and do not create an additional array.

## Key Learning

- Traversing a 2D array using nested loops.
- Calculating the sum of each row.
- Finding the maximum value among multiple sums.
- Using `Math.max()` to simplify maximum comparisons.

## LeetCode Submission Screenshot

![LeetCode Accepted Submission](screenshots/1672(leetcode).png)

