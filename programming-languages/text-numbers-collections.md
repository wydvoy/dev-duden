# Text, numbers and collections

Working with strings, numbers and lists in code.

### string concatenation
**Meaning:** Joining strings end to end, with an operator such as + or a function. Where strings are immutable, adding to one in a long loop may copy it repeatedly, so a builder or join is often faster.
**Usage:** "Collect the pieces in a list and join them instead of concatenating in the loop."
**Related:** string interpolation, string builder, string immutability, split and join
**Plain:** Sticking pieces of text together into one longer text.
**Simple:** Taping paper strips end to end. If each new strip means recopying the whole banner, it gets slow.

### substring
**Meaning:** A contiguous part of a string, taken by start and end position or by searching. Languages differ on whether the end is included and on whether positions count bytes, code units or characters.
**Usage:** "Take the substring after the last slash to get the file name."
**Related:** slicing, index, split and join, string comparison
**Plain:** A piece cut out of a longer text, with the letters still in their original order.
**Simple:** "Sun" inside "Sunday" is such a piece.

### string immutability
**Meaning:** In languages such as Java, Python, C# and JavaScript, a string can't be changed after it is created. Operations that seem to edit it return a new string, which makes sharing and using strings as keys safe.
**Usage:** "replace doesn't modify the string, assign the result back."
**Related:** immutability, string builder, string interning, hashable
**Plain:** Once a piece of text exists it never changes. Editing it really makes a new one.
**Simple:** A printed card can't be altered. To fix a typo you print a new card.

### split and join
**Meaning:** split cuts a string into a list of pieces at a separator, and join glues a list of strings together with a separator between them. Edge cases such as empty pieces differ between languages.
**Usage:** "Split on the comma, trim each part and join them back with a semicolon."
**Related:** substring, string concatenation, delimiter, CSV
**Plain:** One cuts a text into parts, the other puts parts back into one text.
**Simple:** Cutting a string of beads at every red bead, then threading the sections back together with blue ones.

### trim (strip)
**Meaning:** Removing whitespace, or chosen characters, from the start and end of a string while leaving the middle alone. It is a common cleanup step for user input and file lines.
**Usage:** "Trim the email before comparing, someone pasted it with a trailing space."
**Related:** whitespace, input validation, newline character, string comparison
**Plain:** Cutting off stray spaces and line breaks at the edges of a text.
**Simple:** Trimming the crusts from a sandwich: only the edges go, the filling stays.

### multiline string (heredoc, text block)
**Meaning:** A string literal that spans several lines and keeps the line breaks, such as Python's triple quotes, Java text blocks or shell heredocs. Rules for indentation and interpolation differ between languages.
**Usage:** "Put the SQL in a multiline string so it stays readable."
**Related:** string literal, escape sequence, string interpolation, indentation
**Plain:** A way to write a long text over several lines directly in the code.
**Simple:** Pasting a whole poem into a box as it is, instead of writing "new line here" between verses.

### newline character (LF, CRLF)
**Meaning:** The invisible character or pair that ends a line. Unix-like systems use a line feed (LF), and Windows traditionally uses carriage return plus line feed (CRLF), which can cause noisy diffs or broken scripts.
**Usage:** "The script fails on Linux because it was saved with CRLF line endings."
**Related:** escape sequence, carriage return, whitespace, gitattributes
**Plain:** A hidden mark that says "start a new line here". Different computers write it slightly differently.
**Simple:** Two people mark the end of a paragraph differently, one with a single stroke and one with two.

### carriage return and tab
**Meaning:** Control characters written in code as the escapes \r and \t. A carriage return moves to the start of the line and is half of the Windows line ending; a tab advances to the next tab stop.
**Usage:** "There's a stray \r at the end of each value, that's why the comparison fails."
**Related:** escape sequence, newline character, whitespace, control character
**Plain:** Hidden characters in text: one jumps back to the start of a line, the other jumps forward to the next column.
**Simple:** On a typewriter, one lever slides the carriage back and one key skips ahead to a set position.

