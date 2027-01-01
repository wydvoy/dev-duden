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

### adjacency list
**Meaning:** A graph representation that stores, for each vertex, a list of its neighboring vertices and optionally edge weights. It uses O(V+E) memory and is the usual choice for sparse graphs and traversals like BFS and DFS.
**Usage:** "The graph is sparse, so store it as an adjacency list instead of a million-by-million matrix."
**Related:** adjacency matrix, graph (data structure), breadth-first search (BFS)
**Plain:** A way of storing a network where each point keeps a list of the points it connects to.
**Simple:** An address book where each person lists only the friends they directly know.

### adjacency matrix
**Meaning:** A graph representation as a V-by-V matrix whose cell (i, j) holds 1 or a weight when an edge connects vertex i to j. It gives O(1) edge lookups but uses O(V^2) memory, so it suits small or dense graphs.
**Usage:** "With only fifty nodes, an adjacency matrix makes the edge checks trivial."
**Related:** adjacency list, graph (data structure), Floyd-Warshall algorithm
**Plain:** A grid that records, for every pair of points in a network, whether they are connected.
**Simple:** A distance chart in a road atlas, with every city listed along the top and side.

### associative array (key-value map)
**Meaning:** An abstract data type that stores key-value pairs with unique keys and supports insert, lookup and delete by key. It is usually implemented with a hash table or a balanced tree and is called a dict, map or object in different languages.
**Usage:** "Just keep an associative array from user ID to session instead of scanning the list."
**Related:** hash table (hash map, dictionary), sorted set (ordered map, TreeMap), set data structure (hash set)
**Plain:** A collection where each item is stored under a unique label, so you can find it instantly by that label.
**Simple:** A coat check: hand over your ticket number and get exactly your coat back.

### bitset (bit array, bitmap)
**Meaning:** A compact array of bits where each bit records a boolean for one index, using one bit per element. It supports fast set operations with bitwise AND, OR and XOR and is used for flags, set membership, bloom filters and allocation maps.
**Usage:** "Track the 10 million seen IDs in a bitset; it fits in about 1.2 MB."
**Related:** bit manipulation (bitwise operations, bitmask), bloom filter, set data structure (hash set)
**Plain:** A long row of on-off switches packed tightly, where each switch records yes or no for one item.
**Simple:** A wall of light switches, one per room, showing at a glance which rooms are lit.

### deque (double-ended queue)
**Meaning:** A sequence container that supports adding and removing elements at both the front and the back in constant time. It can serve as both a stack and a queue and is used in sliding-window algorithms and work-stealing schedulers.
**Usage:** "Use a deque for the sliding window so we can pop expired items from the front cheaply."
**Related:** FIFO queue (first in, first out), stack data structure (LIFO), work-stealing deque
**Plain:** A line of items where you can add or remove from either end quickly.
**Simple:** A queue at a bus where people can join or leave at both the front and the back.

### directed vs undirected graph (weighted graph)
**Meaning:** In a directed graph each edge has a direction, from one vertex to another; in an undirected graph edges are two-way. Either kind can be weighted, attaching a cost such as distance or latency to each edge.
**Usage:** "Follower links are a directed graph; friendships are undirected."
**Related:** graph (data structure), nodes and edges (graph elements), DAG (directed acyclic graph), shortest path problem
**Plain:** Networks where connections are either one-way or two-way, and may carry a cost like distance or time.
**Simple:** One-way streets versus two-way streets on a map, with each road labelled by its length.

### load factor (hash table)
**Meaning:** The ratio of stored entries to bucket slots in a hash table. As it rises, collisions increase, so implementations resize and rehash when it passes a threshold, often around 0.75 for chaining or lower for open addressing.
**Usage:** "Pre-size the map for a million entries so it doesn't rehash repeatedly as the load factor climbs."
**Related:** hash table (hash map, dictionary), hash collision, open addressing (linear probing), separate chaining
**Plain:** How full a lookup table is, measured as items stored divided by available slots. Too full and it slows down, so it grows itself.
**Simple:** A coat rack with ten hooks and eight coats is at 0.8; once it's that full, you add a second rack.

