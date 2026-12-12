# 2567. Minimum Score by Changing Two Elements

# Problem Summary:

Given an integer array, the score is the sum of:
- The minimum absolute difference between any two elements at different indices.
- The maximum absolute difference between any two elements at different indices.

Return the minimum possible score after changing exactly two elements.

# Approach Used:

First, sort the array. After sorting, the maximum difference is determined by the smallest and largest elements.

Since we can change two elements, we can make those two elements equal to an existing value. This makes the minimum difference 0. The remaining unchanged elements determine the range, so we want to minimize the difference between the largest and smallest elements among the n - 2 elements we leave unchanged.

In the sorted array, the n - 2 unchanged elements must form one of these three ranges:

1. Keep nums[2] through nums[n - 1] (change the two smallest elements).
2. Keep nums[1] through nums[n - 2] (change the smallest and largest elements).
3. Keep nums[0] through nums[n - 3] (change the two largest elements).

Calculate the range for each possibility and return the minimum.

# Steps:

1. Sort nums in ascending order.
2. Calculate the range after excluding the two smallest elements.
3. Calculate the range after excluding the smallest and largest elements.
4. Calculate the range after excluding the two largest elements.
5. Return the minimum of these three ranges.

# Solution:

```
class Solution {
    public int minimizeSum(int[] nums) {
        Arrays.sort(nums);                                                   // T(n) = O(n log n), S(n) = O(log n)
        final int n = nums.length;                                           // T(n) = O(1), S(n) = O(1)
        return Math.min(Math.min(nums[n - 1] - nums[2],                      // T(n) = O(1)
                                 nums[n - 2] - nums[1]), 
                                 nums[n - 3] - nums[0]);
    }
}
```


# Time Complexity:
T(n) = O(n log n)

# Space Complexity:
S(n) = O(log n)
