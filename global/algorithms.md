# Algorithms

Classic algorithms and complexity terms every developer meets.

### algorithm
**Meaning:** A finite, well-defined sequence of steps that solves a problem or computes a result from given inputs. Algorithms are compared by correctness and by how their time and memory costs grow with input size.
**Usage:** "The algorithm is fine for a hundred items, but it's quadratic, so it'll crawl at a million."
**Related:** Big O notation (asymptotic complexity), data structure, time complexity
**Plain:** A clear list of steps that solves a problem, which a computer can follow exactly every time.
**Simple:** A recipe: follow the steps in order with the right ingredients and you always get the cake.

### Big O notation (asymptotic complexity)
**Meaning:** Notation describing an upper bound on how an algorithm's time or memory grows as input size n grows, ignoring constants, such as O(1), O(log n), O(n) and O(n²). It is used to compare scalability.
**Usage:** "That lookup is O(n) inside an O(n) loop, so the whole thing is O(n squared)."
**Related:** time complexity, space complexity, worst-case complexity (best case, average case)
**Plain:** A short way to say how much slower a program gets as you give it more data, like 'twice the data, twice the time'.
**Simple:** Finding a name in a shuffled pile takes longer the bigger the pile; in a sorted phone book it barely does.

### binary search
**Meaning:** A search over a sorted sequence that compares the target to the middle element and discards the half that cannot contain it, repeating until found or empty. It runs in O(log n) time.
**Usage:** "The timestamps are sorted, so use binary search instead of scanning the whole array."
**Related:** Big O notation (asymptotic complexity), sorting algorithm, divide and conquer, git bisect
**Plain:** A fast way to find something in a sorted list by checking the middle, throwing away the half it can't be in, and repeating.
**Simple:** Guessing a number from 1 to 100 by asking 'higher or lower?' and always guessing the middle.

### bit manipulation (bitwise operations, bitmask)
**Meaning:** Operating directly on the binary bits of integers with AND, OR, XOR, NOT and shifts. Bitmasks pack many boolean flags into one integer, enabling compact storage and fast tests like layer masks and permission sets.
**Usage:** "The collision layers are a bitmask, so check them with a bitwise AND instead of a list."
**Related:** bit and byte, binary and hexadecimal (number bases), Boolean logic (AND, OR, NOT, XOR)
**Plain:** Working with the individual on/off switches inside a number, for example to store many yes-or-no settings in one small number.
**Simple:** A row of light switches where each switch means one setting; you can read or flip them all at once.

### breadth-first search (BFS)
**Meaning:** A graph or tree traversal that visits all neighbours at the current distance before moving further out, using a queue. On unweighted graphs it finds the shortest path in number of edges.
**Usage:** "Use BFS from the player's tile to get the fewest moves to every reachable cell."
**Related:** depth-first search (DFS), FIFO queue (first in, first out), graph (data structure), Dijkstra's Algorithm
**Plain:** A way of exploring connected things by checking everything one step away first, then two steps away, and so on.
**Simple:** Ripples from a stone in a pond reach all close spots first, then spread outward ring by ring.

### depth-first search (DFS)
**Meaning:** A graph or tree traversal that follows one path as deep as possible before backtracking to try the next branch, using recursion or an explicit stack. It underlies cycle detection, topological sort and maze solving.
**Usage:** "Run a DFS over the dependency graph and flag any node you revisit while it's still on the stack."
**Related:** breadth-first search (BFS), stack data structure (LIFO), recursion, topological sort
**Plain:** A way of exploring connected things by going as far as possible down one path, then stepping back to try the next path.
**Simple:** Exploring a maze by always following one corridor to its end before going back to the last junction.

### divide and conquer
**Meaning:** An algorithm design strategy that splits a problem into smaller independent subproblems of the same kind, solves them recursively, and combines their results. Merge sort, quicksort and binary search follow it.
**Usage:** "Divide and conquer the image: process each quadrant separately and stitch the results."
**Related:** recursion, merge sort, quicksort, dynamic programming (DP)
**Plain:** Solving a big problem by breaking it into smaller pieces of the same kind, solving those, and putting the answers together.
**Simple:** Sorting a huge stack of exam papers by splitting it among friends, then merging their sorted piles.

### dynamic programming (DP)
**Meaning:** A technique for problems with overlapping subproblems and optimal substructure, where each subproblem is solved once and its result stored in a table or cache. It turns exponential recursion into polynomial time, as in edit distance or knapsack.
**Usage:** "The naive recursion is exponential; with dynamic programming it's a simple 2D table."
**Related:** memoization, recursion, greedy algorithm, divide and conquer
**Plain:** Solving a problem by remembering answers to the small parts you've already worked out, so you never work them out twice.
**Simple:** Counting stairs climbed: write down the total at each landing instead of recounting from the bottom every time.

### greedy algorithm
**Meaning:** An algorithm that makes the locally best choice at each step without revisiting earlier choices. It is fast and simple, and optimal only for problems with the right structure, such as minimum spanning trees or coin systems like standard currency.
**Usage:** "A greedy pass gives a decent packing quickly, but it's not guaranteed optimal."
**Related:** dynamic programming (DP), algorithm, Dijkstra's Algorithm
**Plain:** A method that always grabs the best-looking option right now, hoping that adds up to the best overall result.
**Simple:** Giving change by always handing over the biggest coin that still fits the remaining amount.

