# 2914. Minimum Number of Changes to Make Binary String Beautiful

# Problem Summary:

Given an even-length binary string, return the minimum number of character changes required so that it can be partitioned into even-length substrings, each containing only identical characters.

# Approach Used:

Every valid partition consists of substrings of even length. Therefore, the boundaries between substrings must occur after even numbers of characters.

This means the string can be considered as fixed adjacent pairs: (0, 1), (2, 3), and so on. Each pair must contain identical characters.

- If both characters in a pair are already equal, no change is needed.
- If they are different, changing either one makes the pair equal, requiring exactly one change.

Thus, count the number of pairs whose characters differ.

# Steps:

1. Initialize moves to 0.
2. Iterate through the string at odd indices (1, 3, 5, ...), comparing each character with the character immediately before it.
3. If the two characters differ, increment moves.
4. Return moves.

# Solution:

```
class Solution {
    public int minChanges(String s) {
        int moves = 0;                                                       // T(n) = O(1), S(n) = O(1)
        final int n = s.length();                                            // T(n) = O(1), S(n) = O(1)

        for(int i = 1; i < n; i += 2) {                                      // O(n/2) iterations = O(n)
            if(s.charAt(i) != s.charAt(i - 1)) {
                moves++;                                                     // T(n) = O(1) per iteration
            }
        }
        return moves;                                                        // T(n) = O(1) per iteration
    }
}
```

# Time Complexity:
T(n) = O(n)

# Space Complexity:
S(n) = O(1)

