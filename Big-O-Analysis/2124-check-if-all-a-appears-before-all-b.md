# 2124. Check if All A's Appears Before All B's

# Problem Summary:

Given a string containing only 'a' and 'b', return true if every 'a' appears before every 'b'. Otherwise, return false.

# Approach Used:

Convert the string into a character array for direct character access.

Then, iterate through the array and check each character against the one immediately before it.

If an 'a' appears immediately after a 'b', the required order has been violated. Return false.

If the loop completes without finding this pattern, all 'a' characters appear before all 'b' characters, so return true.

# Steps:

1. Convert the string into a character array.
2. Store the array length in n.
3. Iterate from index 1 to n - 1.
4. If the current character is 'a' and the previous character is 'b', return false.
5. If no such pair is found, return true.

# Solution:

```
class Solution {
    public boolean checkString(String s) {
        char[] str = s.toCharArray();                                        // T(n) = O(n), S(n) = O(n)
        final int n = str.length;                                            // T(n) = O(1), S(n) = O(1)

        // O(n) iterations
        for(int i = 1; i < n; i++) {
            if(str[i] == 'a' && str[i - 1] == 'b') {
                return false;                                                // T(n) = O(1) per iteration
            }
        }
        return true;                                                         // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(n)

# Space Complexity:
S(n) = O(n)
