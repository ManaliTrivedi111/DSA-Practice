# 3331. Find Subtree Sizes After Changes

# Problem Summary:

Given a tree rooted at node 0, each node has a character. For every node, find its closest ancestor with the same character and make that ancestor its new parent. These changes are applied simultaneously. Return the subtree size of every node in the resulting tree.

# Approach Used:

The solution first builds an adjacency list for the original tree, then performs an iterative DFS to determine each node's new parent.

1. Build the original tree

The arrays head and next represent the children of each node using a compact adjacency-list structure:

- head[u] stores the first child of node u.
- next[v] stores the next sibling of node v.

2. Find each node's closest matching ancestor

The last array stores the most recently visited node for each character along the current DFS path. Since the string contains lowercase English letters, it has 26 entries.

When visiting node v:

- If last[c] exists for its character c, that node is the closest ancestor with the same character. Set np[v] to that node.
- Otherwise, the original parent u becomes its new parent.

Before updating last[c], save its previous value in saved[v]. When DFS finishes processing v and backtracks, restore that previous value. This ensures that last always represents only the current root-to-node DFS path, not nodes from previously explored branches.

The iterative DFS uses:
- stack to maintain the current DFS path.
- it to remember which child should be processed next for each node.
- order to record nodes in DFS preorder.

3. Calculate subtree sizes in the new tree

Initialize every node's subtree size to 1, accounting for the node itself.

Process the nodes in reverse DFS order. Because a node appears before its descendants in preorder, reverse order processes descendants before their new parents. Add each node's accumulated subtree size to its new parent:

size[np[v]] += size[v]

This computes all subtree sizes in the modified tree without explicitly building another adjacency list.

# Steps:

1. Build the original tree using the head and next arrays.
2. Initialize last with -1 to indicate that no character has been encountered on the current DFS path.
3. Start an iterative DFS from root node 0.
4. For each visited node, use last to find its closest ancestor with the same character and store the resulting parent in np.
5. Save and restore character ancestors during DFS backtracking so that sibling branches are handled independently.
6. Initialize every subtree size to 1.
7. Traverse order backwards and add each node's subtree size to its new parent.
8. Return size.

# Solution:

```
class Solution {
    public int[] findSubtreeSizes(int[] parent, String s) {
        final int n = parent.length;                                         // T(n) = O(1), S(n) = O(1)
        int[] head = new int[n];                                             // T(n) = O(n), S(n) = O(n)
        int[] next = new int[n];                                             // T(n) = O(n), S(n) = O(n)
        Arrays.fill(head, -1);                                               // T(n) = O(n)

        // Build the original tree: O(n) iterations
        for(int i = 1; i < n; i++) { 
            next[i] = head[parent[i]];                                       // T(n) = O(1)
            head[parent[i]] = i;                                             // T(n) = O(1)
        }
        int[] last = new int[26];                                            // T(n) = O(1), S(n) = O(1)
        int[] saved = new int[n];                                            // T(n) = O(n), S(n) = O(n)
        int[] np = new int[n];                                               // T(n) = O(n), S(n) = O(n)
        int[] order = new int[n];                                            // T(n) = O(n), S(n) = O(n)
        int[] stack = new int[n];                                            // T(n) = O(n), S(n) = O(n)
        int[] it = head.clone();                                             // T(n) = O(n), S(n) = O(n)

        Arrays.fill(last, -1);                                               // T(n) = O(1), since the array has 26 entries

        int sp = 0;                                                          // T(n) = O(1), S(n) = O(1)
        int cnt = 0;                                                         // T(n) = O(1), S(n) = O(1)
        int c0 = s.charAt(0) - 'a';                                          // T(n) = O(1), S(n) = O(1)

        saved[0] = last[c0];                                                 // T(n) = O(1)
        last[c0] = 0;                                                        // T(n) = O(1)
        np[0] = -1;                                                          // T(n) = O(1)
        order[cnt++] = 0;                                                    // T(n) = O(1)
        stack[sp++] = 0;                                                     // T(n) = O(1)

        // Iterative DFS: each node is pushed and popped once, O(n) total
        while(sp > 0) {
            int u = stack[sp - 1];                                           // T(n) = O(1)

            if(it[u] == -1) {
                last[s.charAt(u) - 'a'] = saved[u];                          // T(n) = O(1)
                sp--;                                                        // T(n) = O(1)
                continue;
            }
            int v = it[u];                                                   // T(n) = O(1)
            it[u] = next[v];                                                 // T(n) = O(1)
            int c = s.charAt(v) - 'a';                                       // T(n) = O(1)
            np[v] = last[c] != -1 ? last[c] : u;                             // T(n) = O(1)
            saved[v] = last[c];                                              // T(n) = O(1)
            last[c] = v;                                                     // T(n) = O(1)
            order[cnt++] = v;                                                // T(n) = O(1)
            stack[sp++] = v;                                                 // T(n) = O(1)
        }

        int[] size = new int[n];                                             // T(n) = O(n), S(n) = O(n)
        Arrays.fill(size, 1);                                                // T(n) = O(n)

        // Process nodes in reverse DFS order: O(n) iterations
        for(int i = n - 1; i > 0; i--) {
            size[np[order[i]]] += size[order[i]];                            // T(n) = O(1)
        }

        return size;                                                         // T(n) = O(1)
    }
}
```

# Time Complexity:
T(n) = O(n)

# Space Complexity:
S(n) = O(n)

