# Step-by-Step Algorithms

Every lesson's algorithm, written out as numbered steps in plain words. One action per step, every edge case its own step. The steps are language-neutral: the Python and Java tracks implement the same behavior (see the parity rule in `AGENTS.md`), so one algorithm covers both files.

**How to use this file:** read a lesson's code once, close it, write the algorithm from memory as numbered steps, and check it against this file. Then rebuild the code from your steps, not from the code, and run the lesson's tests. If you can write the steps, the code is just typing.

**Conventions**
- "Empty" means `None` in Python and `null` in Java.
- Names follow the Python track (`find_middle`); the Java method is the camelCase version (`findMiddle`).
- **State** lists what an object keeps between calls. Functions have no state.

## Contents

| Chapter | Lessons |
|---|---|
| [01 - Data Structures](#01---data-structures) | [arrays](#ex01-arrays), [hash maps](#ex02-hash-maps), [linked list](#ex03-linked-list), [trees](#ex04-trees), [graph DFS and BFS](#ex05-graph-dfs-and-bfs) |
| [02 - Algorithms](#02---algorithms) | [time complexity](#ex01-time-complexity), [binary search](#ex02-binary-search), [Two Sum](#ex03-two-sum), [merge sort](#ex04-merge-sort) |
| [03 - Systems](#03---systems) | [queue](#ex01-queue), [in-memory cache](#ex02-in-memory-cache-with-ttl), [fixed-window rate limiter](#ex03-fixed-window-rate-limiter), [token bucket](#ex04-token-bucket), [LRU cache](#ex05-lru-cache-from-scratch) |
| [05 - Mini Projects](#05---mini-projects) | [vector search](#ex01-vector-search), [knowledge graph BFS](#ex02-knowledge-graph-bfs) |

Chapter 04 is concept notes with no code, so it has no algorithms here.

---

# 01 - Data Structures

## ex01 Arrays

`ex01_array_examples.py` · `Ex01ArrayExamples.java`. A print-only demo; these are its two small algorithms.

**Copy a list** → a new list
1. Start an empty list.
2. For each value in the original, append it to the new list.
3. Return the new list. Changing it no longer changes the original. (It's a shallow copy: the values themselves are shared.)

**Build an R × C grid of zeros with independent rows** → list of lists
1. Start an empty outer list.
2. Repeat R times:
   1. Start a **new** empty row.
   2. Append C zeros to it.
   3. Append the row to the outer list.
3. Return the outer list. Because each row was created separately, writing to one row doesn't change the others.

## ex02 Hash maps

`ex02_hash_map_examples.py` · `Ex02HashMapExamples.java`. A print-only demo; its one algorithm is the frequency count.

**Count token frequencies** → map of token → count
1. Start an empty map.
2. For each token:
   1. If the token is already a key, store its count + 1.
   2. Otherwise store 1.
3. Return the map. O(n) for n tokens.

## ex03 Linked list

`ex03_linked_list_demo.py` · `Ex03LinkedListDemo.java`

**State:** none. Each node holds a `value` and a `next` link (empty at the last node). The list is reached through its `head`.

**`to_string(head)`** → `"1 -> 2 -> 3"`
1. Start an empty string and a cursor at `head`. (Use a cursor so the head isn't lost.)
2. While the cursor isn't empty:
   1. Append the cursor's value.
   2. If the cursor has a next node, append `" -> "`.
   3. Move the cursor to its next node.
3. Return the string.

**`length(head)`** → int
1. Start a count at 0 and a cursor at `head`.
2. While the cursor isn't empty: add 1 to the count and move to the next node.
3. Return the count.

**`insert_at_head(head, value)`** → the new head, O(1)
1. Create a node holding `value`.
2. Point its `next` at the old `head`.
3. Return the new node: it's the new head.

**`reverse(head)`** → the new head, O(n) time, O(1) extra space
1. Start `previous` as empty and `current` at `head`.
2. While `current` isn't empty:
   1. Save `current.next` as `next_node`. Do this first, or the rest of the list is lost.
   2. Point `current.next` back at `previous`.
   3. Move `previous` to `current`.
   4. Move `current` to `next_node`.
3. Return `previous`: the old tail, now the head.

**`remove_value(head, value)`** → the (possibly new) head
1. If the list is empty, return empty.
2. If the head holds `value`, return `head.next`. The second node becomes the head.
3. Start `previous` at the head and `current` at the second node.
4. While `current` isn't empty:
   1. If `current` holds `value`: point `previous.next` at `current.next` (skipping it), and return `head`.
   2. Otherwise move both `previous` and `current` one node forward.
5. The value isn't there: return `head` unchanged.

**`find_middle(head)`** → the middle node, one pass
1. Start `slow` and `fast` at `head`.
2. While `fast` isn't empty **and** `fast.next` isn't empty:
   1. Move `slow` one node.
   2. Move `fast` two nodes.
3. Return `slow`. For an even length it's the second of the two middle nodes; for an empty list it's empty.

## ex04 Trees

`ex04_tree_basics.py` · `Ex04TreeBasics.java`

**State:** none. Each node holds a `value` and `left` and `right` children, either of which may be empty.

**`inorder(node, out)`** — left, node, right (sorted order for a BST)
1. If `node` is empty, return. (Base case.)
2. Run `inorder` on the left child.
3. Append `node.value` to `out`.
4. Run `inorder` on the right child.

**`preorder(node, out)`** — node, left, right
1. If `node` is empty, return.
2. Append `node.value` to `out`.
3. Run `preorder` on the left child, then on the right child.

**`postorder(node, out)`** — left, right, node
1. If `node` is empty, return.
2. Run `postorder` on the left child, then on the right child.
3. Append `node.value` to `out`. Children always finish before their parent.

**`level_order(root)`** → list, top to bottom (breadth-first)
1. Start an empty result list. If `root` is empty, return it.
2. Put `root` in a queue.
3. While the queue isn't empty:
   1. Take the node at the front of the queue.
   2. Append its value to the result.
   3. If it has a left child, add it to the back of the queue. Then the same for the right child.
4. Return the result. A tree has no cycles, so there's no visited set.

**`height(node)`** → int (the number of nodes on the longest root-to-leaf path)
1. If `node` is empty, return 0.
2. Get the height of the left subtree.
3. Get the height of the right subtree.
4. Return 1 + the larger of the two.

**`insert_bst(node, value)`** → the root of this subtree
1. If `node` is empty, this is the empty spot where `value` belongs: return a new node holding it.
2. If `value` < `node.value`, set `node.left` to the result of inserting into the left subtree.
3. Else if `value` > `node.value`, set `node.right` to the result of inserting into the right subtree.
4. Otherwise it's a duplicate: change nothing.
5. Return `node`.

**`search_bst(node, target)`** → True / False
1. If `node` is empty, return `False`.
2. If `node.value` equals `target`, return `True`.
3. If `target` < `node.value`, return the result of searching the left subtree.
4. Otherwise return the result of searching the right subtree. Each step skips one whole subtree, which is what makes it O(height).

## ex05 Graph DFS and BFS

`ex05_graph_dfs_and_bfs.py` · `Ex05GraphDFSAndBFS.java`

**`build_graph(node_count, edges)`** → adjacency list
1. Create one empty neighbor list for each node, 0 to `node_count − 1`.
2. For each edge `(a, b)`:
   1. Append `b` to `a`'s list.
   2. Append `a` to `b`'s list. The graph is undirected, so every edge goes both ways.
3. Return the lists.

**`dfs(adjacency, start)`** → visit order (iterative, with a stack)
1. Start an empty order list, an empty visited set, and a stack holding `start`.
2. While the stack isn't empty:
   1. Pop the node on **top** of the stack (the last one pushed).
   2. If it's already visited, skip it. A node can be pushed more than once.
   3. Mark it visited and append it to the order.
   4. Push each neighbor that isn't visited yet.
3. Return the order.

**`dfs_recursive(adjacency, start)`** → visit order
1. Start an empty order list and an empty visited set.
2. Visit `start`:
   1. Mark the node visited and append it to the order.
   2. For each of its neighbors, in list order: if it isn't visited, visit it (go as deep as possible before trying the next neighbor).
3. Return the order.

**`bfs(adjacency, start)`** → visit order, level by level
1. Start an empty order list. Mark `start` visited and put it in a queue.
2. While the queue isn't empty:
   1. Take the node at the **front** of the queue.
   2. Append it to the order.
   3. For each neighbor that isn't visited: mark it visited **now** (when it's added, not when it's taken out), and add it to the back of the queue.
3. Return the order.

**`shortest_path(adjacency, start, goal)`** → the fewest-edge path, or `[]`
1. If `start` equals `goal`, return `[start]`.
2. Start an empty `parent` map. Mark `start` visited and put it in a queue.
3. While the queue isn't empty:
   1. Take the node at the front of the queue.
   2. For each neighbor that isn't visited:
      1. Mark it visited.
      2. Record its parent: the current node.
      3. If it's `goal`, rebuild the path (below) and return it.
      4. Otherwise add it to the back of the queue.
4. The queue ran out without reaching `goal`: return `[]`.

**Rebuild the path from `parent`**
1. Start an empty list and a cursor at `goal`.
2. While the cursor isn't `start`: append the cursor, then move it to its parent.
3. Append `start`.
4. Reverse the list, so it runs from `start` to `goal`, and return it.

---

# 02 - Algorithms

## ex01 Time complexity

`ex01_time_complexity_notes.py` · `Ex01TimeComplexityNotes.java`

**`get_first(arr)`** → int, O(1)
1. If the list is empty, return -1.
2. Return the item at index 0.

**`total(arr)`** → int, O(n)
1. Start a running total at 0.
2. For each value, add it to the total.
3. Return the total.

**`count_pairs(arr)`** → int, O(n²)
1. Start a count at 0.
2. For each index `i` from 0 to n − 1:
   1. For each index `j` from `i + 1` to n − 1, add 1 to the count.
3. Return the count: n × (n − 1) ÷ 2.

## ex02 Binary search

`ex02_binary_search.py` · `Ex02BinarySearch.java`. **Precondition:** the list is sorted.

**`search(nums, target)`** → index, or -1
1. Set `left` to 0 and `right` to the last index.
2. While `left` ≤ `right`:
   1. `mid` = the midpoint of `left` and `right`, rounded down. (In Java, `left + (right − left) / 2` avoids int overflow.)
   2. If `nums[mid]` equals `target`, return `mid`.
   3. If `nums[mid]` < `target`, the target can only be to the right: set `left` to `mid + 1`.
   4. Otherwise it can only be to the left: set `right` to `mid − 1`.
3. The range is empty: return -1.

## ex03 Two Sum

`ex03_two_sum.py` · `Ex03TwoSum.java`

**`two_sum_brute(nums, target)`** → `(i, j)` or `(-1, -1)`, O(n²)
1. For each index `i`:
   1. For each index `j` after `i`: if `nums[i] + nums[j]` equals `target`, return `(i, j)`.
2. No pair found: return `(-1, -1)`.

**`two_sum(nums, target)`** → `(i, j)` or `(-1, -1)`, O(n)
1. Start an empty map, `seen`: value → its index.
2. For each index `i`:
   1. `need` = `target − nums[i]`.
   2. If `need` is in `seen`, return `(seen[need], i)`.
   3. Otherwise record `nums[i] → i` in `seen`.
3. No pair found: return `(-1, -1)`.

Checking **before** recording is what stops a value from pairing with itself.

## ex04 Merge sort

`ex04_merge_sort.py` · `Ex04MergeSort.java`. Returns a new sorted list, O(n log n), stable.

**`merge(left, right)`** → one sorted list from two sorted lists
1. Start an empty result and two indexes at 0, one per list.
2. While both lists still have items:
   1. If the left item ≤ the right item, append the left item and advance the left index. (`≤`, not `<`: on a tie the left item goes first, which keeps the sort stable.)
   2. Otherwise append the right item and advance the right index.
3. Append whatever is left in the left list.
4. Append whatever is left in the right list. (Only one of these two steps adds anything.)
5. Return the result.

**`merge_sort(arr)`** → a sorted copy
1. If the list has 0 or 1 items, return a copy of it: it's already sorted. (Base case.)
2. `mid` = length ÷ 2, rounded down.
3. Copy the items before `mid` into a left half, and the rest into a right half.
4. Sort each half with `merge_sort`.
5. Return `merge(sorted left, sorted right)`.

---

# 03 - Systems

## ex01 Queue

`ex01_simple_queue_demo.py` · `Ex01SimpleQueueDemo.java`. A print-only demo of first in, first out.

**Process a queue in arrival order**
1. **Enqueue:** add each item to the back.
2. **Peek:** read the front item without removing it.
3. **Dequeue:** remove and return the front item. Use a deque (`popleft`, O(1)), not `list.pop(0)` (O(n)).
4. To drain it: while the queue isn't empty, dequeue and process the front item.

## ex02 In-memory cache with TTL

`ex02_in_memory_cache.py` · `Ex02InMemoryCache.java`

**State:** `ttl` (seconds; ≤ 0 means entries never expire), `values` (key → value), `expires_at` (key → expiry time, only when the TTL is on). Both maps share the same keys. Time comes from a monotonic clock.

**`__init__(ttl_seconds)`**
1. If `ttl_seconds` isn't a finite number (NaN or infinity), raise `ValueError`. Use 0 to turn expiry off.
2. Store the TTL and start with two empty maps.

**`put(key, value)`**
1. Store `key → value` in `values`, replacing any earlier value.
2. If the TTL is above 0, store `key → now + ttl` in `expires_at`.

**`get(key)`** → value or empty
1. If `key` isn't in `values`, return empty.
2. If it has expired, remove it and return empty. (This is lazy expiry: expired entries are only cleaned up when they're touched.)
3. Return its value.

**`remove(key)`**
1. Delete `key` from `values` if it's there.
2. Delete `key` from `expires_at` if it's there.

**`size()`** → int
1. Note the current time once.
2. Collect every key that has expired at that time, into a separate list. (Deleting from a map while looping over it is an error.)
3. Remove each collected key.
4. Return the number of entries left in `values`.

**Is a key expired?**
1. If the key has no expiry time, it never expires: `False`.
2. Otherwise it's expired when now is **after** its expiry time.

## ex03 Fixed-window rate limiter

`ex03_rate_limiter.py` · `Ex03RateLimiter.java`

**State:** `max_requests`, `window` (seconds), `window_start` (time), `count` (requests in this window), and a lock.

**`__init__(max_requests, window_seconds)`**
1. If `max_requests` isn't a whole number above 0, raise `ValueError`.
2. If `window_seconds` isn't a finite number above 0, raise `ValueError`.
3. Store both. Start the window now with a count of 0. Create the lock.

**`allow()`** → True / False
1. Take the lock. Steps 2–4 must happen as one step, or two threads can both pass the limit.
2. If at least `window` seconds have passed since `window_start`, start a new window: set `window_start` to now and `count` to 0.
3. If `count` < `max_requests`: add 1 to `count` and return `True`.
4. Otherwise return `False`.
5. Release the lock (automatic when the `with` / `synchronized` block ends).

Known weakness: up to 2 × `max_requests` can get through across a window boundary.

## ex04 Token bucket

`ex04_token_bucket.py` · `Ex04TokenBucket.java`

**State:** `capacity` (the largest burst), `refill_per_second` (the sustained rate), `tokens` (starts full), `last_refill` (time), and a lock.

**`__init__(capacity, refill_per_second)`**
1. If either value isn't a finite number above 0, raise `ValueError`.
2. Store both. Start with a full bucket (`tokens` = `capacity`) and `last_refill` = now. Create the lock.

**`allow(cost = 1)`** → True / False
1. If `cost` isn't a finite number above 0, raise `ValueError`.
2. If `cost` > `capacity`, raise `ValueError`: the bucket can never hold that many, so the request could never succeed.
3. Take the lock. Steps 4–6 must happen as one step, or two threads can both spend the same tokens.
4. Refill (below) using the current time.
5. If `tokens` ≥ `cost`: subtract `cost` from `tokens` and return `True`.
6. Otherwise return `False`.

**Refill (lazy: no background timer)**
1. `elapsed` = now − `last_refill`.
2. New tokens = `tokens` + `elapsed` × `refill_per_second`.
3. If that's more than `capacity`, cap it at `capacity`. Idle time can't be saved up into an unlimited burst.
4. Store the new token count, and set `last_refill` to now.

## ex05 LRU cache from scratch

`ex05_lru_cache.py` · `Ex05LRUCache.java`. A map plus a doubly linked list, both operations O(1).

**State:** `capacity`; `nodes` (key → its list node); a doubly linked list between two empty **sentinel** nodes, `head` and `tail`. `head.next` is the most recently used entry and `tail.prev` the least. Each node stores its own key, value, `prev` and `next`.

**`__init__(capacity)`**
1. If `capacity` ≤ 0, raise `ValueError`.
2. Store it and start with an empty map.
3. Create the two sentinels and link them to each other: `head.next = tail`, `tail.prev = head`.

**`get(key)`** → value or empty
1. If `key` isn't in `nodes`, return empty.
2. Look up its node and move it to the front (a read counts as a use).
3. Return its value.

**`put(key, value)`**
1. If `key` is already in `nodes`:
   1. Update the node's value.
   2. Move it to the front.
   3. Return. Updating never evicts.
2. If the cache is full (`size` = `capacity`), evict the least recently used entry (below).
3. Create a node for `key` and `value`.
4. Store it in `nodes`.
5. Add it to the front.

**Add a node to the front**
1. `first` = `head.next`.
2. Point the node's `prev` at `head` and its `next` at `first`.
3. Point `first.prev` at the node.
4. Point `head.next` at the node.

**Unlink a node**
1. Point the node's previous neighbor's `next` at the node's next neighbor.
2. Point the node's next neighbor's `prev` at the node's previous neighbor.
3. Clear the node's own `prev` and `next`. The sentinels guarantee both neighbors exist, so there are no special cases.

**Move a node to the front**
1. Unlink it.
2. Add it to the front.

**Evict the least recently used**
1. The victim is `tail.prev`.
2. Unlink it.
3. Delete its key from `nodes`. This is why each node stores its own key.

**`keys_most_recent_first()`** → list
1. Start at `head.next`. While the cursor isn't `tail`: append its key and move to `next`.

**`keys_least_recent_first()`** → list
1. Start at `tail.prev`. While the cursor isn't `head`: append its key and move to `prev`.

---

# 05 - Mini Projects

## ex01 Vector search

`ex01_simple_vector_search_demo.py` · `Ex01SimpleVectorSearchDemo.java`

**`dot_product(a, b)`** → number
1. Start a total at 0.
2. For each position, add `a[i] × b[i]` to the total.
3. Return the total.

**`vector_length(v)`** → number
1. Start a total at 0.
2. For each value, add its square to the total.
3. Return the square root of the total.

**`cosine_similarity(a, b)`** → number from -1 to 1
1. If the two vectors have different lengths, raise `ValueError`.
2. Work out the length of each vector.
3. If either length is 0, raise `ValueError`: cosine is undefined for a zero vector.
4. Return `dot_product(a, b)` ÷ (length of a × length of b).

**`search(query, documents, top_k)`** → the best `top_k` results, highest score first
1. If `top_k` ≤ 0, raise `ValueError`.
2. Start an empty list of best results, kept sorted from highest to lowest score.
3. For each document:
   1. `score` = `cosine_similarity(query, document's embedding)`.
   2. Start a position at 0. Move it forward past every result whose score is ≥ `score`. (`≥` keeps tied documents in their original order.)
   3. Insert the new result at that position.
   4. If the list now holds more than `top_k` results, remove the last one (the lowest score).
4. Return the list. Each document costs at most `top_k` steps, so the search is O(n × k).

## ex02 Knowledge graph BFS

`ex02_knowledge_graph_bfs.py` · `Ex02KnowledgeGraphBFS.java`

**State:** the graph is a map from a source node to a list of edges, each with a `relation` and a `target`. Edges go one way. Nodes with no outgoing edges aren't keys.

**`add_edge(graph, source, relation, target)`**
1. If `source` isn't a key yet, give it an empty edge list.
2. Append the edge `(relation, target)` to its list.

**`bfs_within_hops(graph, start, max_hops)`** → every node reachable in 1 to `max_hops` hops, in discovery order
1. If `max_hops` < 0, raise `ValueError`.
2. Start an empty result list. Mark `start` visited. Put `(start, 0 hops, path "start")` in a queue.
3. While the queue isn't empty:
   1. Take the entry at the front.
   2. If its hops are above 0, append it to the result. (The start node itself isn't included.)
   3. If its hops have reached `max_hops`, don't expand it: go to the next entry. (Keep draining the queue.)
   4. Get its outgoing edges, or none if it isn't a key.
   5. For each edge whose target isn't visited:
      1. Mark the target visited.
      2. Its path is the current path + `" --[relation]--> "` + the target.
      3. Add `(target, hops + 1, path)` to the back of the queue.
4. Return the result. Each node appears once, with the fewest hops that reach it.