### red-black tree
**Meaning:** A self-balancing binary search tree that colors nodes red or black and enforces coloring rules, keeping height within about twice the minimum. It gives O(log n) insert, delete and lookup and backs many standard-library ordered maps and the Linux scheduler.
**Usage:** "std::map is a red-black tree under the hood, so iteration comes out in key order."
**Related:** self-balancing tree (balanced BST), AVL tree, binary search tree (BST)
**Plain:** A sorted tree structure that labels each node red or black and follows rules about those labels to stay roughly balanced, so searches stay fast.
**Simple:** Like a librarian with a few simple rules for reshelving that keep any book only a few steps away.

### self-balancing tree (balanced BST)
**Meaning:** A binary search tree that restructures itself, usually by rotations, after inserts and deletes to keep its height O(log n). This prevents degrading into a linked list on sorted input; AVL and red-black trees are common variants.
**Usage:** "A plain BST went linear on the sorted IDs; switch to a self-balancing tree."
**Related:** binary search tree (BST), red-black tree, AVL tree, B-tree (B+ tree)
**Plain:** A sorted tree that rearranges itself as items are added or removed so no branch becomes too long, keeping searches fast.
**Simple:** Like a mobile hanging from the ceiling that you rebalance whenever you add a piece, so it never tips over.

### sorted set (ordered map, TreeMap)
**Meaning:** A collection that keeps keys in sorted order, typically backed by a balanced tree or skip list, supporting O(log n) operations plus range queries and finding the nearest key. Examples include Java's TreeMap, C++'s std::map and Redis sorted sets.
**Usage:** "Use a sorted set keyed by score so we can fetch the top 100 players with one range query."
**Related:** associative array (key-value map), red-black tree, skip list, set data structure (hash set)
**Plain:** A collection that always keeps its items in order, so you can quickly ask for the smallest, largest or everything between two values.
**Simple:** A leaderboard that re-sorts itself every time a new score comes in.

### trie (prefix tree)
**Meaning:** A tree where each edge represents a character and each path from the root spells a key prefix, so all keys sharing a prefix share a subtree. It allows lookups in time proportional to key length and is used for autocomplete, spell checking and routing tables.
**Usage:** "Load the product names into a trie so autocomplete can list matches as the user types."
**Related:** tree (data structure), code completion (autocomplete, IntelliSense), string matching (KMP, Boyer-Moore)
**Plain:** A tree for storing words where words that start the same share the same branch, making it fast to find all words with a given beginning.
**Simple:** Like a phone's predictive text: type "ca" and it instantly offers car, cat and cake.

### union-find (disjoint set union, DSU)
**Meaning:** A data structure that tracks elements partitioned into disjoint sets, supporting merging two sets and finding which set an element belongs to. With path compression and union by rank, operations take nearly constant amortized time; Kruskal's algorithm relies on it.
**Usage:** "Union-find tells us in constant time whether two pixels already belong to the same region."
**Related:** minimum spanning tree (MST, Kruskal's and Prim's algorithms), graph (data structure), strongly connected components (SCC)
**Plain:** A way of keeping track of which items belong to the same group, and quickly joining two groups together.
**Simple:** Like tracking families at a reunion: when two people marry, their whole families merge into one.

### AVL tree
**Meaning:** A self-balancing binary search tree that keeps the heights of every node's two subtrees within one of each other, rebalancing with rotations. It is more strictly balanced than a red-black tree, so lookups are slightly faster but updates do more work.
**Usage:** "The table is read-heavy, so an AVL tree's tighter balance pays off over a red-black tree."
**Related:** self-balancing tree (balanced BST), red-black tree, binary search tree (BST)
**Plain:** A sorted tree that keeps both sides of every branch almost exactly the same height, so finding anything stays quick.
**Simple:** Like a balance scale that you nudge back level every time something is added to either side.

