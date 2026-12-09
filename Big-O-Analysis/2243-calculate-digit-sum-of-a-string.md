# 2243. Calculate Digit Sum of a String

# Problem Summary:

Given a string s consisting of digits and an integer k, repeatedly divide s into consecutive groups of at most k characters and replace each group with the sum of its digits. Merge the resulting sums into a new string and repeat while the length of s is greater than k. Return the final string.

# Approach Used:

The solution simulates the required process using a StringBuilder.

While the length of s is greater than k, it processes s in groups of k characters. For each group, it calculates the sum of its digits and appends that sum to the StringBuilder.

After processing all groups in a round, the StringBuilder is converted into a string and assigned back to s. The process continues until the length of s is at most k.

# Steps:

1. Continue the process while the length of s is greater than k.
2. Create a StringBuilder to store the results of the current round.
3. Traverse s in steps of k to identify each group.
4. For each group, calculate the sum of its digits.
5. Append the group sum to the StringBuilder.
6. Convert the StringBuilder into a string and update s.
7. Return s when its length is no greater than k.

# Solution:

```
class Solution {
    public String digitSum(String s, int k) {

        while(s.length() > k) {                                               // O(log n) rounds
            StringBuilder sb = new StringBuilder();                           // T(n) = O(1) per iteration, S(n) = O(n) at most

            for(int i = 0; i < s.length(); i += k) {                          // O(n / k) iterations per round
                int sum = 0;                                                  // T(n) = O(1) per iteration, S(n) = O(1)

                for(int j = i; j < s.length() && j < i + k; j++) {            // O(k) iterations per group
                    sum += s.charAt(j) - '0';                                 // T(n) = O(1) per iteration
                }
                sb.append(sum);                                               // T(n) = O(log k) per group
            }
            s = sb.toString();                                                // T(n) = O(L), S(n) = O(L), where L is the current string length
        }
        return s;                                                             // T(n) = O(1), S(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(n log n)

# Space Complexity:
S(n) = O(n)
