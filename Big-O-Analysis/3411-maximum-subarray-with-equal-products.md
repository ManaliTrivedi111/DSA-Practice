# 3411. Maximum Subarray With Equal Products

# Problem Summary:

Find the length of the longest subarray whose product equals the product of its GCD and LCM.

# Approach Used:

Fix the starting index i and extend the subarray one element at a time using j.

Maintain three values for the current subarray:

- prodVal: product of all elements.
- gcdVal: GCD of all elements.
- lcmVal: LCM of all elements.

When a new element is included, update these three values incrementally.

For positive integers, prodVal is always greater than or equal to gcdVal * lcmVal. Once prodVal becomes strictly greater, extending the subarray cannot make the equality true again, so the inner loop can stop.

Whenever the two values are equal, update the maximum length.

# Steps:

1. Iterate through each index i as the starting point of a subarray.
2. Initialize the product, GCD, and LCM to nums[i].
3. Extend the subarray from i + 1 using j, updating the product, GCD, and LCM.
4. If prodVal > gcdVal * lcmVal, stop extending this subarray.
5. If both values are equal, update the maximum length.
6. Return the maximum length found.

# Solution:

```
class Solution {
    public int maxLength(int[] nums) {
        int res = 0;                                                         // T(n) = O(1), S(n) = O(1)

        for(int i = 0; i < nums.length; i++) {                               // O(n) iterations
            long prodVal = nums[i];                                          // T(n) = O(1), S(n) = O(1)
            long gcdVal = nums[i];                                           // T(n) = O(1), S(n) = O(1)
            long lcmVal = nums[i];                                           // T(n) = O(1), S(n) = O(1)

            for(int j = i + 1; j < nums.length; j++) {                       // O(n) iterations per starting index in the worst case
                prodVal = prodVal * nums[j];                                 // T(n) = O(1)
                gcdVal = gcd(gcdVal, nums[j]);                               // T(n) = O(log A), where A = maximum element
                lcmVal = (lcmVal * nums[j]) / gcd(lcmVal, nums[j]);          // T(n) = O(log A), where A = maximum element

                if(prodVal > gcdVal * lcmVal) {
                    break;
                }
                if(prodVal == gcdVal * lcmVal) { 
                    res = Math.max(res, j - i + 1);                          // T(n) = O(1)
                }
            }
        }
        return res;                                                          // T(n) = O(1)
    }

    private long gcd(long a, long b) {
        while (b != 0) {                                                     // O(log A) iterations, where A = maximum element
            long temp = b;                                                   // T(n) = O(1)
            b = a % b;                                                       // T(n) = O(1)
            a = temp;                                                        // T(n) = O(1)
        }
        return a;                                                            // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n, A) = O(n² log A), where n = length of nums, and A = maximum element in nums

# Space Complexity:
S(n) = O(1)