### Unicode (code point)
**Meaning:** The standard that gives characters of the world's writing systems, and many symbols, a number called a code point, written like U+0041. Encodings such as UTF-8 define how those numbers become bytes.
**Usage:** "The length is off because this emoji is made of several code points."
**Related:** UTF-8, UTF-16, grapheme cluster, character encoding
**Plain:** A huge shared numbered list of characters, so every computer agrees which number means which letter or symbol.
**Simple:** A catalog where every letter and emoji has its own item number that is the same all over the world.

### UTF-8
**Meaning:** A variable-length Unicode encoding using one to four bytes per code point. ASCII characters keep their single-byte values, which is a large part of why it dominates files and the web.
**Usage:** "Open the file with UTF-8 explicitly, don't rely on the system default."
**Related:** Unicode, ASCII, UTF-16, character encoding
**Plain:** The most common way to store text as computer data. Simple English letters take little room and other characters take more.
**Simple:** Short words take one box on a shipping form, long ones take up to four, and the boxes show where each word starts.

### UTF-16 (surrogate pair)
**Meaning:** A Unicode encoding built from 16-bit code units, used by strings in Java, JavaScript and C#. Code points above U+FFFF need two units, a surrogate pair, so string length can exceed the number of characters.
**Usage:** "The emoji counts as length two because it's a surrogate pair."
**Related:** Unicode, code point, UTF-8, grapheme cluster
**Plain:** A way of storing text where most characters take one slot and some, such as many emoji, take two.
**Simple:** A theater where most guests need one seat and a few need two, so counting seats doesn't count guests.

### grapheme cluster
**Meaning:** What a reader sees as one character, which may consist of several code points, such as a letter plus a combining accent or a family emoji. Cutting or reversing text by code units can break it apart.
**Usage:** "Truncate by grapheme cluster, or we'll slice emoji in half."
**Related:** Unicode, code point, UTF-16, combining character
**Plain:** One visible symbol on screen that the computer may store as several pieces.
**Simple:** A snowman built from three balls of snow is still seen as one snowman.

### character encoding (mojibake)
**Meaning:** The rule that maps characters to bytes and back. Reading bytes with a different encoding than they were written in produces garbled text, called mojibake, or a decoding error.
**Usage:** "Those strange symbols instead of umlauts are mojibake, the file was read with the wrong encoding."
**Related:** UTF-8, Unicode, byte, ASCII
**Plain:** The code book that turns letters into stored numbers. Using the wrong book gives nonsense.
**Simple:** Reading a message with the wrong secret code table turns sensible words into gibberish.

### ASCII
**Meaning:** An early 7-bit character code with 128 values covering English letters, digits, punctuation and control characters. Its values are unchanged in UTF-8.
**Usage:** "Keep the identifiers plain ASCII so every tool handles them."
**Related:** UTF-8, Unicode, control character, character encoding
**Plain:** An old basic list of 128 characters for English text. The name stands for American Standard Code for Information Interchange.
**Simple:** A basic typewriter keyboard: fine for English, but with no keys for accented letters or emoji.

### string comparison (lexicographic order)
**Meaning:** Ordering or equality of strings checked unit by unit from the left, based on code values. So "10" sorts before "9" and uppercase before lowercase. Human-friendly order needs natural sorting or locale rules.
**Usage:** "Version 10 sorts before version 9 because you're comparing strings, not numbers."
**Related:** collation, natural sort order, Unicode, comparator
**Plain:** The computer compares texts one character at a time from the start, not by the value a person would read.
**Simple:** Like dictionary order: "10" comes before "9" because "1" comes before "9", just as "az" comes before "b".

### regular expression (regex)
**Meaning:** A compact pattern language for finding, checking and replacing text. Symbols describe character sets, repetition and groups. Details differ between regex engines, and some patterns can backtrack very slowly.
**Usage:** "A regex is fine for pulling out the order number, but don't parse HTML with it."
**Related:** capture group, greedy vs lazy matching, pattern, parser
**Plain:** A way to describe what a piece of text should look like, so the computer can search for it.
**Simple:** Instead of searching for one phone number, you search for "three digits, a dash, then four digits".

