# 3505. Minimum Operations to Make Elements Within K Subarrays Equal

# Problem Summary:

Given an integer array nums and two integers x and k, find the minimum number of operations needed to make at least k non-overlapping subarrays of length exactly x contain equal elements. In each operation, one element can be increased or decreased by 1.

# Approach Used:

The solution uses a Fenwick Tree (Binary Indexed Tree) to calculate the minimum cost of making each window of size x equal, followed by dynamic programming to select k non-overlapping windows with the minimum total cost.

Coordinate compression maps each distinct array value to a rank. Two Fenwick Trees maintain the count and sum of values in the current sliding window. These trees are used to find the median and calculate the minimum cost of making all elements in the window equal.

The dynamic programming step considers two choices at each position: skip the current element or take the window of size x ending at that position.

# Steps:

1. Clone and sort nums, then remove duplicates to create the compressed sorted array vals.
2. Use binary search to map each element in nums to its compressed rank.
3. Initialize two Fenwick Trees to maintain the count and sum of elements in the current window.
4. Slide a window of size x across nums, updating both Fenwick Trees as elements enter and leave.
5. For each complete window, find its median using Fenwick Tree binary lifting and calculate the cost of making all elements equal to the median.
6. Use dynamic programming to select k non-overlapping windows with the minimum total cost.
7. Return the minimum total cost.

# Solution:

```
class Solution {
    int size;
    long[] cntTree;
    long[] sumTree;

    public long minOperations(int[] nums, int x, int k) {
        int n = nums.length;                                                  // T(n) = O(1), S(n) = O(1)
        int[] sorted = nums.clone();                                          // T(n) = O(n), S(n) = O(n)
        Arrays.sort(sorted);                                                  // T(n) = O(n log n), S(n) = O(1) auxiliary
        int m = 0;                                                            // T(n) = O(1), S(n) = O(1)

        for(int i = 0; i < n; i++) {                                          // O(n) iterations
            if(m == 0 || sorted[m - 1] != sorted[i]) {                        // T(n) = O(1) per iteration
                sorted[m++] = sorted[i];                                      // T(n) = O(1) per iteration
            }
        }
        int[] vals = Arrays.copyOf(sorted, m);                                // T(n) = O(m), S(n) = O(m)
        int[] rank = new int[n];                                              // T(n) = O(n), S(n) = O(n)

        for(int i = 0; i < n; i++) {                                          // O(n) iterations
            rank[i] = Arrays.binarySearch(vals, nums[i]) + 1;                 // T(n) = O(log m) per iteration
        }

        size = m;                                                             // T(n) = O(1), S(n) = O(1)
        cntTree = new long[m + 1];                                            // T(n) = O(m), S(n) = O(m)
        sumTree = new long[m + 1];                                            // T(n) = O(m), S(n) = O(m)
        int windows = n - x + 1;                                              // T(n) = O(1), S(n) = O(1)
        long[] cost = new long[windows];                                      // T(n) = O(n), S(n) = O(n)
        int half = (x + 1) / 2;                                               // T(n) = O(1), S(n) = O(1)
        long total = 0;                                                       // T(n) = O(1), S(n) = O(1)

        for(int i = 0; i < n; i++) {                                          // O(n) iterations
            add(rank[i], 1, nums[i]);                                         // T(n) = O(log m) per iteration
            total += nums[i];                                                 // T(n) = O(1) per iteration

            if(i >= x) {
                add(rank[i - x], -1, -nums[i - x]);                           // T(n) = O(log m) per iteration
                total -= nums[i - x];                                         // T(n) = O(1) per iteration
            }

            if(i >= x - 1) {
                int pos = 0;                                                  // T(n) = O(1), S(n) = O(1)
                long cntBelow = 0;                                            // T(n) = O(1), S(n) = O(1)
                long sumBelow = 0;                                            // T(n) = O(1), S(n) = O(1)
                int step = Integer.highestOneBit(m);                          // T(n) = O(1), S(n) = O(1)

                while(step > 0) {                                             // O(log m) iterations
                    int nxt = pos + step;                                     // T(n) = O(1) per iteration

                    if(nxt <= m && cntBelow + cntTree[nxt] < half) {          // T(n) = O(1) per iteration
                        pos = nxt;                                            // T(n) = O(1) per iteration
                        cntBelow += cntTree[nxt];                             // T(n) = O(1) per iteration
                        sumBelow += sumTree[nxt];                             // T(n) = O(1) per iteration
                    }
                    step >>= 1;                                               // T(n) = O(1) per iteration
                }
                long med = vals[pos];                                         // T(n) = O(1), S(n) = O(1)
                long leftCnt = half;                                          // T(n) = O(1), S(n) = O(1)
                long leftSum = sumBelow + (half - cntBelow) * med;            // T(n) = O(1), S(n) = O(1)
                long rightCnt = x - leftCnt;                                  // T(n) = O(1), S(n) = O(1)
                long rightSum = total - leftSum;                              // T(n) = O(1), S(n) = O(1)
                cost[i - x + 1] = med * leftCnt - leftSum 
                                      + rightSum - med * rightCnt;            // T(n) = O(1), S(n) = O(1)
            }
        }

        long inf = Long.MAX_VALUE / 4;                                        // T(n) = O(1), S(n) = O(1)
        long[] prev = new long[n + 1];                                        // T(n) = O(n), S(n) = O(n)
        long[] cur = new long[n + 1];                                         // T(n) = O(n), S(n) = O(n)

        for(int j = 1; j <= k; j++) {                                         // O(k) iterations
            Arrays.fill(cur, 0, n + 1, inf);                                  // T(n) = O(n) per iteration

            for(int i = j * x; i <= n; i++) {                                 // O(n) iterations per outer iteration
                long take = (j == 1 ? 0 : prev[i - x]) + cost[i - x];         // T(n) = O(1) per iteration
                cur[i] = Math.min(cur[i - 1], take);                          // T(n) = O(1) per iteration
            }

            long[] tmp = prev;                                                // T(n) = O(1), S(n) = O(1)
            prev = cur;                                                       // T(n) = O(1), S(n) = O(1)
            cur = tmp;                                                        // T(n) = O(1), S(n) = O(1)
        }
        return prev[n];                                                       // T(n) = O(1), S(n) = O(1)
    }

    void add(int i, int c, long v) {
        for(; i <= size; i += i & -i) {                                       // O(log m) iterations
            cntTree[i] += c;                                                  // T(n) = O(1) per iteration
            sumTree[i] += v;                                                  // T(n) = O(1) per iteration
        }
    }
}
```

# Time Complexity:
T(n, k) = O(n log n + k * n)

# Space Complexity:
S(n) = O(n)
