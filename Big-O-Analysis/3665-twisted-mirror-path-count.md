# 3665. Twisted Mirror Path Count

# Problem Summary:

Given an m x n binary grid, count the number of valid paths from the top-left cell to the bottom-right cell. The robot can move right or down, but entering a mirror cell causes it to change direction. If a reflection sends it outside the grid, that path is invalid. Return the count modulo 10^9 + 7.

# Approach Used:

Use dynamic programming with two states for each cell. f[i][j][0] and f[i][j][1] represent the number of ways to reach cell (i, j) in the two directional states.

For each cell, calculate the number of ways to arrive from the cell above and from the cell to the left. If the preceding cell is empty, either directional state can contribute. If it is a mirror, only the state that is reflected into the current cell contributes.

# Steps:

1. Create a 3D DP array f[m][n][2] to store the two states for every cell.
2. Initialize f[0][0][0] = 1, representing the starting position.
3. Iterate through every cell in row-major order.
4. Calculate the state contributed by the cell above, if one exists. Account for whether that preceding cell is empty or a mirror.
5. Calculate the state contributed by the cell to the left, if one exists, using the same rule.
6. Return the sum of the two states at the bottom-right cell modulo 10^9 + 7.

# Solution:

```
class Solution {
    public int uniquePaths(int[][] grid) {
        final int MOD = 1000000007;                                          // T(n) = O(1), S(n) = O(1)
        final int m = grid.length;                                           // T(n) = O(1), S(n) = O(1)
        final int n = grid[0].length;                                        // T(n) = O(1), S(n) = O(1)
        int[][][] f = new int[m][n][2];                                      // T(n) = O(m * n), S(n) = O(m * n)
        f[0][0][0] = 1;                                                      // T(n) = O(1), S(n) = O(1)

        for(int i = 0; i < m; i++) {                                         // O(m) iterations
            for(int j = 0; j < n; j++) {                                     // O(n) iterations per row
                if(i > 0) {                                                  // T(n) = O(1)
                    if(grid[i - 1][j] == 0) {                                // T(n) = O(1)
                        f[i][j][0] = (f[i - 1][j][0] + f[i - 1][j][1]) % MOD; // T(n) = O(1), S(n) = O(1)
                    }else {
                        f[i][j][0] = f[i - 1][j][1];                         // T(n) = O(1), S(n) = O(1)
                    }
                }

                if(j > 0) {                                                  // T(n) = O(1)
                    if(grid[i][j - 1] == 0) {                                // T(n) = O(1)
                        f[i][j][1] = (f[i][j - 1][0] + f[i][j - 1][1]) % MOD; // T(n) = O(1), S(n) = O(1)
                    }else {
                        f[i][j][1] = f[i][j - 1][0];                         // T(n) = O(1), S(n) = O(1)
                    }
                }
            }
        }
        return (f[m - 1][n - 1][0] + f[m - 1][n - 1][1]) % MOD;              // T(n) = O(1), S(n) = O(1)
    }
}
```

# Time Complexity:
T(m, n) = O(m * n)

# Space Complexity:
S(m, n) = O(m * n)