### capture group
**Meaning:** A part of a regular expression in parentheses whose matched text can be read separately or reused in a replacement. Groups are numbered or named, and (?:...) groups without capturing.
**Usage:** "Add a named capture group for the year instead of counting group numbers."
**Related:** regular expression, backreference, named group, match object
**Plain:** A marked piece of a text pattern, so you can pull out just that part of what was found.
**Simple:** Highlighting only the date on a receipt while still recognizing the whole receipt.

### greedy vs lazy matching
**Meaning:** Regex quantifiers are greedy by default, taking as much text as possible while still allowing a match. Adding ? after a quantifier, as in .*?, makes it lazy, taking as little as possible.
**Usage:** "The greedy .* swallowed both tags, use the lazy version."
**Related:** regular expression, quantifier, backtracking, capture group
**Plain:** One style grabs the longest stretch that still fits, the other stops at the first chance.
**Simple:** Asked to cut from "Start" to "End", one reader runs to the last "End" on the page, another stops at the first.

### parsing numbers (parseInt, int())
**Meaning:** Turning text into a numeric value, with functions such as parseInt in JavaScript or int() in Python. Invalid input behaves differently: int() raises an error, while parseInt may read a leading number or return NaN.
**Usage:** "parseInt happily turns '12abc' into 12, validate the whole string first."
**Related:** type conversion, input validation, NaN, exception
**Plain:** Reading digits written as text and turning them into a number you can calculate with. It can fail if the text isn't really a number.
**Simple:** Reading a handwritten price tag and entering it into a calculator, noticing when it actually says "ask at counter".

### string interning
**Meaning:** Keeping a single shared copy of equal strings, so duplicates save memory and equality can sometimes be a quick reference check. Many runtimes do it automatically for some strings, and some offer an explicit call.
**Usage:** "Don't rely on interning, compare strings by value."
**Related:** string immutability, flyweight pattern, reference equality, symbol
**Plain:** Identical texts are stored once and shared, instead of keeping many copies.
**Simple:** A class uses one shared copy of the timetable on the wall instead of every student copying it.

### decimal type (BigDecimal)
**Meaning:** A number type that stores decimal digits exactly, such as Java's BigDecimal, C#'s decimal or Python's Decimal. It avoids binary rounding surprises and is common for money, though division can still require rounding.
**Usage:** "Use BigDecimal for the invoice totals, not double."
**Related:** floating-point error, rounding modes, fixed-point, arbitrary precision
**Plain:** A way to store numbers with decimal places exactly as people write them, which matters for money.
**Simple:** Counting prices digit by digit on paper, so ten cents plus twenty cents is exactly thirty.

### arbitrary-precision integer (big integer)
**Meaning:** A whole number type whose size grows as needed, limited mainly by memory, such as Python's int, Java's BigInteger or JavaScript's BigInt. It doesn't overflow but is slower than machine integers.
**Usage:** "The ID exceeds the safe number range in JavaScript, so handle it as a BigInt."
**Related:** integer overflow, BigInt, decimal type, fixed-width integer
**Plain:** A whole number that can get as long as it needs without breaking.
**Simple:** A car mileage counter that adds a new digit wheel when full, instead of rolling back to zero.

### floating-point error (rounding error)
**Meaning:** The small inaccuracy that arises because binary floating-point numbers can't represent many decimal fractions exactly and have limited precision. A famous case is 0.1 + 0.2 not being exactly 0.3.
**Usage:** "The total is off by a tiny fraction, classic floating-point error."
**Related:** IEEE 754, epsilon comparison, decimal type, precision
**Plain:** Computers store many decimal numbers only approximately, so results can be off by a tiny amount.
**Simple:** One third written as 0.333 is close but not exact, and adding three of them gives 0.999.

### epsilon comparison
**Meaning:** Treating two floating-point numbers as equal when their difference is below a small tolerance. The tolerance should suit the size of the values, often combining a relative and an absolute limit.
**Usage:** "Don't use == on the computed area, compare with a tolerance."
**Related:** floating-point error, tolerance, relative error, machine epsilon
**Plain:** Instead of asking "are these exactly the same?", you ask "are they close enough?"
**Simple:** Two rulers measure a table a hair apart. You still call it the same length.

