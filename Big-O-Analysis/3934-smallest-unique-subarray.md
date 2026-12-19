# 3934. Smallest Unique Subarray

# Problem Summary:

Find the minimum length of a subarray that occurs exactly once in nums.

# Approach Used:

Use rolling hash and binary search on the subarray length.

- Build prefix hashes (h) and powers of the base (p) so that the hash of any subarray can be calculated in O(1).
- Binary search for the smallest length that has at least one subarray whose hash occurs exactly once.
- For each candidate length, use a HashMap to count how many times each subarray hash occurs.
- If any hash has a frequency of 1, a unique subarray of that length exists.

The check is monotonic: if a unique subarray of a given length exists, it can be extended by one element on a side where an element is available. The extended subarray must also be unique, because an identical longer subarray would imply another occurrence of the original shorter subarray.

# Steps:

1. Build the prefix-hash array h and the power array p.
2. Set the binary-search range from 1 to n.
3. For each middle length, call check() to count the hashes of all subarrays of that length.
4. If at least one hash appears exactly once, search for a smaller length.
5. Otherwise, search for a larger length.
6. Return the smallest length found.

# Solution:

```
class Solution {
    public int smallestUniqueSubarray(int[] nums) {
        final long MOD = 1000000007L;                                        // T(n) = O(1), S(n) = O(1)
        final long BASE = 911382323L;                                        // T(n) = O(1), S(n) = O(1)
        final int n = nums.length;                                           // T(n) = O(1), S(n) = O(1)
        long[] h = new long[n + 1];                                          // T(n) = O(n), S(n) = O(n) 
        long[] p = new long[n + 1];                                          // T(n) = O(n), S(n) = O(n)
        p[0] = 1;                                                            // T(n) = O(1)

        for(int i = 0; i < n; i++) {                                         // O(n) iterations
            h[i + 1] = (h[i] * BASE + nums[i]) % MOD;                        // T(n) = O(1) per iteration
            p[i + 1] = (p[i] * BASE) % MOD;                                  // T(n) = O(1) per iteration
        }

        int lo = 1;                                                          // T(n) = O(1), S(n) = O(1)
        int hi = n;                                                          // T(n) = O(1), S(n) = O(1)

        while(lo < hi) {                                                     // O(log n) iterations
            int mid = lo + (hi - lo) / 2;                                    // T(n) = O(1) per iteration

            if(check(mid, n, h, p, MOD)) {                                   
                hi = mid;                                                    // T(n) = O(1) per execution
            }else {
                lo = mid + 1;                                                // T(n) = O(1) per execution
            }
        }
        return lo;                                                           // T(n) = O(1)
    }

    private boolean check(int len, int n, long[] h, long[] p, long MOD) {
        Map<Long, Integer> cnt = new HashMap<>();                            // T(n) = O(1) 

        for(int l = 0; l + len <= n; l++) {                                  // O(n) iterations
            int r = l + len;                                                 // T(n) = O(1)
            long key = (h[r] - ((h[l] * p[len]) % MOD) + MOD) % MOD;         // T(n) = O(1)
            cnt.merge(key, 1, Integer::sum);                                 // T(n) = O(1)
        }

        for(int times : cnt.values()) {                                      // O(n) iterations in the worst case
            if(times == 1) {
                return true;                                                 // T(n) = O(1)
            }
        }
        return false;                                                        // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(n log n)

# Space Complexity:
S(n) = O(n)