### merge sort
**Meaning:** A stable divide-and-conquer sorting algorithm that splits the list in halves, sorts each recursively and merges the sorted halves. It runs in O(n log n) in all cases and needs O(n) extra memory.
**Usage:** "We need a stable sort here, so merge sort keeps equal scores in their original order."
**Related:** quicksort, sorting algorithm, divide and conquer
**Plain:** A way to sort a list by cutting it in half again and again, sorting the small pieces, then zipping the pieces back together in order.
**Simple:** Two people each sort half a deck of cards, then combine by always taking the smaller top card.

### quicksort
**Meaning:** A divide-and-conquer sorting algorithm that picks a pivot, partitions elements into those smaller and larger than it, and sorts each side recursively. It averages O(n log n), sorts in place, and degrades to O(n²) with bad pivots.
**Usage:** "The standard library sort is an introsort: quicksort that falls back to heapsort on bad inputs."
**Related:** merge sort, sorting algorithm, divide and conquer
**Plain:** A fast way to sort a list by picking one item, moving smaller ones to its left and bigger ones to its right, then repeating on each side.
**Simple:** Lining up kids by height: pick one child, send shorter kids left, taller right, then do the same in each group.

### recursion (recursive function)
**Meaning:** A technique where a function solves a problem by calling itself on smaller inputs until it reaches a base case that is solved directly. Each call uses a stack frame, so very deep recursion can overflow the stack.
**Usage:** "The recursion has no base case for empty folders, so it never stops and blows the stack."
**Related:** stack overflow (crash), divide and conquer, tree traversal (pre-order, in-order, post-order)
**Plain:** When a piece of code solves a problem by handing a smaller version of the same problem to itself, until the problem is tiny enough to answer directly.
**Simple:** Russian nesting dolls: open each doll to find a smaller one, until you reach the smallest solid one.

### sorting algorithm
**Meaning:** An algorithm that arranges elements in order by comparing them or by their keys. Choices differ in time complexity, memory use, stability and behaviour on nearly sorted data, such as quicksort, merge sort, heapsort and radix sort.
**Usage:** "For a few dozen nearly sorted items, insertion sort beats any fancy sorting algorithm."
**Related:** merge sort, quicksort, Big O notation (asymptotic complexity), stable sort
**Plain:** A method a computer follows to put a list of things in order, such as smallest to biggest or A to Z.
**Simple:** The different ways people sort a hand of playing cards, each faster or slower depending on the hand.

### space complexity
**Meaning:** A measure of how much memory an algorithm needs as a function of input size, usually in Big O notation and often counting only extra (auxiliary) memory beyond the input.
**Usage:** "It's fast, but the space complexity is O(n squared), so it won't fit for large meshes."
**Related:** time complexity, Big O notation (asymptotic complexity), dynamic programming (DP)
**Plain:** How much extra memory a method needs as the amount of data it handles grows.
**Simple:** Sorting papers on your desk versus needing a second desk as big as the pile to sort them.

### time complexity
**Meaning:** A measure of how the number of steps an algorithm takes grows with input size, usually expressed in Big O notation. It predicts scalability independently of hardware and constant factors.
**Usage:** "Two nested loops over all entities gives quadratic time complexity; use a spatial grid instead."
**Related:** space complexity, Big O notation (asymptotic complexity), worst-case complexity (best case, average case)
**Plain:** How much longer a method takes as the amount of data grows, described in a general way instead of in seconds.
**Simple:** Shaking hands with every guest grows fast as a party grows; waving once to the room does not.

### topological sort
**Meaning:** An ordering of the nodes of a directed acyclic graph so that every edge points from an earlier node to a later one. It schedules tasks with dependencies, such as build steps or package installs, and fails if a cycle exists.
**Usage:** "The build system does a topological sort of the targets so libraries compile before the apps that link them."
**Related:** directed acyclic graph (DAG), depth-first search (DFS), build graph (dependency graph)
**Plain:** Putting tasks in an order where everything comes after the things it depends on.
**Simple:** Getting dressed: socks before shoes, underwear before trousers, but shirt and socks in any order.

### worst-case complexity (best case, average case)
**Meaning:** The cost of an algorithm on its most favourable, typical and least favourable inputs of a given size. Quicksort, for example, is O(n log n) on average but O(n²) in the worst case.
**Usage:** "Average case is fine, but an attacker can force the worst case on this hash table."
**Related:** Big O notation (asymptotic complexity), time complexity, quicksort
**Plain:** How fast a method runs when the data is lucky, ordinary, or as unlucky as possible.
**Simple:** Finding your keys: in the first pocket you check (best), halfway through (average), or in the very last place (worst).

### base case (recursion termination)
**Meaning:** The condition in a recursive function or definition that returns a result directly without recursing further. Every recursive call must move toward a base case, or the recursion never ends and overflows the stack.
**Usage:** "The function blows the stack on empty lists because the base case only checks for length one."
**Related:** recursion (recursive function), stack overflow (crash), divide and conquer
**Plain:** The simplest situation in a process that repeats itself, where the answer is known right away and the repetition stops.
**Simple:** Counting down stairs: each step you go one lower, and when you reach the ground floor you stop.

### bubble sort
**Meaning:** A simple sorting algorithm that repeatedly walks through a list and swaps adjacent elements that are out of order until no swaps are needed. It runs in O(n^2) time and is used mainly for teaching.
**Usage:** "Bubble sort is fine for the interview warm-up, but never ship it for real data."
**Related:** sorting algorithm, insertion sort, quadratic time (O(n^2)), quicksort
**Plain:** A basic way to sort a list by comparing neighbouring items and swapping them when they are in the wrong order, over and over. It is easy to understand but slow for long lists.
**Simple:** Like lining up kids by height by letting any neighbours swap places until nobody needs to move.

