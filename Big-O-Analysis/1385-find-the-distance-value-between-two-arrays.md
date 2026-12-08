# 1385. Find the Distance Value Between Two Arrays

# Problem Summary:

Given two integer arrays arr1 and arr2, and an integer d, count the elements in arr1 for which every element in arr2 has an absolute difference greater than d.

# Approach Used:

The solution uses a brute-force approach with two nested loops.

For each element in arr1, it checks every element in arr2. If any element in arr2 has an absolute difference less than or equal to d, the current element in arr1 is not valid, so the inner loop stops early.

If no such element is found, the current element is counted as valid.

# Steps:

1. Initialize count to 0.
2. Traverse each element in arr1.
3. For each element, initialize isValid to true.
4. Traverse arr2 and check whether the absolute difference between the two elements is less than or equal to d.
5. If such an element is found, set isValid to false and stop checking the remaining elements in arr2.
6. If isValid is still true after the inner loop, increment count.
7. Return count.

# Solution:

```
class Solution {
    public int findTheDistanceValue(int[] arr1, int[] arr2, int d) {
        int count = 0;                                                       // T(n, m) = O(1), S(n, m) = O(1)

        for(int num1 : arr1) {                                               // O(n) iterations
            boolean isValid = true;                                          // T(n, m) = O(1), S(n, m) = O(1)

            for(int num2 : arr2) {                                           // O(m) iterations per outer iteration
                if(Math.abs(num1 - num2) <= d) {                             // T(n, m) = O(1) per iteration
                    isValid = false;                                         // T(n, m) = O(1)
                    break;                                                   
                }
            }
            if(isValid) {                                                    // T(n, m) = O(1)
                count++;                                                     // T(n, m) = O(1)
            }
        }
        return count;                                                        // T(n, m) = O(1), S(n, m) = O(1)
    }
}
```

# Time Complexity:
T(n, m) = O(n * m)

# Space Complexity:
S(n, m) = O(1)

