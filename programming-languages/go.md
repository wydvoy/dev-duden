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

### go command (go build, go run, go test)
**Meaning:** Go's single command line tool for compiling, running, testing and managing modules. go build compiles, go run compiles and executes right away, and go test builds and runs the tests.
**Usage:** "No build script needed, go test ./... runs every test in the repo."
**Related:** Go module (go.mod, go.sum), go vet (staticcheck, golangci-lint), gofmt (goimports), toolchain
**Plain:** One program that does the everyday jobs for Go code: building it, running it and checking it.
**Simple:** A multi-tool pocket knife: one handle, and you flip out the blade you need for the job.

### Go module (go.mod, go.sum)
**Meaning:** A versioned collection of Go packages with a go.mod file naming the module and its required dependencies. go.sum stores checksums so that downloaded dependencies can be verified.
**Usage:** "Commit both go.mod and go.sum, or CI can't verify the downloads."
**Related:** Go package (package main), go get and go install, Go workspace (go.work), semantic versioning
**Plain:** A folder of Go code with a list of what it needs from others and fingerprints to prove nothing was swapped.
**Simple:** A model kit with a parts list and a seal on each bag, so you know you got the right pieces.

### Go workspace (go.work)
**Meaning:** A go.work file that lists several local modules to be built together, so changes in one are used by the others without editing their go.mod files.
**Usage:** "Add both the service and the shared library to go.work while you change the API."
**Related:** Go module (go.mod, go.sum), replace directive, monorepo, go command (go build, go run, go test)
**Plain:** A setting that lets you work on several related Go projects side by side as if they were connected.
**Simple:** Spreading two jigsaw sections on one table so you can check that their edges fit while still building both.

### go get and go install
**Meaning:** go get changes the dependencies recorded in the current module's go.mod. go install builds a program and puts the binary in your Go bin directory. With a version suffix it leaves your module untouched.
**Usage:** "Use go install with @latest for the linter, go get is for libraries your code imports."
**Related:** Go module (go.mod, go.sum), GOPATH, go command (go build, go run, go test), dependency
**Plain:** One adds a building block to your project, the other puts a finished tool on your computer.
**Simple:** Buying flour for your bakery versus buying an oven timer for yourself: one goes into the product, one is a gadget you use.

### gofmt (goimports)
**Meaning:** Go's official code formatter, which rewrites files into one standard layout with no style options to argue about. goimports does the same and also adds and removes import lines.
**Usage:** "Turn on goimports on save and the unused import errors stop bothering you."
**Related:** code formatter, go vet (staticcheck, golangci-lint), linter, code review
**Plain:** A tool that tidies Go code so that everyone's code looks the same.
**Simple:** A school uniform for code: nobody spends the morning debating what to wear.

### go vet (staticcheck, golangci-lint)
**Meaning:** Tools that analyze Go code without running it and report likely mistakes, such as wrong format arguments or copied locks. go vet ships with Go, staticcheck adds more checks and golangci-lint runs many linters together.
**Usage:** "CI runs golangci-lint, so fix those warnings before you open the merge request."
**Related:** linter, static analysis, gofmt (goimports), go command (go build, go run, go test)
**Plain:** Checkers that read the code and point out things that compile but look wrong.
**Simple:** A proofreader who spots that a sentence is grammatical but says the meeting is on February 30.

### Go package (package main)
**Meaning:** A directory of Go files that share a package name and are compiled together. A package named main with a main function builds into an executable, while other packages are imported by code.
**Usage:** "Keep package main thin and move the logic into packages you can test."
**Related:** Go module (go.mod, go.sum), exported name (capitalized identifier), internal directory, import path
**Plain:** A folder of related Go code. The special one called main is where a program starts.
**Simple:** Chapters in a manual: most are looked up when needed, but one says start here.

### exported name (capitalized identifier)
**Meaning:** In Go, a name starting with an uppercase letter is visible outside its package, and a lowercase one is private to it. This applies to functions, types, fields, methods, constants and variables.
**Usage:** "The JSON is empty because your struct fields are lowercase and not exported."
**Related:** Go package (package main), internal directory, access modifier, struct tag
**Plain:** In Go, a capital first letter means other parts of the program may use it.
**Simple:** In an office, drawers with a capital letter on the label are open to all departments, the others only to your own team.