### comparator (comparison function)
**Meaning:** A function that takes two elements and returns whether the first is less than, equal to or greater than the second, usually as a negative, zero or positive number. Sorting and ordered collections use it to define custom orderings.
**Usage:** "Pass a comparator that sorts by last name, then by first name when last names match."
**Related:** sorting algorithm, stable sort, sorted set (ordered map, TreeMap)
**Plain:** A small rule you give a program that says which of two items should come first. The program uses it to put a whole list in order.
**Simple:** Like telling a helper "put the older photo first" so they can sort a whole box of photos.

### cycle detection (Floyd's tortoise and hare)
**Meaning:** Determining whether a linked list, graph or iterated function contains a loop. Common methods are DFS with a recursion stack for graphs and Floyd's two-pointer tortoise-and-hare algorithm for linked lists, which uses constant memory.
**Usage:** "Run cycle detection on the dependency graph before building, or the scheduler hangs."
**Related:** depth-first search (DFS), linked list (singly, doubly linked list), topological sort, two pointers technique
**Plain:** Checking whether following links or steps can bring you back to where you already were, going round in a circle forever.
**Simple:** Two runners on a track, one fast and one slow: if the fast one ever laps the slow one, the track is a loop.

### edit distance (Levenshtein distance)
**Meaning:** The minimum number of single-character insertions, deletions and substitutions needed to turn one string into another, usually computed with dynamic programming in O(m*n) time. It powers spell checkers, fuzzy search and "did you mean" suggestions.
**Usage:** "Suggest commands within an edit distance of two, so 'comit' maps to 'commit'."
**Related:** dynamic programming (DP), longest common subsequence (LCS), code completion (autocomplete, IntelliSense)
**Plain:** A count of how many single-letter changes it takes to turn one word into another. Small numbers mean the words are very similar.
**Simple:** Turning "cat" into "cut" takes one change, so their distance is one; a spell checker suggests words that are close.

### heapsort
**Meaning:** A comparison sort that builds a binary heap from the array and repeatedly moves the largest element to the end. It runs in O(n log n) time in all cases and sorts in place, but it is not stable.
**Usage:** "Introsort falls back to heapsort when quicksort recursion gets too deep, so the worst case stays n log n."
**Related:** binary heap (min-heap, max-heap), sorting algorithm, stable sort, quicksort
**Plain:** A way to sort a list by first arranging it into a special pile where the biggest item is always on top, then taking the top item off again and again.
**Simple:** Like a contest where the winner of each round steps out, so the remaining players compete again until everyone is ranked.

### insertion sort
**Meaning:** A simple sort that builds a sorted prefix one element at a time, shifting larger elements right to insert each new one in place. It is O(n^2) in general but very fast on small or nearly sorted inputs, so hybrid sorts use it for short runs.
**Usage:** "Below sixteen elements the library switches to insertion sort; it beats quicksort there."
**Related:** sorting algorithm, bubble sort, stable sort, merge sort
**Plain:** A way of sorting where you take items one at a time and slide each into its right place among the ones already sorted. It is quick for short or nearly sorted lists.
**Simple:** Like sorting playing cards in your hand: pick up each new card and slip it into the right spot.

### linear search (sequential search)
**Meaning:** Checking each element of a collection in order until the target is found or the end is reached. It needs no sorting or index and takes O(n) time, which is fine for small collections.
**Usage:** "The list never has more than twenty items, so a linear search is simpler than building a map."
**Related:** binary search, time complexity, hash table (hash map, dictionary)
**Plain:** Looking through items one by one, from start to finish, until you find what you want.
**Simple:** Searching for your keys by checking every pocket in turn until you feel them.

### logarithmic time (O(log n))
**Meaning:** A cost that grows with the logarithm of input size, so doubling the input adds only one step. Binary search and balanced tree lookups are logarithmic because each step halves the remaining problem.
**Usage:** "Lookups are logarithmic, so going from a million to a billion keys only adds about ten steps."
**Related:** Big O notation (asymptotic complexity), binary search, time complexity, quadratic time (O(n^2))
**Plain:** Work that barely grows when the data gets bigger, because each step throws away half of what is left to check.
**Simple:** Guessing a number from one to a thousand by asking "higher or lower?" takes at most ten questions.

### minimum spanning tree (MST, Kruskal's and Prim's algorithms)
**Meaning:** A subset of edges that connects all vertices of a weighted, undirected graph with the smallest possible total weight and no cycles. Kruskal's algorithm adds cheapest edges using union-find; Prim's grows one tree from a start vertex using a priority queue.
**Usage:** "Compute a minimum spanning tree over the sites to find the cheapest cable layout."
**Related:** union-find (disjoint set union, DSU), greedy algorithm, graph (data structure), priority queue
**Plain:** The cheapest set of connections that links every point in a network together, without any unnecessary loops.
**Simple:** Connecting several villages with roads using the least total road length, so every village can reach every other.

### modular arithmetic (modulo, mod)
**Meaning:** Arithmetic in which numbers wrap around after reaching a fixed modulus, so the result is the remainder after division. It is used in hashing, ring buffers, checksums, cryptography and clock-style calculations; note that languages differ on the sign of negative remainders.
**Usage:** "Index the ring buffer with i mod capacity so it wraps back to zero."
**Related:** hash function, Ring buffer (circular buffer), Boolean logic (AND, OR, NOT, XOR)
**Plain:** Counting that wraps back to zero after reaching a set number, keeping only the remainder after dividing.
**Simple:** On a clock, three hours after eleven is two, not fourteen, because the count wraps around at twelve.