### Fenwick tree (binary indexed tree, BIT)
**Meaning:** An array-based structure that maintains prefix sums so that both updating an element and querying the sum of a prefix take O(log n) time. It uses bit tricks on indices and is more compact than a segment tree.
**Usage:** "Use a Fenwick tree for the running totals; recomputing prefix sums after every update is too slow."
**Related:** segment tree, bit manipulation (bitwise operations, bitmask), dynamic array (vector, ArrayList)
**Plain:** A clever list that keeps running totals ready, so you can change a value and get the sum up to any point quickly.
**Simple:** Like a scoreboard that updates its running total instantly whenever any earlier score is corrected.

### gap buffer and rope (text buffer structures)
**Meaning:** Data structures for editing large text efficiently. A gap buffer keeps an empty gap at the cursor so nearby inserts are cheap; a rope stores text as a balanced tree of string pieces so inserts and deletes anywhere cost O(log n).
**Usage:** "The editor uses a rope, so pasting into the middle of a 100 MB file doesn't copy the whole thing."
**Related:** persistent data structure (immutable data structure), dynamic array (vector, ArrayList), tree (data structure)
**Plain:** Ways text editors store documents so that typing in the middle of a huge file stays quick, instead of shifting all the text each time.
**Simple:** Like leaving blank space in your notebook where you're writing, or keeping a long letter as separate pages you can slot in.

### interval tree
**Meaning:** A tree that stores intervals and efficiently finds all intervals overlapping a given point or range, usually in O(log n + k) for k results. It is used for scheduling, genome ranges and collision queries.
**Usage:** "Store the bookings in an interval tree so checking for overlaps doesn't scan every reservation."
**Related:** segment tree, binary search tree (BST), self-balancing tree (balanced BST)
**Plain:** A structure for storing time slots or ranges so you can quickly find every one that overlaps a given time.
**Simple:** A meeting room calendar that instantly tells you which bookings clash with 2 to 3 pm.

### open addressing (linear probing)
**Meaning:** A hash table collision strategy that stores all entries in the bucket array itself and, on collision, probes other slots in a fixed sequence, such as the next slot (linear probing). It is cache-friendly but needs a lower load factor and careful deletion.
**Usage:** "Our hash map uses open addressing with linear probing, so keep the load factor under 0.7."
**Related:** separate chaining, hash collision, load factor (hash table), hash table (hash map, dictionary)
**Plain:** A way a lookup table handles two items wanting the same slot: the newcomer simply tries the next free slot.
**Simple:** Like a car park where if your numbered space is taken, you park in the next empty one along.

### persistent data structure (immutable data structure)
**Meaning:** A data structure that keeps previous versions available after updates by creating new versions rather than modifying in place, sharing unchanged parts between versions. Functional languages and state managers rely on it for cheap snapshots and safe sharing.
**Usage:** "Because the state tree is a persistent data structure, undo is just keeping the old root."
**Related:** immutable, functional programming (FP), gap buffer and rope (text buffer structures)
**Plain:** A way of storing data where every change makes a new version while the old version stays intact, without copying everything.
**Simple:** Like tracing paper layers: add changes on a new sheet while the original drawing underneath stays untouched.

### segment tree
**Meaning:** A binary tree over array ranges where each node stores an aggregate, such as sum, min or max, of its segment. It answers range queries and point updates in O(log n), and with lazy propagation it also handles range updates.
**Usage:** "A segment tree gives us the minimum price over any time window in log time."
**Related:** Fenwick tree (binary indexed tree, BIT), interval tree, tree (data structure)
**Plain:** A structure that pre-computes summaries of chunks of a list, like totals or minimums, so questions about any stretch of the list are answered quickly.
**Simple:** Like a sports league table with weekly, monthly and season totals already added up.

### separate chaining
**Meaning:** A hash table collision strategy in which each bucket holds a list, or small tree, of all entries whose keys hash to it. It handles high load factors gracefully and makes deletion simple, at the cost of extra pointers.
**Usage:** "Java's HashMap uses separate chaining and turns long chains into trees."
**Related:** open addressing (linear probing), hash collision, load factor (hash table), linked list (singly, doubly linked list)
**Plain:** A way a lookup table handles several items wanting the same slot: the slot just keeps a small list of all of them.
**Simple:** Like a coat hook where several coats can hang on top of each other instead of needing a hook each.

