# 3947. Maximum Number of Items From Sale II

# Problem Summary:

Given items represented by [factor, price] and a purchase budget, maximize the total number of item copies obtained.

Each purchased copy can provide at most one free copy of another item whose factor is divisible by the purchased item's factor. For each ordered pair of item types, this free-copy benefit can be received only once. Therefore, buying the first few copies of an item can be worth two items per purchase, but the number of such double-value purchases is limited by the number of eligible other items.

# Approach Used:

Use a greedy strategy after calculating how many free-copy opportunities each item type has.

- count[x] stores how many items have factor x.
- For each factor i that occurs, calculate temp[i]: the number of other items whose factors are divisible by i. The subtraction of one excludes the item itself.
- For an item with factor i, at most temp[i] purchased copies can each provide one additional free copy. Each of these purchases therefore gives two items for the price of one.
- Let min be the cheapest item price. A double-value purchase is useful to prioritize only when its price is less than twice the cheapest price, so collect those opportunities in deal.
- Sort the deals by price and use the budget on the cheapest double-value opportunities first, up to the available number of opportunities for each item.
- Spend any remaining budget on copies of the cheapest item, which each contribute one item.

The packed long value stores the item's price in the upper 32 bits and its available double-value count in the lower 32 bits. Sorting these values sorts the deals by price.

# Steps:

1. Count how many items have each factor and find the minimum item price.
2. For every factor that occurs, count all items whose factors are its multiples. Subtract one to exclude the item itself.
3. Build a list of double-value deals for items priced below twice the minimum price.
4. Sort the deals by price.
5. For each deal, buy as many double-value copies as the remaining budget and the deal's available count allow.
6. Use the remaining budget to buy copies of the cheapest item and return the total.

# Solution:

```
class Solution {
    public int maximumSaleItems(int[][] items, int budget) {
        final int n = items.length;                                           // T(n) = O(1), S(n) = O(1)
        int count[] = new int[n + 1];                                         // T(n) = O(n), S(n) = O(n)
        long min = Long.MAX_VALUE;

        for(int i = 0; i < n; i++){                                           // O(n) iterations
            count[items[i][0]]++;                                             // T(n) = O(1)
            
            if(items[i][1] < min){
                min=items[i][1];                                              // T(n) = O(1)
            }
        }

        int temp[] = new int[n + 1];                                          // T(n) = O(n), S(n) = O(n)

        for(int i = 1; i <= n; i++){                                          // O(n) iterations
            if(count[i] > 0){
                int m = -1;                                                   // T(n) = O(1)
                
                for(int j = i; j <= n; j += i){                               // O(n / i) iterations for each i
                    m += count[j];                                            // T(n) = O(1)
                }
                temp[i] = m;                                                  // T(n) = O(1)
            }
        }

        long[] deal = new long[n];                                            // T(n) = O(n), S(n) = O(n)
        int dealcount = 0;                                                    // T(n) = O(1)
        long limit = min * 2;                                                 // T(n) = O(1)

        for(int i = 0; i < n; i++){                                           // O(n) iterations
            int first = items[i][0];                                          // T(n) = O(1)
            int second = items[i][1];                                         // T(n) = O(1)
            int m = temp[first];                                              // T(n) = O(1)

            if(second < limit && m > 0){               
                deal[dealcount++] = ((long)second << 32) | m;                 // T(n) = O(1)
            }
        }
        Arrays.sort(deal, 0, dealcount);                                      // T(n) = O(n log n)

        long total = 0;

        for(int i = 0; i < dealcount; i++){                                   // O(n) iterations
            long deals = deal[i];                                             // T(n) = O(1)
            int m = (int)(deals >> 32);                                       // T(n) = O(1)
            int counts = (int)deals;                                          // T(n) = O(1)
            
            if(budget >= m){
                long time = Math.min((long)counts, budget / m);               // T(n) = O(1)
                budget -= time * m;                                           // T(n) = O(1)
                total += 2 * time;                                            // T(n) = O(1)
            } 
        }
        total += budget / min;                                                // T(n) = O(1)
        return (int)total;                                                    // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(n log n)

# Space Complexity:
S(n) = O(n)