### NP-complete and NP-hard (P vs NP)
**Meaning:** Complexity classes of hard problems for which no polynomial-time algorithm is known. NP-complete problems, such as SAT, have quickly checkable solutions and every NP problem reduces to them; NP-hard problems are at least that hard. Whether P equals NP remains unsolved.
**Usage:** "Optimal shift scheduling is NP-hard, so we use a heuristic that's good enough."
**Related:** approximation algorithm, Big O notation (asymptotic complexity), time complexity
**Plain:** Labels for very hard problems. For many of them a proposed answer is easy to check, but nobody knows a fast way to find the best answer as the problem gets big.
**Simple:** Checking a finished jigsaw is quick, but solving a huge one takes ages, and nobody has found a reliably fast method.

### quadratic time (O(n^2))
**Meaning:** A cost that grows with the square of input size, so doubling the input quadruples the work. It typically comes from nested loops over the same data and becomes a performance problem as inputs grow.
**Usage:** "The dedup step is quadratic because it compares every pair; a hash set makes it linear."
**Related:** Big O notation (asymptotic complexity), time complexity, logarithmic time (O(log n)), bubble sort
**Plain:** Work that grows very fast as data grows: twice as many items means about four times as much work.
**Simple:** Everyone at a party shaking hands with everyone else: double the guests and you get roughly four times the handshakes.

### radix sort and counting sort
**Meaning:** Non-comparison sorts for integers or fixed-length keys. Counting sort tallies how often each key value occurs and places items by those counts; radix sort applies a stable counting pass digit by digit. They run in linear time when the key range or key length is small.
**Usage:** "Radix sort the 32-bit keys in four byte-sized passes; it beats comparison sorts at this size."
**Related:** sorting algorithm, stable sort, time complexity
**Plain:** Ways to sort numbers without comparing them to each other, by putting them into buckets based on their digits or values.
**Simple:** Sorting mail by postcode: first into piles by the last digit, then restack and repeat for each earlier digit.

### shortest path problem
**Meaning:** Finding the path of minimum total edge weight between nodes in a graph. BFS solves it for unweighted graphs, Dijkstra's algorithm for non-negative weights, Bellman-Ford with negative weights, and Floyd-Warshall for all pairs.
**Usage:** "Routing is a shortest path problem over the road graph, with travel time as the edge weight."
**Related:** Dijkstra's Algorithm, Bellman-Ford algorithm, breadth-first search (BFS), A* (A-star)
**Plain:** Finding the cheapest or quickest way to get from one point to another through a network of connections.
**Simple:** A map app finding the fastest route home from all the possible roads.

### stable sort
**Meaning:** A sort that preserves the original relative order of elements that compare equal. Stability lets you sort by one key and then another, as when sorting by date and then by customer keeps dates ordered within each customer.
**Usage:** "Use a stable sort so rows with the same priority stay in arrival order."
**Related:** sorting algorithm, merge sort, comparator (comparison function), insertion sort
**Plain:** A way of sorting that keeps tied items in the same order they started in.
**Simple:** Sorting a queue by ticket type while people with the same ticket keep their original places in line.

### approximation algorithm
**Meaning:** An algorithm for a hard optimization problem that runs in polynomial time and guarantees a result within a proven factor of optimal, such as at most twice the best cost. It trades exactness for speed on NP-hard problems.
**Usage:** "Exact bin packing is too slow, so we use a greedy approximation algorithm within about 22 percent of optimal."
**Related:** NP-complete and NP-hard (P vs NP), greedy algorithm, heuristic
**Plain:** A fast method for a very hard problem that does not always find the best answer, but is proven never to be worse than a known amount.
**Simple:** Packing a car quickly with a simple rule that is guaranteed never to need more than twice as many trips.

### Bellman-Ford algorithm
**Meaning:** A single-source shortest path algorithm that relaxes every edge V-1 times, running in O(V*E). Unlike Dijkstra's algorithm it handles negative edge weights and can detect negative cycles; distance-vector routing protocols build on the same idea.
**Usage:** "Exchange rates give negative log weights, so run Bellman-Ford to find arbitrage cycles."
**Related:** shortest path problem, Dijkstra's Algorithm, Floyd-Warshall algorithm
**Plain:** A method for finding the cheapest routes from one starting point to every other point, even when some connections reduce the total cost.
**Simple:** Like repeatedly asking every neighbour "do you know a cheaper way there?" until nobody can improve any route.

### Big Theta and Big Omega (Θ, Ω notation)
**Meaning:** Asymptotic notations complementing Big O: Big Omega gives a lower bound on growth, and Big Theta a tight bound where upper and lower bounds match. Saying merge sort is Θ(n log n) means it is never asymptotically faster or slower than that.
**Usage:** "Technically comparison sorting is Omega of n log n, so no comparison sort can beat it."
**Related:** Big O notation (asymptotic complexity), time complexity, worst-case complexity (best case, average case)
**Plain:** Ways to describe how a program's work grows with data: one gives the least it will ever need, and one gives an exact match of growth from both sides.
**Simple:** Saying a trip takes "at least an hour" is a lower bound; "exactly about an hour" is a tight bound.