### internal directory
**Meaning:** A directory named internal in a Go module, whose packages can be imported only by code rooted at its parent directory. The go command enforces this, so it keeps implementation details out of the public API.
**Usage:** "Put the helpers under internal so we can change them without breaking anyone."
**Related:** Go package (package main), exported name (capitalized identifier), Go module (go.mod, go.sum), encapsulation
**Plain:** A specially named folder whose contents only your own project is allowed to use.
**Simple:** A staff only door in a shop: employees walk through, customers can't, whatever is behind it.

### short variable declaration
**Meaning:** The Go form name := value, which declares a variable and infers its type from the value. It works only inside functions, and in an inner block it can accidentally shadow an outer variable.
**Usage:** "You used := inside the if, so the outer err never gets set."
**Related:** variable shadowing, type inference, blank identifier (_), declared and not used
**Plain:** A shortcut that creates a new named value and fills it in one go.
**Simple:** Writing a name on a new jar while you fill it, without first stating what kind of jar it is.

### blank identifier (_)
**Meaning:** The underscore in Go, used where a name is required but the value should be discarded. It also appears in imports run only for their side effects.
**Usage:** "Use the blank identifier for the index, we only need the value."
**Related:** declared and not used, multiple return values, short variable declaration, side-effect import
**Plain:** A way of saying: I know something comes back here, and I don't want it.
**Simple:** Taking the coffee and dropping the receipt straight into the bin at the counter.

### Go slice (len, cap, append)
**Meaning:** A resizable view onto part of an array, with a length and a capacity. append reuses the array while capacity remains and allocates a new one when it runs out, so two slices may or may not share data.
**Usage:** "Copy the slice before appending, otherwise you overwrite the caller's elements."
**Related:** slice header, nil slice vs empty slice, array, make vs new
**Plain:** A window onto a row of stored items. It can grow, and sometimes two windows look at the same items.
**Simple:** Two people share one notebook. Writing on the shared pages changes both views, until one runs out and buys a new book.

### slice header
**Meaning:** The small value that represents a Go slice: a pointer to the underlying array, a length and a capacity. Passing a slice copies this header but not the elements.
**Usage:** "The function gets a copy of the slice header, so return the new slice after appending."
**Related:** Go slice (len, cap, append), pass by value, pointer, array
**Plain:** A slice is really a little card saying where the items start, how many there are and how much room is left.
**Simple:** Photocopying a library shelf label gives you a second label, but there is still only one shelf of books.

### nil slice vs empty slice
**Meaning:** Both have length zero and work with len, range and append. A nil slice has no underlying array, and encoding/json writes it as null, while an empty non-nil slice becomes [].
**Usage:** "The frontend breaks on null, so initialize it as an empty slice."
**Related:** Go slice (len, cap, append), zero value, JSON, make vs new
**Plain:** Two kinds of empty list in Go. They behave alike in most code but can look different when sent as data.
**Simple:** Having no shopping bag versus carrying an empty one: you bought nothing either way, but only one can be shown.

### Go map
**Meaning:** Go's built-in hash table from keys to values. Reading a nil map returns the zero value, writing to it panics, iteration order is not defined, and concurrent writes need synchronization.
**Usage:** "You declared the map but never made it, that's why the first write panics."
**Related:** make vs new, hash table, sync package (sync.Mutex, sync.Once, sync.Pool), comma ok idiom
**Plain:** A lookup table that finds a value by its name. It must be created before you can put things in it.
**Simple:** A cloakroom that returns your coat by ticket number, but only after someone has actually put up the racks.

### make vs new
**Meaning:** make creates and initializes slices, maps and channels, returning the value itself ready for use. new allocates storage for a value and returns a pointer to it, zeroed if you pass a type, or set to the value of an expression in newer Go versions.
**Usage:** "Use make for the channel, new would only give you a pointer to a nil one."
**Related:** Go map, Go slice (len, cap, append), zero value, pointer
**Plain:** Two ways of setting up storage in Go: one builds a working container, the other gives you the address of a blank spot.
**Simple:** Getting an assembled shelf unit ready to load, versus being given the key to an empty storage box.

