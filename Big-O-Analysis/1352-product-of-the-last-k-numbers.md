# 1352. Product of the Last K Numbers

# Problem Summary:

Design a data structure that supports adding integers to a stream and retrieving the product of the last k integers. The product of any contiguous sequence is guaranteed to fit in a 32-bit integer.

# Approach Used:

Use a prefix-product array to calculate the product of the last k numbers in constant time.

- Store cumulative products in prefixProduct, starting with 1 as the initial prefix product.
- When a non-zero number is added, multiply it by the previous prefix product and append the result.
- When 0 is added, reset the prefix-product list. This ensures that products never need to divide by zero.
- If k is greater than the number of elements added since the most recent zero, the requested range contains a zero, so return 0.
- Otherwise, divide the latest prefix product by the prefix product immediately before the last k numbers.

# Steps:

1. Initialize prefixProduct with 1 and set size to 0.
2. In add(num), reset the prefix products and size if num is zero. Otherwise, append the product of num and the current prefix product, then increment size.
3. In getProduct(k), return 0 if k > size. Otherwise, divide prefixProduct[size] by prefixProduct[size - k].

# Solution:

```
class ProductOfNumbers {
    private ArrayList<Integer> prefixProduct = new ArrayList<>();            // T(n) = O(1) initialization
    private int size = 0;                                                    // T(n) = O(1)

    public ProductOfNumbers() {
        prefixProduct.add(1);                                                // T(n) = O(1) amortized
    }

    public void add(int num) {
        if(num == 0) {
            prefixProduct = new ArrayList<Integer>();                        // T(n) = O(1) new empty list
            prefixProduct.add(1);                                            // T(n) = O(1) amortized
            size = 0;                                                        // T(n) = O(1)
        }else {
            prefixProduct.add(prefixProduct.get(size) * num);                // T(n) = O(1) amortized
            size++;                                                          // T(n) = O(1)
        }
    }

    public int getProduct(int k) {
        if(k > size) {                                                       // T(n) = O(1)
            return 0;                                                        // T(n) = O(1)
        }
        return (prefixProduct.get(size) / prefixProduct.get(size - k));      // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(1)

# Space Complexity:
S(n) = O(n)