### skip list
**Meaning:** A probabilistic data structure made of layered sorted linked lists, where higher layers skip over many elements to speed up search. It provides expected O(log n) search, insert and delete and is simpler to make concurrent than balanced trees; Redis sorted sets use one.
**Usage:** "The memtable is a skip list, so writes stay sorted and lock-free readers can scan it."
**Related:** linked list (singly, doubly linked list), sorted set (ordered map, TreeMap), randomized algorithm (Monte Carlo and Las Vegas algorithms)
**Plain:** A sorted list with extra shortcut lanes on top that let you jump far ahead, so finding an item takes only a few steps.
**Simple:** Like express and local trains: take the express to get close, then switch to the local for the exact stop.

### count-min sketch
**Meaning:** A probabilistic table of counters, updated through several hash functions, that estimates how often items occur in a stream. It can overestimate but never underestimate, and its memory is fixed.
**Usage:** "Find the hot keys with a count-min sketch, we can't keep a counter per key."
**Related:** bloom filter, hash collision, hash function, hot spot
**Plain:** A small table that estimates how often each thing has appeared.
**Simple:** Tally sheets shared by several names: a count may be too high, never too low.

### multiset (bag, counter)
**Meaning:** A collection like a set that also remembers how many times each element occurs. It is often built as a map from element to count.
**Usage:** "Two words are anagrams if their letters form the same multiset."
**Related:** set data structure, associative array, hash table, sorted set
**Plain:** A collection that keeps track of how many of each item it holds.
**Simple:** A fruit bowl: three apples and two pears, in no particular order.

### suffix array (suffix tree)
**Meaning:** An array of all suffix positions of a text in alphabetical order, which allows fast search for any substring. A suffix tree offers similar power with more memory.
**Usage:** "Index the genome with a suffix array so substring search doesn't scan it all."
**Related:** trie, string matching, binary search, longest common subsequence
**Plain:** A sorted list of all the endings of a text, used to find any piece quickly.
**Simple:** A book index that lists every point in the text where you could start reading.

### B-tree (B+ tree)
**Meaning:** A balanced search tree where each node holds many sorted keys, so the tree stays very shallow and needs few disk reads. In a B+ tree the records sit in linked leaf nodes, which makes range scans fast.
**Usage:** "The default index type is a B-tree, so range queries on dates are cheap."
**Related:** database index, DAG (directed acyclic graph), spatial index, LRU cache
**Plain:** A way of keeping sorted information so that any entry can be found in just a few steps, even among millions.
**Simple:** Signs in a large car park lead you to a level, then a row, then your space, without walking past every car.

### Bloom filter
**Meaning:** A compact probabilistic structure that answers whether an item might be in a set or is definitely not. It uses a bit array and several hash functions, allows false positives but no false negatives, and saves expensive lookups.
**Usage:** "A Bloom filter skips the disk read for keys that definitely aren't in that file."
**Related:** database index, checksum, key-value store, LRU cache
**Plain:** A tiny memory aid that can say "surely not there" or "maybe there", so the computer only searches when it has to.
**Simple:** A guest list by initials only: no "K" means Kim wasn't invited, while a "K" means you still have to check.

### ring buffer (circular buffer)
**Meaning:** A fixed-size array used as if its end connected to its start, with positions for writing and reading that wrap around. When full it either overwrites the oldest entry or refuses new ones, without allocating memory.
**Usage:** "Keep the last 500 log lines in a ring buffer and dump them on crash."
**Related:** buffer, FIFO queue (first in, first out), LRU cache, logging
**Plain:** A storage space of fixed size that starts over at the beginning when it reaches the end, replacing what is oldest.
**Simple:** A security camera that records over last week's footage once the disk is full.