### rounding modes (banker's rounding)
**Meaning:** Rules for which way to round, especially exact halves. Banker's rounding sends a half to the nearest even digit, which reduces bias in sums; Python's round does this, while many other functions round halves away from zero.
**Usage:** "round(2.5) gives 2 in Python, that's banker's rounding, not a bug."
**Related:** decimal type, floating-point error, truncation, precision
**Plain:** There is more than one way to round a number that sits exactly in the middle, and languages don't all choose the same.
**Simple:** For 2.5 and 3.5, rounding to the even neighbor gives 2 and 4, so you don't always push upward.

### infinity and negative zero
**Meaning:** Special values in IEEE 754 floating point. Overflow or dividing a nonzero float by zero can give positive or negative infinity, and -0.0 equals 0.0 but keeps its sign, which some operations reveal. Some languages raise errors instead.
**Usage:** "The average shows Infinity because the count was zero."
**Related:** NaN, IEEE 754, division by zero, floating-point error
**Plain:** Computer decimals include a value for "bigger than anything" and a zero with a minus sign.
**Simple:** A gauge that hits the top shows "off the scale", and a thermometer can read "minus zero" after cooling toward zero.

### random number generator (seed)
**Meaning:** A function that produces a sequence of numbers that look random. Ordinary generators are pseudorandom: the same seed gives the same sequence, useful for tests. Passwords and keys need a cryptographically secure generator.
**Usage:** "Fix the seed in the test so the failure can be reproduced."
**Related:** pseudorandom, seed, cryptographically secure generator, reproducibility
**Plain:** The computer's way of rolling dice. Starting from the same number, it produces the same rolls again.
**Simple:** A shuffled card deck with a recipe for the shuffle: follow the same recipe and the cards land in the same order.

### dynamic array (resizable array)
**Meaning:** An array that grows by allocating a larger block and copying elements when full, usually enlarging by a factor so appending stays cheap on average. It backs list types such as ArrayList, Python's list and Vec.
**Usage:** "Appending is cheap, but inserting at the front of a dynamic array shifts everything."
**Related:** array, capacity vs length, amortized complexity, linked list
**Plain:** A list that can keep growing, by moving to a bigger space whenever it runs out of room.
**Simple:** A family moves to a bigger house when full, choosing one with spare rooms so they don't move again right away.

### capacity vs length
**Meaning:** Length is the number of elements a collection holds; capacity is how many its current memory can hold before it must reallocate. Preallocating capacity avoids repeated copying.
**Usage:** "You made it with capacity ten but length zero, so indexing element three fails."
**Related:** dynamic array, memory allocation, Vec, slice
**Plain:** One number says how many items are in it, the other how many fit before it needs more room.
**Simple:** A bus with fifty seats and twelve passengers: capacity fifty, length twelve.

### linked list
**Meaning:** A collection of nodes where each holds a value and a reference to the next one, sometimes also the previous. Inserting at a known node is cheap, but reaching an item by position means walking the chain.
**Usage:** "A linked list sounds nice here, but the array will be faster because of the cache."
**Related:** node, dynamic array, cache locality, doubly linked list
**Plain:** A chain of items where each one points to the next. Adding a link is easy, finding the hundredth item is slow.
**Simple:** A treasure hunt where every clue tells you where the next one is. You can't jump straight to clue ten.

### stack (LIFO)
**Meaning:** A collection where you add (push) and remove (pop) at the same end, so the last item in comes out first. Used for undo histories, depth-first search and, at run time, function calls.
**Usage:** "Push each opening bracket onto a stack and pop it when you find the closing one."
**Related:** queue, call stack, recursion, depth-first search
**Plain:** A pile where you take the newest item first. LIFO stands for last in, first out.
**Simple:** A stack of plates: you put a clean one on top and the next person takes that same one.

### queue (FIFO)
**Meaning:** A collection where items are added at the back and removed from the front, so they leave in arrival order. Common for job processing, breadth-first search and passing work between threads.
**Usage:** "Put incoming jobs in a queue so they're handled in the order they arrived."
**Related:** stack, deque, priority queue, producer-consumer
**Plain:** A waiting line: first come, first served. FIFO stands for first in, first out.
**Simple:** People at a ticket window are served in the order they joined the line.

