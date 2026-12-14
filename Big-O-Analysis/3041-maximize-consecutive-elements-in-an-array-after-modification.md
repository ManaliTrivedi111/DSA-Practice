# 3041. Maximize Consecutive Elements in an Array After Modification

# Problem Summary:

Given an array of positive integers, each element can be increased by at most 1. Return the maximum number of elements that can be selected so that their final values form a consecutive sequence.

# Approach Used:

Sort the array so that we process its elements in increasing order. Use two DP states to track the longest consecutive selection ending at either possible final value of the current element:

- dp0: Longest consecutive selection ending at the current number num, when the current element is not increased.
- dp1: Longest consecutive selection ending at num + 1, when the current element is increased by 1.

For each number, compare it with the previous number:

- num == prev: The current element is a duplicate. It cannot extend dp0, but it can be increased to num + 1 and extend the sequence represented by dp0. Therefore, set dp1 = dp0 + 1.
- num == prev + 1: The current number naturally follows the previous number. Both states can be extended by one.
- num == prev + 2: The current number can extend the sequence represented by the previous dp1 state, because that sequence ends at prev + 1. Set dp0 = dp1 + 1. The current element can also be increased, but that creates a new sequence of length 1, so set dp1 = 1.
- Otherwise: There is a gap, so neither state can be extended. Reset both states to 1.

After each element, update ans with the larger of the two DP states.

# Steps:

1. Initialize ans, dp0, and dp1 to 1. Initialize prev to Integer.MIN_VALUE.
2. Sort the array.
3. For each number, compare it with prev and update dp0 and dp1 according to the four cases.
4. Update ans with the maximum of dp0 and dp1.
5. Set prev to the current number.
6. Return ans.

# Solution:

```
class Solution {
    public int maxSelectedElements(int[] nums) {
        int ans = 1;                                                         // T(n) = O(1), S(n) = O(1)
        int prev = Integer.MIN_VALUE;                                        // T(n) = O(1), S(n) = O(1)
        int dp0 = 1;                                                         // T(n) = O(1), S(n) = O(1)
        int dp1 = 1;                                                         // T(n) = O(1), S(n) = O(1)

        Arrays.sort(nums);                                                   // T(n) = O(n log n), S(n) = O(log n)

                                                                             // O(n) iterations
        for(final int num : nums) {
            if(num == prev) {
                dp1 = dp0 + 1;                                               // T(n) = O(1) per execution
            }else if(num == prev + 1) {
                ++dp0;                                                       // T(n) = O(1) per execution
                ++dp1;                                                       // T(n) = O(1) per execution
            }else if(num == prev + 2) {
                dp0 = dp1 + 1;                                               // T(n) = O(1) per execution
                dp1 = 1;                                                     // T(n) = O(1) per execution    
            }else {
                dp0 = 1;                                                     // T(n) = O(1) per execution
                dp1 = 1;                                                     // T(n) = O(1) per execution
            }
            ans = Math.max(ans, Math.max(dp0, dp1));                         // T(n) = O(1) per execution
            prev = num;                                                      // T(n) = O(1) per execution
        }
        return ans;                                                          // T(n) = O(1) per execution
        
    }
}
```

# Time Complexity:
T(n) = O(n log n)

# Space Complexity:
S(n) = O(log n)

