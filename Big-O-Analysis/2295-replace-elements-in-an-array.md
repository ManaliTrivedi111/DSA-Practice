# 2295. Replace Elements in an Array

# Problem Summary:

Replace the given existing values in nums with new values according to operations and return the updated array.

# Approach Used:

Use a HashMap to store each element and its index. This lets us locate and replace elements without searching the array for every operation.

# Steps:

1. Store each element and its index in the HashMap.
2. Remove the old value from the map and retrieve its index.
3. Replace the element at that index in nums.
4. Store the new value with the same index.
5. Return the modified array.

# Solution:

```
class Solution {
    public int[] arrayChange(int[] nums, int[][] operations) {
        final int n = nums.length;                                           // T(n) = O(1), S(n) = O(1)
        Map<Integer, Integer> map = new HashMap<>();                         // T(n) = O(1), S(n) = O(n) overall

        for(int i = 0; i < n; i++) {                                         // O(n) iterations
            map.put(nums[i], i);                                             // T(n) = O(1) expected
        }

        for(int[] op : operations) {                                         // O(m) iterations
            int idx = map.remove(op[0]);                                     // T(n) = O(1) expected
            nums[idx] = op[1];                                               // T(n) = O(1)
            map.put(op[1], idx);                                             // T(n) = O(1) expected
        }
        return nums;                                                         // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n, m) = O(n + m)

# Space Complexity:
S(n, m) = O(n)