### Go interface (implicit interface)
**Meaning:** A named set of methods that any type satisfies just by having them, with no implements declaration. This lets a package define the small interface it needs for types written elsewhere.
**Usage:** "Define a tiny interface next to the consumer and pass a fake in the test."
**Related:** structural typing, type assertion, io.Reader and io.Writer, empty interface (interface{})
**Plain:** A list of abilities. Anything that has them counts, without having to sign up first.
**Simple:** Whoever can drive the van may do the delivery. Nobody needs to be listed as a driver in advance.

### empty interface (interface{})
**Meaning:** The Go interface with no methods, which every type satisfies, also written any. The compiler knows nothing about the stored value, so you need a type assertion or type switch to use it.
**Usage:** "Don't pass interface{} around, give the function a type parameter or a real type."
**Related:** Go interface (implicit interface), type switch, type assertion, Go generics (type constraint, comparable)
**Plain:** A container that accepts anything, but you have to check what is inside before you can use it.
**Simple:** An unlabeled moving box holds whatever you like. Before using the contents you have to look in.

### go statement (go keyword)
**Meaning:** The keyword go followed by a function call, which runs that call in a new goroutine while the caller continues immediately. Return values are discarded, and the program doesn't wait for it when main ends.
**Usage:** "You wrote go sendMail and then returned from main, so the mail never goes out."
**Related:** goroutine, Go channel direction, sync.WaitGroup, context
**Plain:** One small word that tells Go to start a task on the side and carry on without waiting.
**Simple:** Asking a roommate to start the laundry while you keep cooking. If you lock up and leave, it never finishes.

### Go channel direction
**Meaning:** A channel type can be restricted to sending, chan<- T, or receiving, <-chan T. Function signatures use this to state each side's role, and the compiler rejects the wrong operation.
**Usage:** "Return a receive-only channel so callers can't send on it or close it."
**Related:** unbuffered channel, close channel (range over channel), goroutine, type safety
**Plain:** A one-way label on a pipe between tasks, saying whether you may only put things in or only take them out.
**Simple:** A mailbox slot lets you post letters but not take them, while the carrier's door does the opposite.

### unbuffered channel
**Meaning:** A Go channel with no storage, so a send blocks until a receiver takes the value and vice versa. It passes data and synchronizes the two goroutines at once.
**Usage:** "It hangs because you send on an unbuffered channel before anyone is reading."
**Related:** buffered channel, go statement (go keyword), select with default, all goroutines are asleep (fatal error deadlock)
**Plain:** A handover between two tasks where both must be present at the same moment.
**Simple:** Passing a baton in a relay: the first runner can't let go until the next one has grabbed it.

### close channel (range over channel)
**Meaning:** close marks a channel as finished: receivers get any buffered values, then zero values without blocking, and a range loop over it ends. The sender should close it, since sending on or reclosing a closed channel panics.
**Usage:** "The consumer never exits because nobody closes the channel after the last job."
**Related:** unbuffered channel, Go channel direction, sync.WaitGroup, pipeline
**Plain:** A signal from the sending side that nothing more is coming, so the receiver can stop waiting.
**Simple:** The baker hangs up a sold out sign: the queue takes what is left on the counter and goes home.

### select with default
**Meaning:** A Go select statement that includes a default case, which runs when no channel operation is ready. It makes a send or receive non-blocking.
**Usage:** "Use select with default so the metrics update is dropped instead of stalling the request."
**Related:** select statement, unbuffered channel, buffered channel, busy waiting
**Plain:** Check whether a message can be passed right now, and if not, do something else without waiting.
**Simple:** You ring a doorbell, and if nobody answers at once you leave the flyer and move on.

### sync package (sync.Mutex, sync.Once, sync.Pool)
**Meaning:** Go's standard library of synchronization tools. Mutex guards shared data, Once runs a function a single time, WaitGroup waits for goroutines and Pool reuses temporary objects to reduce allocations.
**Usage:** "Protect the counter with a sync.Mutex, a channel is overkill here."
**Related:** mutex, race detector in Go (go test -race), go statement (go keyword), atomic operations
**Plain:** A Go toolbox that helps tasks running at the same time share things without stepping on each other.
**Simple:** A shared office kit: a meeting room key, a sign that the coffee machine is already on, and a shelf of reusable mugs.

