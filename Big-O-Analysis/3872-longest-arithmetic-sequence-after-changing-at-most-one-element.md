# 3872. Longest Arithmetic Sequence After Changing At Most One Element

# Problem Summary:

Find the maximum length of an arithmetic subarray after replacing at most one element in the array.

# Approach Used:

First, build diff, where diff[i] stores the difference between nums[i] and nums[i - 1].

Then build two arrays:
- left[i] stores the length of the longest arithmetic subarray ending at index i.
- right[i] stores the length of the longest arithmetic subarray starting at index i.

For each index, consider keeping the existing left or right arithmetic subarray, extending either side by replacing the current element, or joining both sides. To join both sides, the replacement value must be the midpoint of its neighbors, so their difference must be even. The adjacent differences on both sides must also match this new common difference.

# Steps:

1. Build the difference array.
2. Fill left by scanning from left to right.
3. Fill right by scanning from right to left.
4. For every index, update the answer using the left and right arithmetic lengths.
5. Consider replacing the current element to extend either side or connect both sides when the neighboring values have an integer midpoint.
6. Return the maximum length.

# Solution:

```
class Solution {
    public int longestArithmetic(int[] nums) {
        final int n = nums.length;                                           // T(n) = O(1), S(n) = O(1)

        int[] diff = new int[n];                                             // T(n) = O(n), S(n) = O(n)

        for(int i = 1; i < n; i++) {                                         // n - 1 iterations
            diff[i] = nums[i] - nums[i - 1];                                 // T(n) = O(1)
        }

        int[] left = new int[n];                                             // T(n) = O(n), S(n) = O(n)
        int[] right = new int[n];                                            // T(n) = O(n), S(n) = O(n)

        Arrays.fill(left, 2);                                                // T(n) = O(n)
        Arrays.fill(right, 2);                                               // T(n) = O(n)

        left[0] = 1;                                                         // T(n) = O(1)
        right[n - 1] = 1;

        for(int i = 2; i < n; i++) {                                         // O(n) iterations
            if(diff[i] == diff[i - 1]) {                                     // T(n) = O(1) per iteration
                left[i] = left[i - 1] + 1;
            }
        }

        for(int i = n - 3; i >= 0; i--) {                                    // O(n) iterations
            if(diff[i + 1] == diff[i + 2]) {                                 // T(n) = O(1) per iteration
                right[i] = right[i + 1] + 1;
            }
        }
        int ans = 3;                                                         // T(n) = O(1), S(n) = O(1)

        for(int i = 0; i < n; i++) {                                         // O(n) iterations
            ans = Math.max(ans, Math.max(left[i], right[i]));                // T(n) = O(1) per iteration

            if(i > 0) {                                                      // T(n) = O(1)
                ans = Math.max(ans, left[i - 1] + 1);                        // T(n) = O(1)
            }

            if(i + 1 < n) {                                                  // T(n) = O(1)
                ans = Math.max(ans, right[i + 1] + 1);                       // T(n) = O(1)
            }

            if(i > 0 && i < n - 1) {
                int df = nums[i + 1] - nums[i - 1];                          // T(n) = O(1)

                if(df % 2 == 0) {                                            // T(n) = O(1)
                    df /= 2;                                                 // T(n) = O(1)
                    int len = 3;                                             // T(n) = O(1)

                    if(i > 1 && df == diff[i - 1]) {                         // T(n) = O(1)
                        len += left[i - 1] - 1;                              // T(n) = O(1)
                    }

                    if(i < n - 2 && df == diff[i + 2]) {                     // T(n) = O(1)
                        len += right[i + 1] - 1;                             // T(n) = O(1)
                    }
                    ans = Math.max(ans, len);                                // T(n) = O(1)
                }
            }
        }
        return ans;                                                          // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(n)

# Space Complexity:
S(n) = O(n)

