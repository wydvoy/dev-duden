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