### if err != nil
**Meaning:** The standard Go check placed after a call that returns an error. A non-nil value means failure, and the code usually returns it upward with added context.
**Usage:** "Half of this function is if err != nil, but at least every failure path is visible."
**Related:** error as value, error wrapping in Go (errors.Is, errors.As), multiple return values, early return
**Plain:** The line that asks did that work, and handles the problem right there if it didn't.
**Simple:** After each step of assembling furniture you check the part is firm before adding the next one.

### error wrapping in Go (errors.Is, errors.As)
**Meaning:** Adding context to an error while keeping the original reachable, usually with fmt.Errorf and the %w verb. errors.Is tests the chain for a specific error value, and errors.As extracts an error of a given type.
**Usage:** "Wrap it with %w, not %v, or errors.Is won't find the original anymore."
**Related:** sentinel error (io.EOF), if err != nil, inner exception (exception chaining, cause), fmt package (Println, Sprintf, Errorf)
**Plain:** Putting a note around an error that says where it happened, without hiding what the original problem was.
**Simple:** A parcel in a second envelope with a note on it: the first item can still be unpacked and identified.

### sentinel error (io.EOF)
**Meaning:** A predeclared error value that signals one specific condition, such as io.EOF for end of input. Callers check for it with errors.Is, which also finds it when wrapped.
**Usage:** "io.EOF isn't a failure here, it just means we've read the whole file."
**Related:** error wrapping in Go (errors.Is, errors.As), if err != nil, io.Reader and io.Writer, custom error type
**Plain:** A fixed, well-known error that means one particular thing, so code can recognize it.
**Simple:** The checkered flag in a race means exactly one thing, and every driver knows what to do when they see it.

### recover (panic and recover)
**Meaning:** panic unwinds a goroutine's stack, running deferred calls, and recover, called directly in one of those deferred functions, stops it and returns the panic value. It is meant for boundaries such as request handlers, not routine error handling.
**Usage:** "The HTTP middleware recovers panics so one bad request doesn't kill the server."
**Related:** call stack, defer, if err != nil, recoverable vs unrecoverable error
**Plain:** An emergency catch in Go that stops a serious failure from ending the whole program.
**Simple:** A safety net under a trapeze: it is there for falls, not as the normal way of getting down.

### iota
**Meaning:** A predeclared Go identifier inside const blocks that starts at zero and increases by one per line. It is used to number related constants without writing each value.
**Usage:** "Don't reorder that iota block, the numbers are stored in the database."
**Related:** constant, enumeration, zero value, bit flags
**Plain:** An automatic counter that hands out numbers 0, 1, 2 to a list of fixed names.
**Simple:** A ticket dispenser at a deli counter: each new line pulls the next number without anyone writing it.

### Go generics (type constraint, comparable)
**Meaning:** Type parameters on Go functions and types, limited by constraints written as interfaces. The built-in comparable constraint allows only types that support == and !=, as map keys require.
**Usage:** "Write it once with a comparable type parameter instead of one version for strings and one for ints."
**Related:** type parameter, empty interface (interface{}), Go map, Go interface (implicit interface)
**Plain:** A way to write one piece of code that works for many kinds of data, with rules about which kinds are allowed.
**Simple:** A cake tin that fits any batter but not a roast: one tool, many fillings, with clear limits.

### range over func (Go iterator, iter.Seq)
**Meaning:** A Go feature that lets for range loop over a function which passes values to a yield callback. The iter package names these shapes Seq and Seq2, and yield returning false means the loop stopped early.
**Usage:** "Expose the tree as an iter.Seq so callers can just range over it."
**Related:** generator, Go generics (type constraint, comparable), callback, lazy evaluation
**Plain:** Your own function can hand out items one by one to a normal loop.
**Simple:** A friend reads names off a list one at a time and stops as soon as you say that's enough.

### io.Reader and io.Writer
**Meaning:** Two one-method Go interfaces: Read fills a byte slice from a source and Write sends bytes to a destination. Files, network connections, buffers and compressors implement them, so they can be chained.
**Usage:** "Accept an io.Reader instead of a filename and the test can pass in a string."
**Related:** Go interface (implicit interface), sentinel error (io.EOF), stream, bufio
**Plain:** Two standard sockets for data: one you read from and one you write into.
**Simple:** Garden hose fittings: any tap, filter or sprinkler with the same connector can be joined in a row.