### deque (double-ended queue)
**Meaning:** A collection that adds and removes efficiently at both ends, so it can serve as a stack or a queue. Python has collections.deque and Java has ArrayDeque.
**Usage:** "Use a deque with a maxlen to keep only the last hundred log lines."
**Related:** queue, stack, ring buffer, sliding window
**Plain:** A line you can join or leave from either end.
**Simple:** A tube of balls open at both ends: you can push in or pull out on either side.

### priority queue (heap)
**Meaning:** A queue that always returns the item with the highest priority, such as the smallest value, instead of the oldest. It is usually built on a binary heap, with insertion and removal in logarithmic time.
**Usage:** "Keep the scheduled tasks in a priority queue ordered by due time."
**Related:** heap, queue, Dijkstra's algorithm, comparator
**Plain:** A waiting line where the most urgent goes next, not whoever arrived first.
**Simple:** An emergency room treats the most serious case next, even if others have waited longer.

### hash table (hash map)
**Meaning:** A structure that stores key-value pairs and uses a hash of the key to pick a slot, giving fast lookup, insertion and removal on average. It backs types such as Python's dict and Java's HashMap.
**Usage:** "Index the users in a hash map so we don't loop through the whole list each time."
**Related:** hash function, hash collision, sorted map, set
**Plain:** A collection that jumps almost directly to a value when you give it the label.
**Simple:** A coat check: your ticket number tells the attendant which hook to go to, without searching every coat.

### hash function
**Meaning:** In hash tables, a function that turns a key into a number used to choose a slot. Equal keys must give equal hashes, and a good function spreads keys evenly. It needn't be cryptographically secure.
**Usage:** "If you override equals, override the hash function too, or lookups will miss."
**Related:** hash table, hash collision, hashCode, equality
**Plain:** A rule that turns any item into a number, so the computer knows which drawer to put it in.
**Simple:** Filing people by the month of their birthday: the rule quickly says which folder to open.

### hash collision
**Meaning:** Two different keys producing the same table slot or hash value. Hash tables handle it by keeping several entries per slot or probing other slots, and many collisions slow lookups down.
**Usage:** "The bad hash function causes so many collisions that the map behaves like a list."
**Related:** hash table, hash function, chaining, open addressing
**Plain:** Two different things end up assigned to the same drawer. The computer then has to look through that drawer.
**Simple:** Two guests with the same initials share one name-card box, so you flip through both cards.

### sorted map (TreeMap, BTreeMap)
**Meaning:** A key-value collection that keeps keys in order, usually with a balanced tree, such as Java's TreeMap or Rust's BTreeMap. Lookup takes logarithmic time, and you can iterate in order or query ranges.
**Usage:** "We need all events between two dates, so use a sorted map instead of a hash map."
**Related:** hash table, balanced tree, binary search, range query
**Plain:** A lookup table that always keeps its labels in order.
**Simple:** A well-kept card index: slightly slower to file into, but you can pull out everything from M to P at once.

### multidimensional array (2D array)
**Meaning:** An array indexed by more than one number, such as row and column. It may be one contiguous rectangular block or an array of arrays, depending on the language.
**Usage:** "Store the board as a 2D array and index it by row, then column."
**Related:** jagged array, matrix, row-major order, index
**Plain:** A table of values where you pick one by saying which row and which column.
**Simple:** A movie theater seat is found by row and seat number.

### jagged array
**Meaning:** An array whose elements are arrays that may have different lengths. In C# it is written int[][], distinct from a rectangular int[,] array.
**Usage:** "Each row has a different number of entries, so a jagged array fits better."
**Related:** multidimensional array, array, nested list, index
**Plain:** A table where the rows don't all have the same number of cells.
**Simple:** A bookshelf where each shelf holds a different number of books.

### immutable collection
**Meaning:** A list, set or map that can't be changed after creation. Adding or removing returns a new collection. A read-only view differs, because the underlying data may still change.
**Usage:** "Expose the settings as an immutable list so callers can't modify our state."
**Related:** immutability, persistent data structure, read-only view, defensive copy
**Plain:** A collection that stays exactly as made. To change it you make a new one.
**Simple:** A printed class list: to add someone you print a new list, and nobody can scribble on the old one unnoticed.

