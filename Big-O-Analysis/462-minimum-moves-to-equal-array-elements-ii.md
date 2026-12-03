# 462. Minimum Moves to Equal Array Elements II

# Problem Summary:

Given an integer array nums, find the minimum number of moves required to make all elements equal. In each move, one element can be incremented or decremented by 1.

# Approach Used:

Sort the array. The minimum total number of moves is achieved by making every element equal to the median.

After sorting, use two pointers: one at the beginning and one at the end. Pair the smallest element with the largest, and add their difference to count. Continue moving both pointers toward the centre.

Each pair contributes the same total distance to the median, so summing these differences gives the minimum number of moves. If the array has an odd length, the middle element requires no moves.

# Steps:

1. Sort the array in ascending order.
2. Initialize two pointers, i at the first index and j at the last index.
3. While i < j, add nums[j] - nums[i] to count.
4. Move i one position forward and j one position backward.
5. Return count.

# Solution:

```
class Solution {
    public int minMoves2(int[] nums) {
        Arrays.sort(nums);                                                   // T(n) = O(n log n)
        int i = 0;                                                           // T(n) = O(1), S(n) = O(1)
        int j = nums.length - 1;                                             // T(n) = O(1), S(n) = O(1)
        int count = 0;                                                       // T(n) = O(1), S(n) = O(1)

        while(i < j){                                                        // O(n) iterations
            count += nums[j] - nums[i];                                      // T(n) = O(1), S(n) = O(1)
            i++;                                                             // T(n) = O(1), S(n) = O(1)
            j--;                                                             // T(n) = O(1), S(n) = O(1)
        }
        return count;                                                        // T(n) = O(1), S(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(n log n)

# Space Complexity:
S(n) = O(log n)
