# 3983. Subsequence After One Replacement

# Problem Summary:

Determine whether s can become a subsequence of t after replacing at most one character in s.

# Approach Used:

Use two greedy pointers into t. Pointer a tracks matching the processed prefix of s without a replacement, while b tracks matching it with at most one replacement. Both store the next index available in t. For each character, advance the pointers to find a match. The replacement transition can instead consume one character of t at index a, so take the minimum of the two possibilities for b.

# Steps:

1. Convert both strings to character arrays and reject if s is longer than t.
2. Initialize a and b to zero.
3. For each character of s, search from b for a match, then compare this with consuming one character from the no-replacement state.
4. Advance a to the next matching position without using a replacement.
5. If b exceeds the length of t, return false; otherwise return true after processing all characters.

# Solution:

```
class Solution {
    public boolean canMakeSubsequence(String s, String t) {
        char[] s1 = s.toCharArray();                                  // T(n) = O(n), S(n) = O(n)
        char[] s2 = t.toCharArray();                                  // T(m) = O(m), S(m) = O(m)
        final int n = s1.length;                                      // T(n, m) = O(1), S(n, m) = O(1)
        final int m = s2.length;

        if (n > m) {                                                  // T(n, m) = O(1)
            return false;
        }

        int a = 0;                                                    // T(n, m) = O(1), S(n, m) = O(1)
        int b = 0;

        for(int i = 0; i < n; i++) {                                  // O(n) iterations
            while(b < m && s2[b] != s1[i]) {                          // O(m) iterations across all calls
                b++;                                                  // T(n, m) = O(1)
            }

            b = Math.min(a + 1, b + 1);                               // T(n, m) = O(1)

            while(a < m && s2[a] != s1[i]) {                          // O(m) iterations across all calls
                a++;                                                  // T(n, m) = O(1)
            }

            a++;                                                      // T(n, m) = O(1)

            if(b > m) {                                               // T(n, m) = O(1)
                return false;
            }
        }
        return true;                                                  // T(n, m) = O(1)
    }
}
```

# Time Complexity:
T(n, m) = O(n + m)

# Space Complexity:
S(n, m) = O(n + m)
