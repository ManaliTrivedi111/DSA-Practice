# 3738. Longest Non-Decreasing Subarray After Replacing at Most One Element

# Problem Summary:

Find the longest non-decreasing subarray that can be obtained by replacing at most one element.

# Approach Used:

Use two arrays. prefix[i] stores the length of the non-decreasing subarray ending at index i, while suffix[i] stores the length of the non-decreasing subarray starting at index i.

For each index i, consider replacing nums[i]. The replacement can extend the left subarray, extend the right subarray, or join both sides if nums[i - 1] <= nums[i + 1].

# Steps:

1. Build the prefix array from left to right.
2. Build the suffix array from right to left.
3. For each index, consider extending the left or right non-decreasing subarray by one element.
4. If the neighboring elements satisfy the required ordering, join both sides using the replacement.
5. Return the maximum length found.

# Solution:

```
class Solution {
    public int longestSubarray(int[] nums) {
        final int n = nums.length;                                           // T(n) = O(1), S(n) = O(1)
        int[] prefix = new int[n];                                           // T(n) = O(n), S(n) = O(n)
        int[] suffix = new int[n];                                           // T(n) = O(n), S(n) = O(n)
        prefix[0] = 1;                                                       // T(n) = O(1)
        suffix[n - 1] = 1;

        for(int i = 1; i < n; i++) {                                         // n - 1 iterations
            if(nums[i] >= nums[i - 1]) {                                     // T(n) = O(1) per iteration
                prefix[i] = prefix[i - 1] + 1;
            }else{
                prefix[i] = 1;
            }
        }

        for(int i = n - 2; i >= 0; i--) {                                    // n - 1 iterations
            if(nums[i] <= nums[i + 1]) {                                     // T(n) = O(1) per iteration
                suffix[i] = suffix[i + 1] + 1;
            }else{
                suffix[i] = 1;
            }
        }

        int res = 1;                                                         // T(n) = O(1), S(n) = O(1)

        for(int i = 0; i < n; i++) {                                         // O(n) iterations
            if(i > 0) {                                                      // T(n) = O(1) per iteration
                res = Math.max(res, prefix[i - 1] + 1);
            }
            if(i < n - 1) {
                res = Math.max(res, suffix[i + 1] + 1);                      // T(n) = O(1) per iteration

            }
            if(i > 0 && i < n - 1 && nums[i - 1] <= nums[i + 1]) {           // T(n) = O(1) per iteration
                res = Math.max(res, prefix[i - 1] + 1 + suffix[i + 1]);
            }
        }
        return res;                                                          // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(n)

# Space Complexity:
S(n) = O(n)