### LRU cache (least recently used)
**Meaning:** A cache with limited size that, when full, removes the entry that has gone unused the longest. A common implementation combines a hash map with a linked list so lookups and updates take constant time.
**Usage:** "Wrap the thumbnail loader in an LRU cache with a few hundred entries."
**Related:** stale data, key-value store, ring buffer, buffer
**Plain:** A small quick store that throws out whatever you haven't touched for the longest time when it needs room.
**Simple:** A small desk holds five books. Bringing a sixth, you put back the one you haven't opened for the longest.

### DAG (directed acyclic graph)
**Meaning:** A graph whose connections have a direction and never form a loop. It models dependencies, so a valid order of steps can always be worked out, as in build systems, data pipelines and commit histories.
**Usage:** "The pipeline is a DAG, tests and lint run in parallel after the install step."
**Related:** nested data, topological sort, Merkle tree, batch processing
**Plain:** Points joined by one-way arrows where you can never follow the arrows back to where you started.
**Simple:** Getting dressed: socks before shoes, shirt before jacket, and no step ever requires one that comes after it.

### matrix (2D array, grid)
**Meaning:** Values arranged in rows and columns and accessed by two indexes, often stored as one continuous block of memory row by row or column by column. Used for tables, images, game boards and math.
**Usage:** "The seating plan is just a 2D array, row first, then seat."
**Related:** sparse vs dense data, index out of range, database table, buffer
**Plain:** A grid of values where each spot is found by its row and column.
**Simple:** A chessboard: "row 2, column 5" points to exactly one square.

### buffer
**Meaning:** A region of memory that holds data temporarily while it moves between parts that work at different speeds or in different chunk sizes, such as a program and a disk. Writing past its end is a serious bug.
**Usage:** "The output is still in the buffer, flush it before the process exits."
**Related:** ring buffer, out of memory error (OOM), stream processing, FIFO queue (first in, first out)
**Plain:** A waiting area for information that is on its way from one place to another.
**Simple:** A laundry basket collects clothes until there are enough for one wash.

### Merkle tree (hash tree)
**Meaning:** A tree where each leaf is the hash of a data block and each parent is the hash of its children. One root hash covers everything, and differences or membership can be checked by following only a few branches.
**Usage:** "Git compares trees by hash, that's the Merkle tree idea, so unchanged folders are skipped."
**Related:** checksum, DAG (directed acyclic graph), data integrity, B-tree (B+ tree)
**Plain:** A layered set of fingerprints where one top fingerprint shows whether anything underneath has changed.
**Simple:** Each box in a warehouse has a seal, each shelf a seal made from its boxes. If the room's seal differs, you follow the mismatch down.

### spatial index (quadtree, R-tree)
**Meaning:** A structure that organizes points or shapes by location so that "what is near here" or "what overlaps this area" can be answered without checking everything. A quadtree keeps splitting space into four parts, an R-tree groups nearby bounding boxes.
**Usage:** "Finding shops within two kilometers needs a spatial index, not a full table scan."
**Related:** database index, B-tree (B+ tree), matrix, DAG (directed acyclic graph)
**Plain:** A way of sorting things by where they are so nearby ones can be found fast.
**Simple:** To find a café near you, you look only at your part of the town map, not at every café in the country.

### nested data (nested object)
**Meaning:** Data where objects or lists contain further objects or lists, as in a JSON document with an order holding several items, each with its own fields. Deep nesting makes access, validation and updates more awkward.
**Usage:** "The city is nested three levels down, check each level before you read it."
**Related:** NoSQL database, data transfer object (DTO), key error (missing key), data model
**Plain:** Information packed inside other information, in layers.
**Simple:** A moving box holds a toolbox, and the toolbox holds a tin of screws.

### sparse vs dense data
**Meaning:** Dense data has a value in most positions, sparse data is mostly empty or zero. Sparse data is often stored as only the filled entries with their positions, which saves memory but changes how it is accessed.
**Usage:** "The user-by-product grid is 99 percent empty, store it sparse."
**Related:** matrix, compression, key-value store, big data
**Plain:** Some collections are nearly full, others are mostly blank. For mostly blank ones it is smarter to note only what is there.
**Simple:** Instead of listing all 365 days with "no birthday", your calendar only marks the few days that have one.
