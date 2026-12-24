# 3884. First Matching Character From Both Ends

# Problem Summary:

Given a string s, return the smallest index i such that s[i] == s[n - i - 1]. If no such index exists, return -1.

# Approach Used:

Use two pointers, one starting at the beginning of the string and the other at the end.

Convert the string into a character array. Compare the characters at both pointers. If they match, return the left pointer immediately. Otherwise, move both pointers toward the center.

Since the left pointer starts at index 0 and moves forward, the first matching pair gives the smallest valid index.

# Steps:

1. Convert s into a character array.
2. Initialize i = 0 and j = n - 1.
3. Compare str[i] and str[j] while i <= j.
4. If they match, return i.
5. Otherwise, increment i and decrement j.
6. If no matching pair is found, return -1.

# Solution:

```
class Solution {
    public int firstMatchingIndex(String s) {
        char[] str = s.toCharArray();                                        // T(n) = O(n), S(n) = O(n)
        int n = str.length;                                                  // T(n) = O(1), S(n) = O(1)
        int i = 0;                                                           // T(n) = O(1), S(n) = O(1)
        int j = n - 1;                                                       // T(n) = O(1), S(n) = O(1)

        while(i <= j) {                                                      // At most (n + 1) / 2 iterations
            if(str[i] == str[j]) {                                           // T(n) = O(1)
                return i;                                                    // T(n) = O(1)
            }
            i++;                                                             // T(n) = O(1)
            j--;                                                             // T(n) = O(1)
        }
        return -1;                                                           // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(n)

# Space Complexity:
S(n) = O(n)
