# 3946. Maximum Number of Items From Sale I

# Problem Summary:

Given items represented by [factor, price] and a purchase budget, maximize the total number of items obtained.

Buying at least one copy of an item gives one free copy of every *other* item whose factor is divisible by the purchased item's factor. Each item type can trigger this benefit only once, even if multiple copies are purchased. Free copies from different purchased item types are counted separately.

# Approach Used:

Use 0/1 knapsack to choose which item types to buy at least once.

- For each item, calculate cnt, the number of items whose factors are divisible by its factor. This includes the item itself, representing the one purchased copy, as well as all free copies it provides.
- Treat the item's price as its knapsack weight and cnt as its value.
- Iterate the budget in descending order so each item type is selected at most once for this initial purchase.
- After choosing these item types, use any remaining budget to buy as many additional copies as possible of the cheapest item. These extra copies do not trigger additional free copies.

# Steps:

1. Create a DP array f, where f[i] stores the maximum total contribution from item types selected for an initial purchase using at most i budget.
2. For each item, count how many item factors are divisible by its factor and update the DP array using 0/1 knapsack.
3. Track mn, the minimum item price.
4. For every possible amount i used by the DP choices, add (budget - i) / mn, the maximum number of additional copies affordable with the remaining budget.
5. Return the maximum total.

# Solution:

```
class Solution {
    public int maximumSaleItems(int[][] items, int budget) {
        int[] f = new int[budget + 1];                                       // T(budget) = O(budget), S(budget) = O(budget)
        int mn = Integer.MAX_VALUE;                                          // T(n) = O(1)

        for(int[] item : items) {                                            // O(n) iterations
            int factor = item[0];                                            // T(n) = O(1)
            int price = item[1];                                             // T(n) = O(1)
            mn = Math.min(mn, price);                                        // T(n) = O(1)
            int cnt = 0;

            for(int[] other : items) {                                       // O(n) iterations per item
                if(other[0] % factor == 0) { 
                    cnt++;                                                   // T(n) = O(1)
                }
            }

            for(int i = budget; i >= price; i--) {                           // O(budget) iterations per item
                f[i] = Math.max(f[i], f[i - price] + cnt);                   // T(n) = O(1)
            }
        }

        int ans = 0;

        for(int i = 0; i <= budget; i++) {                                   // O(budget) iterations
            ans = Math.max(ans, f[i] + (budget - i) / mn);                   // T(n) = O(1)
        }
        return ans;                                                          // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n, budget) = O(n² + n * budget)

# Space Complexity:
S(budget) = O(budget)

