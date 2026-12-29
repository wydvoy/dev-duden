# Go

Everyday Go features, conventions and common pitfalls.

### zero value (Go zero value)
**Meaning:** The default every Go variable gets when no value is assigned: 0, false, an empty string or nil, and for structs all fields zeroed. Good types are usable right away in this state, like sync.Mutex; it also means a missing field looks the same as one set to 0.
**Usage:** "The zero value of the timeout is 0, so we can't tell unset from disabled."
**Related:** variable, uninitialized memory, struct, sentinel value
**Plain:** In the language Go, everything starts with a sensible empty value instead of random leftovers.
**Simple:** A new notebook with blank pages, not one full of someone else's scribbles.

### comma ok idiom
**Meaning:** The Go pattern of reading a second boolean result, as in v, ok := m[key], to learn whether a map lookup, type assertion or channel receive really produced a value. Without it, a missing map key silently returns the zero value.
**Usage:** "Use the comma ok idiom here, because a missing user currently looks like a user with zero credits."
**Related:** zero value, type assertion, channel, guard clause
**Plain:** A second answer that tells you whether the first answer actually exists.
**Simple:** Asking for a book and hearing "here's an empty box, and by the way, we don't have it".

### type assertion (type switch, Go)
**Meaning:** A Go expression x.(T) that checks an interface value for a given type and returns it as that type; the one-result form panics if it does not match. A type switch checks several types in turn. In TypeScript the same words mean a cast with as, which is never checked at runtime.
**Usage:** "That type assertion panics on numbers decoded as float64, so use a type switch."
**Related:** comma ok idiom, type narrowing, type conversion, top type
**Plain:** A statement that a value is of a certain kind, which the program checks when it gets there.
**Simple:** Opening a box labelled "fragile" expecting glasses, and stopping everything if it holds books.

### struct embedding (Go embedding)
**Meaning:** Placing one Go type inside a struct without a field name, so its fields and methods can be used directly on the outer type. It is composition, not inheritance: the inner methods know nothing about the outer type and cannot be overridden from inside.
**Usage:** "Use struct embedding for the base client, but remember its methods won't call our overrides."
**Related:** composition over inheritance, mixin, struct, method overriding
**Plain:** Building a bigger thing around a smaller one, so the smaller one's abilities can be used directly.
**Simple:** A phone with a built-in torch: you use the light directly, but it is still its own part.

### struct tag (Go struct tag)
**Meaning:** A string after a Go struct field that libraries read through reflection, for example to set the JSON name or a validation rule. The compiler does not check its content, so a typo is silently ignored unless go vet catches it.
**Usage:** "The field never shows up in the response because the struct tag has a space after the colon."
**Related:** reflection, annotation, JSON, zero value
**Plain:** A small note attached to a data field that tells other tools how to treat it.
**Simple:** A care label in a shirt: you can ignore it, but the laundry reads it.

### pointer receiver (method set, value receiver)
**Meaning:** A Go method declared on `*T`, which can change the original value and avoids copying it; a value receiver works on a copy. Only `*T` has the pointer methods in its method set, which is why a plain T may fail to satisfy an interface.
**Usage:** "Increment does nothing because it has a value receiver; make it a pointer receiver."
**Related:** this / self, pointer, pass by value vs pass by reference, interface
**Plain:** Deciding whether an action changes the original thing or only a copy of it.
**Simple:** Editing the shared document versus editing the copy you downloaded.

### typed nil (nil interface gotcha)
**Meaning:** A Go pitfall in which an interface holding a nil pointer of a concrete type is itself not equal to nil. Returning a nil `*MyError` as an error therefore makes the caller's err != nil check succeed.
**Usage:** "The check fires on success because we return a typed nil; return a plain nil instead."
**Related:** null pointer, zero value, error handling, type assertion
**Plain:** A value that is empty inside but still counts as something, so the check for emptiness fails.
**Simple:** An empty envelope in the letterbox: you did get mail, just nothing in it.

### context.Context (Go context)
**Meaning:** A Go value passed as the first argument through a call chain to carry cancellation, a deadline and a few request-scoped values. Code must watch ctx.Done() for cancellation to work, and it should not be stored in structs or used to smuggle ordinary parameters.
**Usage:** "Pass context.Context down to the query, so it stops when the client disconnects."
**Related:** cancellation token, goroutine leak, timeout, structured concurrency
**Plain:** A slip that travels along with a job and says when to stop working on it.
**Simple:** A kitchen ticket: when the guest leaves, it's torn up and every station stops cooking.

### goroutine leak
**Meaning:** A goroutine that never finishes, usually because it waits on a channel nobody will use or ignores cancellation. Each one keeps its stack and referenced memory alive, so the process slowly grows.
**Usage:** "The goroutine count climbs after every timeout, so we have a goroutine leak on that unbuffered channel."
**Related:** goroutine, channel, context.Context, memory leak
**Plain:** A small background task that waits forever and is never cleaned up. Many of them slowly fill the memory.
**Simple:** Staff waiting at a door that will never open, still on the payroll.

### goroutine scheduler (GMP model, GOMAXPROCS)
**Meaning:** The part of the Go runtime that multiplexes goroutines (G) onto operating system threads (M) through logical processors (P), whose number is GOMAXPROCS. Idle processors steal work from busy ones, and long-running goroutines can be preempted.
**Usage:** "The container is limited to two CPUs, so check what GOMAXPROCS the goroutine scheduler is using."
**Related:** goroutine, work stealing, green thread, thread pool
**Plain:** The part of Go that decides which of many small tasks runs next, and on which processor core.
**Simple:** A taxi dispatcher assigning thousands of riders to a handful of cars.

### errgroup
**Meaning:** A Go package, golang.org/x/sync/errgroup, that runs a group of goroutines, waits for all of them and returns the first error. With a context it also cancels the others when one fails, and SetLimit caps how many run at once.
**Usage:** "Replace the WaitGroup and error channel with an errgroup, and set the limit to ten."
**Related:** WaitGroup, goroutine, context.Context, structured concurrency
**Plain:** A helper that starts several tasks together, waits for all, and reports the first problem.
**Simple:** A group hike with one rule: if anyone gets hurt, the guide radios everybody back.

### rune
**Meaning:** Go's name for a Unicode code point, an alias for int32. Ranging over a string yields runes while indexing gives single bytes, so len counts bytes, and one visible character may still consist of several runes.
**Usage:** "Truncate by rune, not by byte, or the last emoji gets cut in half."
**Related:** Unicode, UTF-8 and UTF-16, string, array slice
**Plain:** One character code in the language Go. Some letters and emoji take up more space than others.
**Simple:** Counting letters in a word instead of measuring how many centimetres it takes on paper.