### sorting (sort function)
**Meaning:** Arranging a collection in order, usually with the language's built-in function and an optional comparator or key. Check whether it sorts in place or returns a new collection, and what the default ordering is.
**Usage:** "JavaScript's default sort compares as strings, so pass a comparator for numbers."
**Related:** comparator, stable sort, binary search, in-place operation
**Plain:** Putting items in order, such as by name, date or size.
**Simple:** Arranging books on a shelf by author or by height, depending on the rule you pick.

### comparator (key function)
**Meaning:** A comparator is a function that takes two items and says which comes first. A key function instead returns, for each item, the value to sort by. Both customize sorting and ordered collections.
**Usage:** "Pass a key function that returns the last name, no need for a full comparator."
**Related:** sorting, stable sort, lambda, priority queue
**Plain:** A small rule that tells the sort what "comes first" means.
**Simple:** A referee compares two runners and says who is ahead. A key is like reading each runner's finish time.

### stable sort
**Meaning:** A sort that keeps items with equal keys in their original order. This lets you sort by one field and then another to get a combined order. Python's and Java's object sorts are stable.
**Usage:** "Because the sort is stable, sort by name first, then by team."
**Related:** sorting, comparator, merge sort, multi-key sort
**Plain:** When two items count as equal, they stay in the order they were in before.
**Simple:** Sorting a pile of forms by city keeps people from the same city in the order they arrived.

### binary search
**Meaning:** Finding an item in a sorted sequence by checking the middle and discarding half each time, which takes logarithmic time. On unsorted data it gives wrong results.
**Usage:** "The list is already sorted, so use binary search instead of scanning it."
**Related:** sorting, big O notation, sorted map, linear search
**Plain:** A fast way to find something in an ordered list by repeatedly cutting the search area in half.
**Simple:** Guessing a number from 1 to 100 with "higher" or "lower" hints, always guessing the middle.

### big O notation
**Meaning:** A way to describe how running time or memory grows as input size grows, ignoring constant factors. O(1) is constant, O(n) linear and O(n²) quadratic. It says little about actual speed on small inputs.
**Usage:** "That nested loop is O(n²), it'll crawl once we hit a million rows."
**Related:** time complexity, space complexity, algorithm, binary search
**Plain:** Shorthand for how much more work a task needs as the amount of data gets bigger.
**Simple:** Greeting each guest once grows with the guest count. Introducing every guest to every other grows far faster.

### in-place operation
**Meaning:** An operation that changes the existing collection instead of creating a new one. It saves memory but affects everyone holding a reference. In Python, list.sort works in place and returns None.
**Usage:** "sort mutates the list in place, use sorted if you need the original."
**Related:** mutability, side effect, shallow copy, immutable collection
**Plain:** The original gets changed directly, with no new copy made.
**Simple:** Rearranging the books on your shelf, instead of building a second shelf with them in order.

### flatten (flatMap)
**Meaning:** Turning a nested collection into a single level. flatMap applies a function that returns a collection to each item and flattens the results by one level.
**Usage:** "Use flatMap to get one list of tags from all the posts."
**Related:** map, nested list, iterator, higher-order function
**Plain:** Taking lists inside a list and pouring everything into one list.
**Simple:** Emptying several small bags of marbles into one bowl.

### group by
**Meaning:** Splitting a collection into buckets that share a key, producing a map from each key to its items. Some language functions, such as Python's itertools.groupby, only group neighbors, so sort first.
**Usage:** "Group the orders by customer before you sum them up."
**Related:** hash table, aggregation, sorting, reduce
**Plain:** Sorting things into piles by something they share.
**Simple:** Sorting laundry into piles by color, then handling each pile.

### deduplication
**Meaning:** Removing repeated items from a collection, often by tracking what was already seen in a set. Decide what counts as the same, by value or by a chosen key, and whether the original order must be kept.
**Usage:** "Dedupe the email list by lowercase address before sending."
**Related:** set, hash table, equality, unique constraint
**Plain:** Throwing out copies so each item appears only once.
**Simple:** Merging two guest lists and crossing out names that appear twice.

