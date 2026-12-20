# 3360. Stone Removal Game

# Problem Summary:

Alice and Bob take turns removing stones from a pile. Alice removes 10 stones first, and each subsequent turn removes one fewer stone than the previous turn. The player who cannot make a move loses. Determine whether Alice wins.

# Approach Used:

Simulate the game by repeatedly subtracting the required number of stones.

- Start with remove = 10.
- If at least remove stones remain, subtract that amount and decrease remove by one.
- Continue until the pile has fewer stones than the required amount.
- The variable remove now represents the number of stones the next player would need to remove. Since Alice starts, an odd remove means it is Alice's turn and she loses only if she cannot make that move. Therefore, Alice wins when remove is even.

# Steps:

1. Initialize remove to 10.
2. While the pile contains at least remove stones, subtract remove from n.
3. Decrease remove by one after each successful move.
4. When no further move is possible, return whether remove is even.

# Solution:

```
class Solution {
    public boolean canAliceWin(int n) {
        int remove = 10;                                                     // T(n) = O(1), S(n) = O(1)

        while(n - remove >= 0) {                                             // At most 10 iterations
            n -= remove;                                                     // T(n) = O(1)
            remove--;                                                        // T(n) = O(1)
        }
        return remove % 2 == 1;                                              // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(1)

# Space Complexity:
S(n) = O(1)
