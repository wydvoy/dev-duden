# Data Structures

Common data structures and what they are good for.

### array (static array)
**Meaning:** A data structure storing elements of the same type contiguously in memory, accessed by integer index in constant time. Fixed-size arrays cannot grow; insertions or deletions in the middle require shifting elements.
**Usage:** "Use a flat array of positions instead of a list of objects; it's far friendlier to the cache."
**Related:** dynamic array (vector, ArrayList), array of structures (AoS), linked list (singly, doubly linked list)
**Plain:** A row of numbered boxes, side by side in memory, where you can jump straight to any box by its number.
**Simple:** An egg carton: a fixed number of slots, and you can reach slot seven directly.

### binary heap (min-heap, max-heap)
**Meaning:** A complete binary tree stored in an array where every parent is smaller (min-heap) or larger (max-heap) than its children. It gives O(1) access to the top element and O(log n) insert and remove, the usual priority-queue implementation.
**Usage:** "The A* open set is a min-heap keyed on f-cost, so the next node to expand is always on top."
**Related:** priority queue, binary tree, heapsort
**Plain:** A way of keeping items so the smallest (or largest) one is always on top and quick to take, while adding new items stays fast.
**Simple:** A hospital waiting room where the most urgent patient is always called next, whoever arrived first.

### binary search tree (BST)
**Meaning:** A binary tree where each node's left subtree holds smaller keys and its right subtree larger keys. Search, insert and delete take O(log n) when the tree is balanced but degrade to O(n) if it becomes a chain.
**Usage:** "Inserting sorted keys turned the BST into a linked list; use a self-balancing tree."
**Related:** binary tree, balanced tree (red-black tree, AVL tree), binary search
**Plain:** A way of storing sorted items in a branching shape, where smaller things go left and bigger things go right, making them quick to find.
**Simple:** A 'higher or lower' guessing game laid out as a map of forks in a path.

### binary tree
**Meaning:** A tree data structure in which every node has at most two children, called left and right. It is the basis for binary search trees, heaps, expression trees and many spatial structures.
**Usage:** "Each split in the BSP is a node in a binary tree with a front and a back child."
**Related:** tree (data structure), binary search tree (BST), binary heap (min-heap, max-heap)
**Plain:** A branching structure where each item can link to at most two items below it.
**Simple:** A tournament bracket: each match leads back to two earlier matches.

### data structure
**Meaning:** A way of organising data in memory, such as an array, hash table, tree or graph, chosen so the operations a program needs are efficient. The choice drives an algorithm's time and memory costs.
**Usage:** "The algorithm is fine; the wrong data structure is what makes every lookup scan the whole list."
**Related:** algorithm, array (static array), hash table (hash map, dictionary)
**Plain:** A way of arranging information inside a computer so it is quick to find, add or change what you need.
**Simple:** A wardrobe, a filing cabinet and a bookshelf each hold things, but each suits different kinds of searching.

### dynamic array (vector, ArrayList)
**Meaning:** A resizable array that stores elements contiguously and, when full, allocates a larger buffer (often double) and copies elements over. Appends are amortised O(1), indexing is O(1), and growth can invalidate pointers to elements.
**Usage:** "Reserve capacity up front so the vector doesn't reallocate a dozen times while loading."
**Related:** array (static array), amortized cost, linked list (singly, doubly linked list)
**Plain:** A list that grows as you add items. When it runs out of room, it quietly moves everything to a bigger space.
**Simple:** Moving to a bigger bookshelf when the old one fills up, and carrying all the books over at once.

### graph (data structure)
**Meaning:** A set of vertices (nodes) connected by edges, which may be directed or undirected and weighted or unweighted. Graphs model networks, maps, dependencies and state machines, and are stored as adjacency lists or matrices.
**Usage:** "Model the level's rooms as a graph and the doors as edges, then run pathfinding on it."
**Related:** nodes and edges (graph elements), breadth-first search (BFS), directed acyclic graph (DAG)
**Plain:** A way of storing things and the connections between them, like places and the roads joining them.
**Simple:** A subway map: stations are the dots, tracks are the lines that link them.

### hash collision
**Meaning:** The case where two different inputs produce the same hash value. Hash tables must resolve collisions by chaining or probing, and for cryptographic hashes finding collisions deliberately counts as a security break.
**Usage:** "Lookups slowed down because a bad hash function sent half the keys into the same bucket."
**Related:** hash function, hash table (hash map, dictionary), Hash (digest)
**Plain:** When two different things accidentally get the same short code from a scrambling formula.
**Simple:** Two people in a class with the same birthday: different people, same date.

### hash function
**Meaning:** A function that maps input of any size to a fixed-size value. Non-cryptographic hashes are fast and spread keys evenly for hash tables; cryptographic hashes such as SHA-256 also resist finding collisions or reversing the input.
**Usage:** "Use a fast non-cryptographic hash for the cache keys; SHA-256 is overkill here."
**Related:** hash collision, hash table (hash map, dictionary), Hash (digest)
**Plain:** A formula that turns any data into a short, fixed-length code. The same input always gives the same code.
**Simple:** Like filing people by the first letter of their surname: everyone always lands in the same drawer.

