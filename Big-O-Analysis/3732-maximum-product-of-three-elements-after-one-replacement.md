# 3732. Maximum Product of Three Elements After One Replacement

# Problem Summary:

Replace exactly one element with an integer in the allowed range and find the maximum possible product of three elements at distinct indices.

# Approach Used:

Choose the replacement value as either 100000 or -100000 to maximize the product for a chosen pair. Therefore, maximize the absolute product of two original elements and multiply it by 100000. The pair with the largest absolute product must be one of the two smallest elements, the two largest elements, or the smallest and largest elements.

Track the two smallest and two largest values in a single traversal, then compare these three candidate products.

# Steps:

1. Initialize variables for the two smallest and two largest elements.
2. Traverse the array and update the extremes.
3. Calculate the absolute products of the three candidate pairs, each multiplied by 100000.
4. Return the largest candidate.

# Solution:

```
class Solution {
    public long maxProduct(int[] nums) {
        int min1 = Integer.MAX_VALUE;                                        // T(n) = O(1), S(n) = O(1)
        int min2 = Integer.MAX_VALUE;                                        // T(n) = O(1), S(n) = O(1)
        int max1 = Integer.MIN_VALUE;                                        // T(n) = O(1), S(n) = O(1)
        int max2 = Integer.MIN_VALUE;                                        // T(n) = O(1), S(n) = O(1)

        for(int num : nums) {                                                // O(n) iterations
            if(num < min1) {                                                 
                min2 = min1;                                                 // T(n) = O(1) per execution
                min1 = num;                                                  // T(n) = O(1) per execution
            }else if(num < min2) {
                min2 = num;                                                  // T(n) = O(1) per execution
            }
            if(num > max1) {
                max2 = max1;                                                 // T(n) = O(1) per execution
                max1 = num;                                                  // T(n) = O(1) per execution
            }else if(num > max2) {
                max2 = num;                                                  // T(n) = O(1) per execution
            }
        }
        long op1 = Math.abs(1L * min1 * min2 * 100000);                      // T(n) = O(1), S(n) = O(1)
        long op2 = Math.abs(1L * max1 * max2 * 100000);                      // T(n) = O(1)
        long op3 = Math.abs(1L * min1 * max1 * 100000);                      // T(n) = O(1)
        long maxProduct = Math.max(op1, Math.max(op2, op3));                 // T(n) = O(1)
        return maxProduct;                                                   // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(n)

# Space Complexity:
S(n) = O(1)