### table-driven test
**Meaning:** A test that lists inputs and expected results as a slice of cases and loops over them with the same checking code, often giving each case its own subtest. It is a common Go convention.
**Usage:** "Just add another row to the table for the leap year case."
**Related:** unit test, subtest, go command (go build, go run, go test), test case
**Plain:** One test recipe applied to a whole list of examples.
**Simple:** A teacher marks thirty sums with one answer sheet, each row showing the question and the right result.

### Go benchmark (testing.B)
**Meaning:** A function whose name starts with Benchmark and takes *testing.B, which go test -bench runs repeatedly to measure time per operation. It can also report memory allocations.
**Usage:** "Write a benchmark before and after, don't just say it feels faster."
**Related:** microbenchmark, pprof, table-driven test, profiling (profiler)
**Plain:** A built-in stopwatch test that runs a piece of code many times to see how fast it is.
**Simple:** Timing a hundred laps and dividing tells you more about a runner than one lap with a lucky start.

### go generate
**Meaning:** A command that scans Go files for //go:generate comments and runs the listed tools. It is run by hand or in CI, not automatically by go build.
**Usage:** "You changed the enum, so run go generate to refresh the String methods."
**Related:** code generation, go command (go build, go run, go test), go embed (//go:embed), protocol buffers
**Plain:** A command that creates some of the code for you by running helper tools named inside your files.
**Simple:** Sticky notes on a recipe saying print new labels: nothing prints until you go through the notes and do it.

### go embed (//go:embed)
**Meaning:** A compiler directive that stores files or folders inside the Go binary and exposes them as a string, byte slice or file system. The program then needs no separate asset files at run time.
**Usage:** "Embed the migrations and templates, then we ship a single binary."
**Related:** static linking, go generate, binary, asset
**Plain:** Packing extra files such as web pages straight into the finished program.
**Simple:** A lunchbox with the cutlery built into the lid: you can't arrive and find you forgot the fork.

### Go build tags (build constraints)
**Meaning:** Conditions, written as a //go:build line or a file name suffix such as _linux.go, that decide whether a file is included in a build. They separate platform code or optional features.
**Usage:** "The Windows version lives in its own file behind a build tag."
**Related:** GOOS and GOARCH, cross-compilation, conditional compilation, feature flag
**Plain:** Labels on code files saying use this one only for certain computers or certain versions.
**Simple:** A travel bag where you pack the winter pouch for the mountains and the beach pouch for the coast.

### cgo
**Meaning:** The mechanism that lets Go code call C functions and use C types. It needs a C compiler, makes cross-compiling harder, and each call costs more than a normal Go call.
**Usage:** "Turning off cgo gives us a static binary that runs in a scratch container."
**Related:** C ABI, ownership across FFI, cross-compilation, foreign function interface
**Plain:** A bridge that lets a Go program use code written in the older C language.
**Simple:** Talking through an interpreter: it works, but every sentence takes longer and you need the interpreter in the room.

### GOPATH
**Meaning:** A Go environment variable naming a directory for downloaded modules and installed binaries, by default go in your home folder. Before modules, all source code had to live inside it.
**Usage:** "Add GOPATH/bin to your PATH or the shell won't find the installed tool."
**Related:** Go module (go.mod, go.sum), go get and go install, module cache, environment variable
**Plain:** A folder on your computer where Go keeps downloaded code and installed tools.
**Simple:** A shared toolshed out back: it once held all your projects, now it mostly stores borrowed parts and finished tools.

### GOOS and GOARCH
**Meaning:** Environment variables that set the target operating system and processor architecture for a Go build. Setting them cross-compiles, for example a Linux ARM binary from a Mac.
**Usage:** "Set GOOS to linux and GOARCH to arm64 and copy the binary to the Pi."
**Related:** cross-compilation, Go build tags (build constraints), cgo, environment variable
**Plain:** Two settings that tell Go which kind of computer the finished program should run on.
**Simple:** Telling the print shop which paper size and language the booklet is for, even though you stand somewhere else.

### race detector in Go (go test -race)
**Meaning:** A runtime check, enabled with the -race flag, that reports unsynchronized accesses to the same memory by different goroutines. It only finds races in code that actually runs, and it slows the program considerably.
**Usage:** "Run the tests with -race in CI, that map write will show up."
**Related:** data race, sync package (sync.Mutex, sync.Once, sync.Pool), go command (go build, go run, go test), unbuffered channel
**Plain:** A watchdog that warns when two tasks touch the same data at once without taking turns.
**Simple:** A referee who can only call fouls in matches actually played, not in ones that never happened.

### pprof
**Meaning:** Go's profiling format and tool for showing where a program spends CPU time, allocates memory or blocks, and what its goroutines are doing. Profiles come from benchmarks or from a running service.
**Usage:** "Grab a heap profile with pprof and see what's holding all that memory."
**Related:** profiling (profiler), Go benchmark (testing.B), flame graph, hot path
**Plain:** A tool that shows which parts of a Go program use the most time or memory.
**Simple:** An itemized electricity bill: you see which appliance is eating the power instead of guessing.

### all goroutines are asleep (fatal error deadlock)
**Meaning:** A fatal Go runtime error raised when every goroutine is blocked and none can ever wake another, such as a send with no receiver. A partial deadlock, where some goroutines still run, is not reported this way.
**Usage:** "All goroutines are asleep because wg.Done is never called in the error branch."
**Related:** unbuffered channel, deadlock, close channel (range over channel), sync.WaitGroup
**Plain:** Every task in the program is waiting for another, so nothing can ever happen and Go stops it.
**Simple:** Two polite people at a door, each waiting for the other to go first, with nobody else around.

### declared and not used
**Meaning:** A Go compile error for a local variable that is never used, and unused imports are rejected in the same spirit. The build fails until you use it or remove it.
**Usage:** "Assign it to the blank identifier for now, declared and not used is blocking the build."
**Related:** blank identifier (_), short variable declaration, gofmt (goimports), dead code
**Plain:** Go refuses to build a program if you create something and then never do anything with it.
**Simple:** A packing inspector who won't seal the suitcase while there is an empty hanger inside that serves no purpose.

### functional options pattern
**Meaning:** A Go pattern where a constructor accepts a variable number of functions, each changing one setting. Callers name only what differs from the defaults, and new options don't break existing calls.
**Usage:** "Add a WithTimeout option instead of yet another constructor parameter."
**Related:** variadic function, builder pattern, options object, default value
**Plain:** A way of setting up something with many optional settings by listing only the changes you want.
**Simple:** Ordering a burger as it comes, plus extra cheese and no onions, without reciting every ingredient.

### accept interfaces, return structs
**Meaning:** A Go design guideline: take small interfaces as parameters so callers can pass anything suitable, and return concrete types so they get the full set of methods. It is advice with exceptions.
**Usage:** "Accept interfaces, return structs: the constructor should give back the actual client type."
**Related:** Go interface (implicit interface), dependency injection (DI), mocking (mock object), API design
**Plain:** Be flexible about what you take in and specific about what you hand back.
**Simple:** A juice stand accepts any kind of orange but hands you exactly one clearly labeled bottle.

### loop variable capture
**Meaning:** A bug where closures or goroutines created in a loop all see the same loop variable and so its final value. Go changed this in version 1.22, giving each iteration its own variable for modules declaring that version or later.
**Usage:** "All the workers got the last ID, classic loop variable capture on the old Go version."
**Related:** closure, go statement (go keyword), variable scope, late binding
**Plain:** Several saved actions all look at one shared counter, so they all end up seeing its last value.
**Simple:** Five guests are told the dish is whatever the chalkboard says. By serving time it shows only the last one written.

### fmt package (Println, Sprintf, Errorf)
**Meaning:** Go's standard package for formatted input and output. Println writes values to standard output, Sprintf builds a string from a format, and Errorf creates an error, wrapping another with %w.
**Usage:** "Use Sprintf to build the key and Errorf to add context to the error."
**Related:** error wrapping in Go (errors.Is, errors.As), format string, io.Reader and io.Writer, logging (log level)
**Plain:** The Go toolbox for printing messages and putting values into text.
**Simple:** A form letter with gaps: you supply the name and date, and it fills them into the sentence.