### hash table (hash map, dictionary)
**Meaning:** A key-value data structure that uses a hash function to compute each key's bucket, giving average O(1) insert, lookup and delete. Performance depends on hash quality, collision handling and resizing as it fills.
**Usage:** "Index the entities by ID in a hash map instead of searching the list every frame."
**Related:** hash function, hash collision, set data structure (hash set)
**Plain:** A way of storing pairs, like a word and its meaning, so you can find any entry almost instantly by its key.
**Simple:** A coat check: hand over your ticket number and the attendant goes straight to the right hook.

### linked list (singly, doubly linked list)
**Meaning:** A sequence of nodes where each node holds a value and a pointer to the next node, and in a doubly linked list also to the previous one. Insertion and removal at a known node are O(1); indexing is O(n) and cache locality poor.
**Usage:** "The linked list looks elegant, but iterating it misses the cache on every node; use an array."
**Related:** dynamic array (vector, ArrayList), array (static array), lock-free linked list (lock-free LL)
**Plain:** A chain of items where each item knows where the next one is, so you add or remove links easily but must walk the chain to find one.
**Simple:** A treasure hunt where each clue tells you where to find the next clue.

### nodes and edges (graph elements)
**Meaning:** The two building blocks of graphs and trees: nodes (vertices) hold data, and edges connect pairs of nodes, optionally with a direction or weight. In a tree, edges link parents to children.
**Usage:** "Each waypoint is a node, and an edge exists only where the agent can walk directly between them."
**Related:** graph (data structure), tree (data structure), vertex (node)
**Plain:** The dots and the lines in a network diagram: dots are the things, lines show which things are connected.
**Simple:** On a family tree, each person is a dot, and the lines show who is whose parent.

### priority queue
**Meaning:** An abstract collection where each element has a priority and removal always returns the highest- or lowest-priority element. It is typically implemented with a binary heap and used in schedulers, pathfinding and event simulation.
**Usage:** "Put the pending timers in a priority queue keyed on fire time so we only check the top one."
**Related:** binary heap (min-heap, max-heap), FIFO queue (first in, first out), Dijkstra's Algorithm
**Plain:** A waiting line where the most important item is always served next, not whoever came first.
**Simple:** An emergency room calls the most urgent patient next, even if they arrived last.

### FIFO queue (first in, first out)
**Meaning:** A collection where elements are added at the back (enqueue) and removed from the front (dequeue), so they leave in arrival order. Ring buffers and linked lists are common implementations.
**Usage:** "Network packets go into a FIFO queue so the game processes them in the order they arrived."
**Related:** stack data structure (LIFO), priority queue, ring buffer (circular buffer)
**Plain:** A line where things are handled in the order they arrived: first in, first out.
**Simple:** People waiting at a bus stop: whoever arrived first boards first.

### set data structure (hash set)
**Meaning:** A collection that stores unique elements and supports fast membership tests, insertion and removal, commonly built on a hash table or balanced tree. It also supports set operations like union, intersection and difference.
**Usage:** "Keep the visited tiles in a hash set so the membership check is constant time."
**Related:** hash table (hash map, dictionary), deduplication, set operations
**Plain:** A collection where each item can appear only once, and you can quickly check whether something is in it.
**Simple:** A guest list at a party: each name appears once, and the doorman can check it fast.

### stack data structure (LIFO)
**Meaning:** A collection where elements are added (push) and removed (pop) only at the top, so the last item in is the first out. It underlies function call stacks, undo history, expression parsing and depth-first search.
**Usage:** "The undo system is just a stack of commands; pop the top one to undo."
**Related:** FIFO queue (first in, first out), Call stack, depth-first search (DFS)
**Plain:** A pile where you can only add or take from the top, so the last thing you put on is the first thing you take off.
**Simple:** A stack of plates: you take the top plate, which is the one placed most recently.

### tree (data structure)
**Meaning:** A hierarchical structure of nodes with a single root, where each node has zero or more children and exactly one parent except the root, with no cycles. Trees model scene graphs, file systems, syntax and search indexes.
**Usage:** "The scene graph is a tree, so deleting a node takes all its children with it."
**Related:** binary tree, tree traversal (pre-order, in-order, post-order), AST (abstract syntax tree)
**Plain:** A way of organizing information like a family tree or folder system: one top item, with branches that split into smaller branches.
**Simple:** Folders on a computer: one main folder holds folders, which hold more folders and files.

### tree traversal (pre-order, in-order, post-order)
**Meaning:** Systematic orders for visiting every node of a tree: pre-order visits a node before its children, post-order after them, in-order between left and right children of a binary tree, and level-order breadth-first.
**Usage:** "Free the nodes in post-order so no child is left pointing at a deleted parent."
**Related:** tree (data structure), depth-first search (DFS), breadth-first search (BFS), recursion
**Plain:** Different set routes for visiting every item in a branching structure exactly once, such as parent first or children first.
**Simple:** Touring a company: meet each manager before their team, or meet every team before its manager.
