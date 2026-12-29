# 1844. Replace All Digits with Characters

# Problem Summary:

Replace every digit at an odd index with the character obtained by shifting the preceding lowercase letter by that digit's value.

# Approach Used:

Convert the string into a character array. Visit only odd indices and use character arithmetic to calculate the shifted letter. Subtracting '0' from a digit character converts it into its numerical value. Finally, construct the resulting string from the modified array.

# Steps:

1. Convert the input string to a character array.
2. Traverse the odd indices, starting from index 1.
3. Convert each digit character to its integer value and add it to the preceding character.
4. Construct and return the resulting string.

# Solution:

```
class Solution {
    public String replaceDigits(String s) {
        char[] str = s.toCharArray();                                        // T(n) = O(n), S(n) = O(n)
        final int n = str.length;                                            // T(n) = O(1), S(n) = O(1)

        for(int i = 1; i < n; i += 2) {                                      // At most n/2 iterations
            str[i] = (char)(str[i - 1] + str[i] - '0');                      // T(n) = O(1)
        }
        return new String(str);                                              // T(n) = O(n), S(n) = O(n)
    }
}
```

# Time Complexity:
T(n) = O(n)

# Space Complexity:
S(n) = O(n)

