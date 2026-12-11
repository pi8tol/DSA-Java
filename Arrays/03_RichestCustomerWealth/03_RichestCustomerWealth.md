# 1672. Richest Customer Wealth

**Difficulty:** Easy  
**Topic:** 2D Arrays  
**Approach:** Nested Loops + Maximum Tracking

## Problem

Given a 2D array `accounts`, calculate the total wealth of each customer and return the maximum wealth.

Each row represents a customer, and each element represents the money they have in a particular bank.

## Approach

Use nested loops to calculate each customer's total wealth.

- The outer loop traverses each customer.
- The inner loop calculates the total money in that customer's bank accounts.
- Use `check` to keep track of the maximum wealth found so far.
- Whenever the current `sum` becomes greater than `check`, update `check`.

## Logic

1. Initialize `sum = 0` and `check = sum`.
2. Traverse each customer using the outer loop.
3. Reset `sum = 0` for every new customer.
4. Use the inner loop to add all bank account balances.
5. Compare `sum` with `check`.
6. If `sum` is greater, update `check`.
7. Return `check` after traversing all customers.

## Java Solution

```java
class Solution {
    public int maximumWealth(int[][] accounts) {
        int sum = 0;
        int check = sum;

        for (int i = 0; i < accounts.length; i++) {
            sum = 0;

            for (int j = 0; j < accounts[i].length; j++) {
                sum += accounts[i][j];

                if (check < sum) {
                    check = sum;
                }
            }
        }

        return check;
    }
}
```

## Example

**Input:**
```java
accounts = [[1,5],[7,3],[3,5]]
```

**Dry Run:**

| Customer | Calculation | Wealth | check |
|---|---|---:|---:|
| 1 | 1 + 5 | 6 | 6 |
| 2 | 7 + 3 | 10 | 10 |
| 3 | 3 + 5 | 8 | 10 |

**Output:** `10`

## Complexity Analysis

**Time Complexity: O(m × n)**

We traverse every element of the 2D array exactly once.

**Space Complexity: O(1)**

We use only two integer variables, `sum` and `check`. No additional array is created.

## Key Learning

- Traversing a 2D array using nested loops.
- Calculating the sum of each row.
- Resetting a variable for every new row.
- Tracking the maximum value using an `if` condition.
- Finding the maximum without sorting or creating an extra array.

## LeetCode Submission Screenshot

![LeetCode Accepted Submission](screenshots/1672(leetcode).png)

