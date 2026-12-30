# 1992. Find All Groups of Farmland

# Problem Summary:

Find the top-left and bottom-right coordinates of every rectangular group of farmland in the given binary matrix.

# Approach Used:

Traverse the matrix row by row. When a farmland cell is found, it is the top-left corner of an unprocessed group. Expand downward along its first column and rightward along its first row to find the bottom-right corner. Record the coordinates and mark every cell in that rectangle as zero so it is not processed again.

# Steps:

1. Traverse every cell of the matrix.
2. When a farmland cell is found, identify its top-left corner.
3. Expand downward and rightward to find the bottom-right corner.
4. Add the coordinates to the result list.
5. Mark all cells of the group as zero.
6. Convert the list to a 2D array and return it.

# Solution:

```
class Solution {
    public int[][] findFarmland(int[][] land) {
        final int m = land.length;                                           // T(m, n) = O(1), S(m, n) = O(1)
        final int n = land[0].length;
        List<int[]> list = new ArrayList<>();                                // S(m, n) = O(m * n) in worst case

        for(int i = 0; i < m; i++) {                                         // O(m) iterations
            for(int j = 0; j < n; j++) {                                     // O(n) iterations per row
                if(land[i][j] == 1) {                                        // T(m, n) = O(1)
                    int r1 = i;                                              // T(m, n) = O(1), S(m, n) = O(1)
                    int c1 = j;
                    int r2 = i;
                    int c2 = j;

                    for(int k = r1; k < m; k++) {                            // Scans the group's height
                        if(land[k][c1] != 1) {                               // T(m, n) = O(1)
                            break;
                        }
                        r2 = k;
                    }

                    for(int k = c1; k < n; k++) {                            // Scans the group's width
                        if(land[r1][k] != 1) {                               // T(m, n) = O(1)
                            break;
                        }
                        c2 = k;
                    }
                    list.add(new int[]{r1, c1, r2, c2});                     // T(m, n) = O(1) amortized

                    for(int k = r1; k <= r2; k++) {                          // O(group height) iterations
                        for(int l = c1; l <= c2; l++) {                      // O(group width) iterations per row
                            land[k][l] = 0;                                  // T(m, n) = O(1)
                        }
                    }
                }
            }
        }
        return list.toArray(new int[list.size()][4]);                        // T(m, n) = O(m * n) worst case
    }
}
```

# Time Complexity:
T(m, n) = O(m * n)

# Space Complexity:
S(m, n) = O(m * n)