### diff algorithm (Myers diff)
**Meaning:** An algorithm that computes a minimal set of insertions and deletions turning one sequence of lines into another. Myers' O(ND) algorithm is Git's default; patience and histogram variants often produce more readable diffs for code.
**Usage:** "Switch Git to the histogram diff algorithm; Myers keeps matching stray closing braces."
**Related:** diff (unified diff), longest common subsequence (LCS), edit distance (Levenshtein distance), hunk (diff hunk)
**Plain:** The method a tool uses to work out the fewest changes that turn one version of a file into another, so it can show what was added and removed.
**Simple:** Like comparing two versions of a recipe and marking only the lines that were crossed out or newly written in.

### flood fill
**Meaning:** An algorithm that finds or recolors all cells connected to a starting cell that share a property, such as the same color, using BFS, DFS or scanline methods. It drives paint-bucket tools, region labeling and game map logic.
**Usage:** "Flood fill from the player's tile to find every room reachable without opening a door."
**Related:** breadth-first search (BFS), depth-first search (DFS), strongly connected components (SCC)
**Plain:** A method that starts at one spot and spreads to every neighbouring spot that matches, until the whole connected area is covered.
**Simple:** The paint-bucket tool: click inside a shape and the colour spreads until it hits the outline.

### Floyd-Warshall algorithm
**Meaning:** A dynamic programming algorithm that computes shortest paths between all pairs of vertices in O(V^3) time by successively allowing each vertex as an intermediate stop. It handles negative edges but not negative cycles and suits small dense graphs.
**Usage:** "With only 300 nodes, Floyd-Warshall precomputes the whole distance table in a blink."
**Related:** shortest path problem, dynamic programming (DP), Bellman-Ford algorithm, adjacency matrix
**Plain:** A method that works out the shortest route between every pair of points in a network at once.
**Simple:** Like building the distance chart in a road atlas that lists how far every city is from every other city.

### longest common subsequence (LCS)
**Meaning:** The longest sequence of elements that appears in the same order, not necessarily contiguously, in two sequences. It is a classic dynamic programming problem solved in O(m*n) time and underlies line-based diff tools.
**Usage:** "The diff keeps the longest common subsequence of lines and marks everything else as added or removed."
**Related:** dynamic programming (DP), diff algorithm (Myers diff), edit distance (Levenshtein distance)
**Plain:** The longest chain of items that both lists share in the same order, even if other items sit between them.
**Simple:** "ABCDE" and "ACE-B" share "ACE": the letters appear in both, in the same order, with gaps allowed.

### randomized algorithm (Monte Carlo and Las Vegas algorithms)
**Meaning:** An algorithm that uses random choices during execution. Las Vegas algorithms, like randomized quicksort, always return a correct answer with random running time; Monte Carlo algorithms, like Miller-Rabin primality tests, run in bounded time but may be wrong with small probability.
**Usage:** "Pick the pivot at random; it makes quicksort's worst case practically impossible on adversarial input."
**Related:** pseudo-random number generator (PRNG), quicksort, reservoir sampling
**Plain:** A method that makes some choices at random to work faster or more simply. Some versions are always right but vary in speed; others are fast but might rarely be wrong.
**Simple:** Finding a free seat in a cinema by checking random rows instead of starting at the front every time.

### reservoir sampling
**Meaning:** A streaming algorithm that keeps a uniform random sample of k items from a sequence of unknown or huge length in one pass and O(k) memory. Each new item i replaces a random reservoir slot with probability k/i.
**Usage:** "Use reservoir sampling to keep 1,000 representative log lines without knowing how many arrive today."
**Related:** randomized algorithm (Monte Carlo and Las Vegas algorithms), Streaming (stream processing), pseudo-random number generator (PRNG)
**Plain:** A way to pick a fair random handful from a long stream of items, when you do not know how many will come and cannot keep them all.
**Simple:** Keeping ten raffle tickets from an endless queue, swapping one out at random as each new ticket arrives, so every ticket has an equal chance.

### Fisher-Yates shuffle (Knuth shuffle)
**Meaning:** An algorithm that produces an unbiased random permutation in place in O(n) by walking the array and swapping each element with a randomly chosen one from the not-yet-shuffled part. Naive shuffles that swap with any position are subtly biased.
**Usage:** "Don't sort by a random comparator to shuffle; use Fisher-Yates so every order is equally likely."
**Related:** pseudo-random number generator (PRNG), randomized algorithm (Monte Carlo and Las Vegas algorithms), shuffle bag (random bag, bag randomizer)
**Plain:** A fair way to mix a list into random order, where every possible order is equally likely.
**Simple:** Drawing names from a hat one at a time and lining them up in the order they come out.

### string matching (KMP, Boyer-Moore)
**Meaning:** Algorithms that find occurrences of a pattern inside a text faster than checking every position naively. Knuth-Morris-Pratt uses a prefix table to avoid re-scanning; Boyer-Moore compares from the pattern's end and skips ahead, which grep-like tools exploit.
**Usage:** "Searching a gigabyte log for a long literal is quick because the tool uses Boyer-Moore-style skipping."
**Related:** regular expression (regex), linear search (sequential search), trie (prefix tree)
**Plain:** Methods for quickly finding a word or phrase inside a long piece of text, using tricks to skip parts that cannot match.
**Simple:** Scanning a book for a word by jumping ahead whenever the letter you see can't be part of it.

