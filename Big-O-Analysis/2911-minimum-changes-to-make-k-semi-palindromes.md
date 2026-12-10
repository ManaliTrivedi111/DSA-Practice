# 2911. Minimum Changes to Make K Semi-palindromes

# Problem Summary:

Given a string s and an integer k, partition s into exactly k substrings, each of length at least 2. Find the minimum number of character changes needed to make every substring a semi-palindrome.

# Approach Used:

The solution combines precomputation with memoized recursion (top-down dynamic programming).

First, it precomputes the proper divisors of every possible substring length. For each substring, segmentCost checks every valid divisor and counts the mismatched character pairs in the groups formed by that divisor. The minimum mismatch count is the cost of making that substring a semi-palindrome.

These costs are stored in a 2D array so they can be reused during partitioning.

The solve method uses memoization to find the minimum cost of dividing the remaining suffix into the required number of substrings. Each choice determines the end of the next substring, while the remaining suffix is handled recursively.

# Steps:

1. Convert s into a character array and precompute all proper divisors for lengths from 2 to n.
2. Create a 2D cost array to store the minimum changes needed for every substring.
3. For each substring, call segmentCost to check its valid divisors and count mismatched mirrored characters in each group.
4. Store the minimum mismatch count for each substring in the cost array.
5. Initialize the memoization array with -1 to indicate states that have not yet been calculated.
6. Call solve(k, 0, n, cost, memo) to find the minimum cost of partitioning the entire string into k valid substrings.
7. In solve, try each valid ending position for the next substring and combine its cost with the minimum cost of partitioning the remaining suffix.
8. Return the minimum total number of changes.

# Solution:

```
class Solution {

    private int segmentCost(char[] s, int l, int m, List<Integer>[] factors) {
        int best = m;                                                         // T(n) = O(1), S(n) = O(1)

        for(int d : factors[m]) {                                             // O(τ(m)) iterations, where τ(m) is the number of divisors of m
            int groups = m / d;                                               // T(n) = O(1), S(n) = O(1)
            int changes = 0;                                                  // T(n) = O(1), S(n) = O(1)

            for(int offset = 0; offset < d; offset++) {                       // O(d) iterations
                for(int t = 0; t < groups / 2; t++) {                         // O(m / d) iterations per offset
                    if(s[l + offset + t * d] != s[l + offset + (groups - 1 - t) * d]) {
                        changes++;                                            // T(n) = O(1)
                    }
                }
            }
            best = Math.min(best, changes);                                   // T(n) = O(1)
        }
        return best;                                                          // T(n) = O(1), S(n) = O(1)
    }

    private int solve(int seg, int start, int n, int[][] cost, int[][] memo) {
        if(seg == 1) {                                                        // T(n) = O(1)
            return cost[start][n - 1];                                        // T(n) = O(1)
        }
        if(memo[seg][start] != -1) {                                          // T(n) = O(1)
            return memo[seg][start];                                          // T(n) = O(1)
        }

        int best = n;                                                         // T(n) = O(1), S(n) = O(1)
        int limit = n - 1 - 2 * (seg - 1);                                    // T(n) = O(1), S(n) = O(1)

        for(int e = start + 1; e <= limit; e++) {                             // O(n) iterations per state
            best = Math.min(best, cost[start][e] + solve(seg - 1, e + 1, n, cost, memo)); // T(n) = O(1) plus recursive call
        }

        memo[seg][start] = best;                                              // T(n) = O(1)
        return best;                                                          // T(n) = O(1)
    }

    public int minimumChanges(String s, int k) {
        final int n = s.length();                                             // T(n) = O(1), S(n) = O(1)
        char[] ch = s.toCharArray();                                          // T(n) = O(n), S(n) = O(n)
        List<Integer>[] factors = new ArrayList[n + 1];                       // T(n) = O(n), S(n) = O(n)
        Arrays.setAll(factors, x -> new ArrayList<>());                       // T(n) = O(n), S(n) = O(n)

        for(int d = 1; d <= n / 2; d++) {                                     // O(n) iterations
            for(int m = d * 2; m <= n; m += d) {                              // O(n / d) iterations per d
                factors[m].add(d);                                            // Amortized T(n) = O(1) per insertion
            }
        }

        int[][] cost = new int[n][n];                                         // T(n) = O(n²), S(n) = O(n²)

        for(int l = 0; l + 1 < n; l++) {                                      // O(n) iterations
            for(int r = l + 1; r < n; r++) {                                  // O(n) iterations per l
                cost[l][r] = segmentCost(ch, l, r - l + 1, factors);          // O(m * τ(m)) for substring length m
            }
        }

        int[][] memo = new int[k + 1][n];                                     // T(n) = O(kn), S(n) = O(kn)

        for(int seg = 0; seg <= k; seg++) {                                   // O(k) iterations
            Arrays.fill(memo[seg], -1);                                       // T(n) = O(n) per iteration
        }

        return solve(k, 0, n, cost, memo);                                    // T(n, k) = O(kn²) across memoized states
    }
}
```

# Time Complexity:
T(n, k) = O(n³√n + k * n²)

# Space Complexity:
S(n, k) = O(n² + k * n)