### memoization
**Meaning:** Caching a function's results by its arguments, so a repeated call returns the stored answer. It fits pure functions and uses memory in exchange for speed.
**Usage:** "Memoize the recursive function and the exponential blowup disappears."
**Related:** cache, pure function, dynamic programming, lru_cache
**Plain:** The program remembers answers it has already worked out, so it doesn't calculate them twice.
**Simple:** You work out a hard sum once, write the answer in the margin and look it up next time.

### date and time handling (time zone, UTC)
**Meaning:** Representing moments and calendar values correctly across time zones and daylight saving changes. A common rule is to store instants in UTC and convert for display, keeping the zone name for future local appointments.
**Usage:** "The report is off by an hour, someone mixed local time with UTC."
**Related:** Unix timestamp, ISO 8601, daylight saving time, time zone database
**Plain:** Keeping track of times correctly around the world. UTC is the common reference clock that other time zones are measured from.
**Simple:** "Call at 3 o'clock" means nothing to a friend abroad until you say whose 3 o'clock.

### Unix timestamp (epoch time)
**Meaning:** The number of seconds since 1 January 1970 00:00:00 UTC, not counting leap seconds. Some languages and APIs use milliseconds instead, a frequent source of bugs.
**Usage:** "The date shows 1970 because you passed seconds where milliseconds are expected."
**Related:** UTC, epoch, ISO 8601, monotonic clock
**Plain:** A single number that marks a moment by counting seconds from the start of 1970.
**Simple:** A stopwatch started long ago that never stops: reading its number tells you exactly when "now" is.

### ISO 8601
**Meaning:** An international standard for writing dates and times, such as 2026-05-01T10:00:00Z, ordered from year to second. Z means UTC. Strings in the same format and offset sort correctly as text.
**Usage:** "Send dates as ISO 8601 strings with an offset, not as '5/1/26'."
**Related:** UTC, Unix timestamp, time zone offset, serialization
**Plain:** An agreed way to write dates so nobody mixes up day and month.
**Simple:** Writing year, month, day in that order, like 2026-05-01, means the same thing to readers in any country.

### monotonic clock
**Meaning:** A clock that only moves forward and isn't affected by time synchronization or manual changes. Use it to measure durations and timeouts; its readings don't correspond to calendar time.
**Usage:** "Use the monotonic clock for the timeout, the wall clock can jump backward."
**Related:** wall clock, timeout, Unix timestamp, NTP
**Plain:** A timer that never goes back, even if someone resets the computer's clock.
**Simple:** A stopwatch keeps counting correctly while someone turns the kitchen clock back an hour.

### file handle (file descriptor)
**Meaning:** The object or number a program gets when it opens a file and uses for reading and writing. It holds a limited system resource, so close it, ideally with a construct that does so automatically.
**Usage:** "We hit 'too many open files' because the handles are never closed."
**Related:** resource leak, context manager, buffered I/O, standard streams
**Plain:** A ticket the computer gives your program for an open file. You hand it back when you're done.
**Simple:** A library book checked out in your name: as long as you don't return it, it counts against your limit.

### buffered I/O (flush)
**Meaning:** Collecting data in memory and reading or writing it in larger chunks to reduce slow system calls. Flushing pushes buffered output onward, so it isn't lost or delayed, though the operating system may still cache it.
**Usage:** "The log line didn't show up before the crash because we never flushed the buffer."
**Related:** buffer, file handle, system call, standard streams
**Plain:** Instead of sending every tiny piece right away, the program gathers some and sends them together. Flushing means "send it now".
**Simple:** You carry dishes on a tray rather than one at a time, and sometimes walk over with a half-full tray because it can't wait.

### UUID
**Meaning:** A 128-bit universally unique identifier, usually written as 32 hexadecimal digits with hyphens. Random version 4 UUIDs can be generated without coordination with a negligible chance of collision; other versions, such as 7, include a timestamp.
**Usage:** "Generate a UUID on the client so we don't wait for the database to assign an ID."
**Related:** GUID, primary key, random number generator, hexadecimal
**Plain:** A very long ID that can be made anywhere and is practically never the same twice.
**Simple:** A serial number so long that two factories picking at random would practically never choose the same one.