### strongly connected components (SCC)
**Meaning:** Maximal groups of vertices in a directed graph where every vertex can reach every other. Tarjan's and Kosaraju's algorithms find them in linear time; collapsing them yields a DAG, useful for dependency cycles and compiler analysis.
**Usage:** "Each strongly connected component in the import graph is a cycle of modules that must build together."
**Related:** directed vs undirected graph (weighted graph), DAG (directed acyclic graph), depth-first search (DFS), cycle detection (Floyd's tortoise and hare)
**Plain:** Groups of points in a one-way network where you can travel from any point in the group to any other and back again.
**Simple:** A set of one-way streets where you can drive from any corner to any other corner in the set and return.

### two pointers technique
**Meaning:** An algorithmic pattern that walks a sequence with two indices, either from both ends toward each other or one trailing the other, to solve problems in O(n) that a nested loop would solve in O(n^2). Common uses are pair sums in sorted arrays and in-place deduplication.
**Usage:** "The array is sorted, so use two pointers from each end to find the pair that sums to the target."
**Related:** quadratic time (O(n^2)), cycle detection (Floyd's tortoise and hare), binary search
**Plain:** A trick for scanning a list with two markers at once, moving them toward each other or one behind the other, so you check it in a single pass.
**Simple:** Two people searching a long shelf from opposite ends, meeting in the middle.

### backtracking (backtracking algorithm)
**Meaning:** A search technique that builds a solution step by step and undoes the last step as soon as it cannot lead to a valid result. It solves puzzles such as Sudoku, but the worst case is often exponential.
**Usage:** "Use backtracking for the seating plan and prune as soon as two rivals sit together."
**Related:** depth-first search, recursion, brute-force search, NP-complete and NP-hard
**Plain:** Trying a path, and going back one step when it turns out wrong.
**Simple:** Walking a maze with chalk: dead end, back to the last corner, try the next way.

### sliding window technique
**Meaning:** An algorithm pattern that moves a range over a sequence and updates the result with what enters and leaves, instead of recomputing it. It turns many nested loops over subarrays into one linear pass.
**Usage:** "Find the longest substring without repeats with a sliding window, not two loops."
**Related:** two pointers technique, linear time, prefix sum array, dynamic programming
**Plain:** Looking at a list through a moving frame and only updating what changes.
**Simple:** A train window: each second a little scenery enters and a little leaves.

### prefix sum array (cumulative sum)
**Meaning:** An array in which each entry holds the sum of all elements up to that position. After one pass, the sum of any range is a single subtraction, as long as the data does not change.
**Usage:** "Build prefix sums once and every date range total is instant."
**Related:** parallel prefix sum, Fenwick tree, sliding window technique, linear time
**Plain:** A list of running totals that makes any partial sum quick to find.
**Simple:** Milestones on a road: subtract two of them to get the distance between.

### brute-force search (exhaustive search)
**Meaning:** Solving a problem by trying every possible candidate. It is simple and correct and useful as a reference for checking a faster version, but quickly becomes infeasible as input grows.
**Usage:** "Write the brute-force search first and test the fast version against it."
**Related:** backtracking, exponential time, oracle, heuristic algorithm
**Plain:** Trying every possibility until one works.
**Simple:** Trying every key on the ring until the door opens.

### heuristic algorithm (rule of thumb)
**Meaning:** A method that finds a good enough answer quickly without a guarantee that it is the best. An approximation algorithm, in contrast, comes with a proven bound on how far off it can be.
**Usage:** "An exact route takes hours, a heuristic gets within a few percent in a second."
**Related:** approximation algorithm, greedy algorithm, brute-force search, travelling salesman problem
**Plain:** A smart shortcut that usually gives a good answer, but not always the best.
**Simple:** Joining the shortest supermarket queue: usually right, never certain.

### constant time (O(1))
**Meaning:** Running time that does not grow with the size of the input, such as reading an array element by index. It says nothing about how long that fixed time is.
**Usage:** "The lookup is constant time, but it's a network call, so batch it."
**Related:** Big O notation, logarithmic time, linear time, hash table
**Plain:** A job that takes the same time however much data there is.
**Simple:** Opening a book at a numbered page mark takes the same time in a thin or thick book.

### linear time (O(n))
**Meaning:** Running time that grows in proportion to the input: twice the data takes about twice as long. It is the best possible when every element has to be looked at.
**Usage:** "The scan is linear time, fine for a thousand rows, not for a billion."
**Related:** Big O notation, linear search, constant time, quadratic time
**Plain:** A job that takes twice as long with twice as much data.
**Simple:** Reading a stack of letters: each one adds the same few minutes.

### exponential time (O(2^n))
**Meaning:** Running time that multiplies with each additional input element, as when trying every subset of a set. Small inputs work, and somewhat larger ones take impractically long.
**Usage:** "Trying all combinations is exponential time, at eighty items it won't finish in our lifetime."
**Related:** brute-force search, NP-complete and NP-hard, dynamic programming, Big O notation
**Plain:** A job that gets twice as long with every single item you add.
**Simple:** Folding paper: each fold doubles the thickness, and soon it can't be done.

### selection sort
**Meaning:** A simple sorting algorithm that repeatedly finds the smallest remaining element and swaps it into place. It always needs quadratic time but makes few swaps.
**Usage:** "Selection sort is fine for explaining sorting, use the library in real code."
**Related:** insertion sort, bubble sort, quadratic time, stable sort
**Plain:** Sorting by picking out the smallest item again and again.
**Simple:** Lining up children by height by calling out the shortest one left each time.

### quickselect (k-th smallest element)
**Meaning:** An algorithm that finds the k-th smallest element by partitioning as in quicksort but continuing in only one side. It takes linear time on average, so a median does not require a full sort.
**Usage:** "You only need the median, use quickselect instead of sorting it all."
**Related:** quicksort, linear time, percentile, divide and conquer
**Plain:** A quick way to find, say, the middle value without sorting everything.
**Simple:** Finding the tenth tallest person by splitting the crowd and ignoring the wrong half.

### Timsort
**Meaning:** A stable sorting algorithm that finds already ordered runs in the data and merges them, combining insertion sort and merge sort. It was written for Python, which since version 3.11 uses a refined merge order called Powersort, and Java uses it for sorting objects.
**Usage:** "Appending and re-sorting is cheap here, Timsort exploits the ordered part."
**Related:** merge sort, insertion sort, stable sort, sorting algorithm
**Plain:** A sorting method that takes advantage of parts that are already in order.
**Simple:** Merging a few already sorted piles of cards instead of shuffling and starting over.

### Euclidean algorithm (greatest common divisor, GCD)
**Meaning:** An ancient method for finding the greatest common divisor of two numbers by repeatedly replacing the larger with the remainder of dividing it by the smaller. It is fast even for huge numbers.
**Usage:** "Reduce the aspect ratio with the Euclidean algorithm, 1920 by 1080 gives 16 by 9."
**Related:** modular arithmetic, recursion, sieve of Eratosthenes, logarithmic time
**Plain:** A quick way to find the largest number that divides two others evenly.
**Simple:** Finding the biggest square tile that covers a floor without cutting any.

### sieve of Eratosthenes (prime sieve)
**Meaning:** An algorithm that finds all primes up to a limit by crossing out the multiples of each prime in turn. It is much faster than testing every number separately but needs memory for the whole range.
**Usage:** "Precompute primes up to a million with a sieve of Eratosthenes at startup."
**Related:** Euclidean algorithm, bitset, modular arithmetic, time complexity
**Plain:** Finding prime numbers by crossing out all multiples on a list.
**Simple:** Striking every second, third and fifth seat off a plan until only the odd ones out remain.

### knapsack problem
**Meaning:** The problem of choosing items with given weights and values so that total value is highest without exceeding a capacity. The 0/1 version is NP-hard, yet dynamic programming handles moderate capacities well.
**Usage:** "Picking features for a fixed budget is a knapsack problem."
**Related:** dynamic programming, greedy algorithm, NP-complete and NP-hard, approximation algorithm
**Plain:** Choosing the most valuable things that still fit a limit.
**Simple:** Packing hand luggage: which items are worth their weight?

### travelling salesman problem (TSP)
**Meaning:** The problem of finding the shortest round trip that visits every city once. It is NP-hard, so large real cases are solved with heuristics or specialized solvers rather than by trying every order.
**Usage:** "Delivery routing is a travelling salesman problem with time windows on top."
**Related:** heuristic algorithm, shortest path problem, NP-complete and NP-hard, brute-force search
**Plain:** Finding the shortest trip through many places and back home.
**Simple:** A postman with thirty letters asking which order saves the most steps.

### maximum flow (max-flow min-cut)
**Meaning:** The problem of sending as much as possible from a source to a sink through a network with limited edge capacities. The largest flow equals the smallest total capacity whose removal cuts the two apart.
**Usage:** "Assigning reviewers to papers can be modeled as maximum flow."
**Related:** directed vs undirected graph, shortest path problem, bottleneck, greedy algorithm
**Plain:** Finding out how much can pass through a network at once.
**Simple:** How much water per minute can run through a town's pipes from tower to harbour.

### Huffman coding
**Meaning:** A lossless compression method that gives frequent symbols short bit codes and rare ones long codes, with no code being the start of another. It is one of the building blocks of ZIP, gzip and JPEG.
**Usage:** "Huffman coding barely helps here, all bytes are equally common."
**Related:** entropy coding, lossless compression, binary tree, greedy algorithm
**Plain:** Shrinking data by giving common signs shorter codes.
**Simple:** Morse code gives the everyday letter E a single dot.

### Dijkstra's algorithm
**Meaning:** A method for finding the cheapest paths from a start point to other points in a graph whose edge costs are never negative. It keeps settling the closest not yet finished node and updating its neighbors, usually with a priority queue.
**Usage:** "Delivery costs can't be negative here, so plain Dijkstra is all we need for the cheapest route."
**Related:** A* search (A-star), priority queue, graph, shortest path
**Plain:** A step-by-step way to find the cheapest or shortest route through a network, such as roads between towns.
**Simple:** Water poured at one spot spreads outward and reaches the nearest places first, so the first time it arrives is the shortest way.

### A* search (A-star)
**Meaning:** A shortest-path search that ranks each node by the cost so far plus an estimate of the remaining cost. The estimate, called a heuristic, steers it toward the goal. The path is optimal if the heuristic never overestimates, though versions that never revisit finished nodes need the stricter property called consistency.
**Usage:** "A* with straight-line distance as the heuristic explores a fraction of what Dijkstra did."
**Related:** Dijkstra's algorithm, heuristic, priority queue, pathfinding
**Plain:** A smarter route finder that first tries the directions that seem to lead toward the destination.
**Simple:** Driving north to a city, you try the northbound roads first and don't explore every southbound lane just in case.

### bucket sort
**Meaning:** A sorting method that distributes items into ranges called buckets, sorts each bucket and then joins them in order. It is very fast when values are spread evenly, and degrades when most items land in the same bucket.
**Usage:** "The scores all fall between 0 and 100, so bucket sort by tens and sort within each one."
**Related:** counting sort, radix sort, sorting algorithm
**Plain:** Sorting by first making rough piles and then tidying each pile on its own.
**Simple:** Exam papers go into one stack per starting letter, each small stack gets ordered, and then the stacks are put together.

### minimax algorithm (alpha-beta pruning)
**Meaning:** A way to choose moves in two-player games by looking ahead and assuming each side picks what is best for itself: you maximize the score, the opponent minimizes it. Alpha-beta pruning skips branches that cannot change the decision.
**Usage:** "Our checkers bot runs minimax six moves deep, and alpha-beta pruning made that fast enough."
**Related:** game tree, heuristic evaluation, recursion vs iteration
**Plain:** A computer player thinks "if I do this, what is the worst my opponent can answer?" and picks the move with the best worst case.
**Simple:** Cutting a cake when the other person chooses first: you cut evenly, because you expect them to take the bigger piece.

### convex hull algorithm
**Meaning:** An algorithm that finds the smallest convex shape containing a set of points, given as the outermost points in order. Common methods include Graham scan and monotone chain. It is used in collision checks, mapping, image analysis and robot planning.
**Usage:** "Compute the convex hull of the GPS points to draw each delivery area."
**Related:** computational geometry, collision detection, bounding box
**Plain:** Finding the tightest outline without dents that goes around a group of dots.
**Simple:** Stretch a rubber band around nails in a board and let go. The nails it touches form the hull.

### Turing machine
**Meaning:** An abstract machine with an unlimited tape, a read and write head, and a finite set of states and rules. It is the standard model of what can be computed at all, and it shows that some problems, such as the halting problem, have no general algorithm.
**Usage:** "No linter can decide for every program whether it finishes, a Turing machine can't solve that either."
**Related:** halting problem, Turing completeness, state machine (finite state machine, FSM)
**Plain:** An imaginary, very simple computer on paper, used to reason about what any computer could ever do.
**Simple:** A clerk with a fixed rule card and an endless paper strip, reading one box, changing it and stepping left or right.

### in-place algorithm
**Meaning:** An algorithm that transforms its input using only a small, fixed or slowly growing amount of extra memory, overwriting the data instead of building a full copy. It saves memory, but the original is gone afterwards.
**Usage:** "That sort is in place, so copy the list first if the caller still needs the old order."
**Related:** space complexity, quicksort, heapsort
**Plain:** A method that rearranges data where it already is, instead of making a second copy.
**Simple:** Reordering books by swapping them on the same shelf, without setting up a second shelf.

### recursion vs iteration
**Meaning:** Recursion solves a problem by having a function call itself on smaller parts until a base case. Iteration repeats steps in a loop. Recursion fits trees and nested data naturally, but very deep recursion can overflow the call stack.
**Usage:** "The recursive version reads nicer, but these folders can nest deep, so use a loop with an explicit stack."
**Related:** base case, stack overflow, call stack, tail call
**Plain:** Two ways to repeat work: a task that hands a smaller version of itself to itself, or a loop that goes round and round.
**Simple:** Opening a box that holds a smaller box that holds another is recursion. Stamping a pile of envelopes one by one is iteration.

### memoization vs tabulation
**Meaning:** Two forms of dynamic programming. Memoization keeps the recursive, top-down structure and caches each result the first time it is computed. Tabulation fills a table bottom-up in a loop, avoiding recursion but often computing entries that are never needed.
**Usage:** "Memoization was a two-line change, but we switched to tabulation when the recursion got too deep."
**Related:** dynamic programming, recursion vs iteration, cache
**Plain:** Both avoid solving the same small problem twice: one writes down answers as they come up, the other works them all out in order first.
**Simple:** Noting a times-table result when someone asks for it, versus writing the whole table before anyone asks.

### compression algorithm (run-length encoding, LZ)
**Meaning:** A method that stores data in fewer bytes by exploiting redundancy. Run-length encoding replaces repeats with a value and a count, while the LZ family points back to sequences seen earlier. Lossless compression restores the original exactly, lossy compression discards detail.
**Usage:** "Run-length encoding is perfect for the mostly empty tile map, but use an LZ-based codec for the save file."
**Related:** lossless compression, lossy compression, Huffman coding, gzip
**Plain:** A trick for making files smaller by not writing the same thing out again and again.
**Simple:** Instead of writing "blue, blue, blue, blue, blue" on a list, you write "5 times blue".

### PageRank
**Meaning:** An algorithm that scores the pages of a link graph by how many pages link to them and how highly those linking pages score themselves. It is computed repeatedly until the values settle, and also ranks nodes in other networks.
**Usage:** "Run PageRank over the dependency graph to see which packages everything really rests on."
**Related:** graph, random walk, search engine
**Plain:** A way of ranking web pages: a page counts as important if other important pages link to it.
**Simple:** A recommendation from someone everybody trusts counts for more than ten from strangers nobody knows.

### genetic algorithm (evolutionary algorithm)
**Meaning:** A search method that keeps a population of candidate solutions, scores them, and builds the next generation by combining and randomly changing the better ones. It finds good, not provably best, answers to problems with huge search spaces.
**Usage:** "A genetic algorithm found a timetable with far fewer clashes than our hand-written rules."
**Related:** fitness function, heuristic, local search, optimization
**Plain:** Improving answers the way breeding works: keep the better ones, mix them, change small things and repeat.
**Simple:** Folding many paper planes, keeping the ones that fly furthest and copying them with small changes, round after round.
