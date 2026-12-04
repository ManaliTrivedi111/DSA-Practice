# 3736. Minimum Moves to Equal Array Elements III

# Problem Summary:

Given an integer array nums, find the minimum number of moves required to make all elements equal. In each move, one element can be increased by 1.

# Approach Used:

Since elements can only be increased, the final value must be at least as large as the maximum element in the array.

To minimize the total number of moves, make every element equal to the maximum element. The number of moves required for each element is maxNum - num.

The solution uses two traversals: the first finds the maximum element, and the second calculates the total number of increments needed.

# Steps:

1. Initialize maxNum to 0 and find the maximum element in the array.
2. Traverse the array again.
3. For each element, add maxNum - num to moves.
4. Return the total number of moves.4

# Solution:

```
class Solution {
    public int minMoves(int[] nums) {
        int maxNum = 0;                                                      // T(n) = O(1), S(n) = O(1)
        int moves = 0;                                                       // T(n) = O(1), S(n) = O(1)

        for(int num : nums) {                                                // O(n) iterations
            maxNum = Math.max(maxNum, num);                                  // T(n) = O(1) per iteration
        }

        for(int num : nums) {                                                // O(n) iterations
            moves += maxNum - num;                                           // T(n) = O(1) per iteration
        }
        return moves;                                                        // T(n) = O(1), S(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(n)

# Space Complexity:
S(n) = O(1)

