# 453. Minimum Moves to Equal Array Elements

# Problem Summary:

Given an integer array nums, find the minimum number of moves required to make all elements equal. In each move, increment exactly n - 1 elements by 1, where n is the array length.

# Approach Used:

Instead of incrementing n - 1 elements, consider each move as decrementing the remaining element by 1. This does not change the difference between any pair of elements.

To make all elements equal with the fewest moves, reduce every element to the minimum value in the array. The required number of moves is therefore the sum of the differences between each element and the minimum value: sum(nums) - (minNum * n)

# Steps:

1. Find the minimum element and calculate the sum of all elements in a single traversal.
2. Calculate the difference between the total sum and minNum * n.
3. Return this difference as the minimum number of moves.

# Solution:

```
class Solution {
    public int minMoves(int[] nums) {
        final int n = nums.length;                                           // T(n) = O(1), S(n) = O(1)
        int minNum = Integer.MAX_VALUE;                                      // T(n) = O(1), S(n) = O(1)
        int sum = 0;                                                         // T(n) = O(1), S(n) = O(1)

        for(int num : nums) {                                                // T(n) = O(n)
            minNum = Math.min(minNum, num);                                  // T(n) = O(1) per iteration
            sum += num;                                                      // T(n) = O(1) per iteration
        }

        return sum - (minNum * n);                                           // T(n) = O(1), S(n) = O(1)
    }
}
``` 

# Time Complexity:
T(n) = O(n)

# Space Complexity:
S(n) = O(1)

