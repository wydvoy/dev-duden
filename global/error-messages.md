# Error messages

Common error messages and what they mean.

### error message
**Meaning:** Text a program shows or logs when something fails. A good one says what went wrong, where, and what can be done. Read it fully, including any code and stack trace, and keep secrets out of it.
**Usage:** "Paste the exact error message, not just 'it doesn't work'."
**Related:** logging, debugging, error tracking service, developer experience (DX)
**Plain:** The note a program gives you when it can't do something, often with a clue about why.
**Simple:** A car dashboard light that says "door open" helps far more than one that only says "problem".

### 404 Not Found
**Meaning:** The HTTP status code meaning the server found nothing for the requested address. Typical causes are a mistyped URL, a deleted page, a wrong API route or a missing deployment file.
**Usage:** "The endpoint returns 404, did you forget the version prefix in the path?"
**Related:** 500 Internal Server Error, 400 Bad Request, 401 Unauthorized vs 403 Forbidden
**Plain:** The website is there, but the particular page you asked for isn't.
**Simple:** You reach the right building, but there is no room with that number.

### 500 Internal Server Error
**Meaning:** The generic HTTP status for an unexpected failure on the server, often an unhandled exception or bad configuration. The response usually says little on purpose, so the cause has to be found in the server logs.
**Usage:** "We're getting a 500 on checkout, check the logs for the stack trace."
**Related:** HTTP status code, logging, error tracking service
**Plain:** Something broke on the website's side, not because of anything you typed wrong in the address.
**Simple:** A vending machine takes your order, jams inside and only shows "sorry, something went wrong".

### 502, 503 and 504 errors (bad gateway, service unavailable)
**Meaning:** HTTP server errors common behind proxies and load balancers. 502 means an upstream server sent an invalid response, 503 that the service can't handle requests right now, and 504 that the upstream didn't answer in time.
**Usage:** "The 502s started when the app container kept restarting behind the proxy."
**Related:** 500 Internal Server Error, connection refused (ECONNREFUSED), connection timed out (ETIMEDOUT)
**Plain:** The front door of the website works, but the server behind it is broken, overloaded or too slow.
**Simple:** A receptionist tells you the person upstairs gave a garbled answer, is too busy, or never picked up.

### 401 Unauthorized vs 403 Forbidden
**Meaning:** 401 means the request lacks valid credentials, so logging in or sending a fresh token may help. 403 means the server understood the request but refuses it, typically because the account lacks permission.
**Usage:** "401 means your token expired, 403 means you're not an admin."
**Related:** permission denied (EACCES), 404 Not Found, 400 Bad Request
**Plain:** One says "I don't know who you are", the other "I know who you are, and you may not do this".
**Simple:** Without a staff badge you can't enter the building. With a badge you still can't open the safe.

### 400 Bad Request
**Meaning:** The HTTP status for a request the server won't process because of a client mistake, such as malformed JSON, a missing parameter or an invalid header. Repeating it unchanged will fail again.
**Usage:** "The API sends 400 because the date isn't in the expected format."
**Related:** data validation, unexpected token (parse error), 404 Not Found, 500 Internal Server Error
**Plain:** The server is saying that what you sent doesn't make sense to it.
**Simple:** A form handed back because half of it is filled in wrong.

### connection refused (ECONNREFUSED)
**Meaning:** A network error where the target machine actively rejected the connection, usually because no program listens on that port. Check that the service runs, and that host, port and listening address are right.
**Usage:** "ECONNREFUSED on 5432, is the database even running?"
**Related:** connection timed out (ETIMEDOUT), port already in use (EADDRINUSE), connection reset (ECONNRESET)
**Plain:** You reached the computer, but nothing there is accepting calls at that spot.
**Simple:** You knock on the right house but the shop inside is shut, and you are turned away at once.

### connection timed out (ETIMEDOUT)
**Meaning:** A network error where no response arrived within the time limit. Common causes are a firewall silently dropping packets, a wrong address, an unreachable host or a heavily overloaded server.
**Usage:** "It times out instead of refusing, I bet a firewall rule is missing."
**Related:** connection refused (ECONNREFUSED), connection reset (ECONNRESET), DNS lookup failed
**Plain:** The program waited for an answer and none came, so it gave up.
**Simple:** You ring someone and it just rings and rings until you hang up.

### connection reset (ECONNRESET)
**Meaning:** A network error where an established connection was closed abruptly by the other side or something in between. Causes include a crashed or restarting server, an idle timeout in a proxy or reusing a dead pooled connection.
**Usage:** "We see random ECONNRESET, probably the load balancer cutting idle connections."
**Related:** connection refused (ECONNREFUSED), connection timed out (ETIMEDOUT), load balancer
**Plain:** The two sides were talking and the line was suddenly cut.
**Simple:** Your friend's phone dies in the middle of a sentence.

### port already in use (EADDRINUSE)
**Meaning:** A program can't start listening because another process, often a forgotten earlier run, already holds that address and port. Stop that process or choose a different port.
**Usage:** "EADDRINUSE on 3000, an old dev server is still running somewhere."
**Related:** connection refused (ECONNREFUSED), command not found, tunnel to localhost
**Plain:** Two programs want the same numbered network door, and only one can have it.
**Simple:** You try to park in your usual space and someone's car, maybe your own second one, is already there.

### DNS lookup failed (ENOTFOUND, NXDOMAIN)
**Meaning:** A host name couldn't be translated into an IP address. NXDOMAIN means the domain name doesn't exist. Typical causes are typos, missing or not yet visible DNS records, or a broken resolver or network.
**Usage:** "ENOTFOUND for the API host, there's a typo in the environment variable."
**Related:** connection timed out (ETIMEDOUT), 404 Not Found, certificate error
**Plain:** DNS, the Domain Name System, is the internet's address book. This error means the name wasn't found in it.
**Simple:** You want to call a friend, but the name isn't in any phone book, so you have no number to dial.

### certificate error (certificate expired)
**Meaning:** A TLS connection is rejected because the server's certificate can't be trusted: expired, issued for another name, signed by an unknown authority or missing part of the chain. A wrong system clock can cause it too. Don't just disable verification.
**Usage:** "The certificate expired last night, set up auto-renewal this time."
**Related:** connection reset (ECONNRESET), DNS lookup failed, TLS certificate (SSL certificate)
**Plain:** The program can't confirm that the server really is who it claims to be, so it warns you or stops.
**Simple:** Someone shows an ID card that has expired or carries another name, and you don't let them in.

### permission denied (EACCES)
**Meaning:** The operating system refused an operation because the user or process lacks the rights, for example to write a file or bind a privileged port. Check ownership and permissions before reaching for administrator rights.
**Usage:** "Don't just run it with sudo, fix the folder ownership."
**Related:** 401 Unauthorized vs 403 Forbidden, no such file or directory (ENOENT), security engineer
**Plain:** The computer won't let this account or program do that action.
**Simple:** A filing cabinet that only your manager has the key to.

### command not found
**Meaning:** The shell couldn't find a program with the typed name. It may not be installed, may be misspelled, or its folder may be missing from PATH, sometimes until a new terminal is opened.
**Usage:** "Command not found right after installing? Open a new terminal so PATH updates."
**Related:** no such file or directory (ENOENT), version manager (nvm, pyenv), permission denied (EACCES)
**Plain:** You typed the name of a tool the computer can't locate. PATH is the list of folders it searches.
**Simple:** You ask for the scissors, but they aren't in any of the drawers you're allowed to check.

### no such file or directory (ENOENT)
**Meaning:** A program tried to use a path that doesn't exist. Common causes are typos, wrong upper or lower case, a relative path resolved from an unexpected working directory or a build step that never created the file.
**Usage:** "ENOENT in CI only, the file name casing doesn't match."
**Related:** command not found, module not found (ImportError), permission denied (EACCES)
**Plain:** The computer looked where you told it and there is nothing there.
**Simple:** A note says "the key is under the blue pot", but there is no blue pot.

### module not found (ImportError)
**Meaning:** The program can't locate a module or package it imports. Check that it is installed in the environment actually in use, spelled correctly and on the import path. Python also raises ImportError when a name can't be imported from a module.
**Usage:** "Module not found in production, you added it as a dev dependency."
**Related:** virtual environment (venv), vendor directory, version conflict, no such file or directory (ENOENT)
**Plain:** The program needs a building block of code that it can't find.
**Simple:** A recipe calls for a spice that isn't in your cupboard, maybe because you bought it for the other kitchen.

### NullPointerException (NullReferenceException)
**Meaning:** An error from using a reference that points to no object, such as calling a method on null. The first is Java's name, the second .NET's. The stack trace shows where, and the fix is often where the value should have been set.
**Usage:** "NullPointerException on line 42, the user lookup returns nothing for guests."
**Related:** null object pattern, undefined is not a function, key error (missing key), type checker
**Plain:** The program tries to use a thing that was never actually there.
**Simple:** Trying to pour from a teapot that you thought was on the table, but there is no teapot.

### undefined is not a function
**Meaning:** A JavaScript TypeError raised when code calls something that isn't a function, often a misspelled method, a wrong import or an object that doesn't have the expected member. Modern engines usually name the expression.
**Usage:** "Undefined is not a function, you imported the default instead of the named export."
**Related:** NullPointerException (NullReferenceException), module not found (ImportError), type checker
**Plain:** The code tries to run an action that doesn't exist where it is looking.
**Simple:** Pressing a button on a remote that isn't connected to anything.

### index out of range (out of bounds)
**Meaning:** Access to a position outside a list or array, such as item 5 in a list of five when counting starts at zero. Most languages raise an error, while C and C++ may silently read or corrupt memory.
**Usage:** "Index out of range on an empty list, check the length first."
**Related:** matrix (2D array, grid), key error (missing key), buffer
**Plain:** The program asks for an item number that the list doesn't have.
**Simple:** Asking for the sixth egg from a carton that holds five.

### key error (missing key)
**Meaning:** A lookup in a dictionary or map used a key that isn't there. Python raises KeyError, while some languages return an empty value instead. Check for the key, provide a default or validate the input first.
**Usage:** "KeyError 'email', some of the imported records don't have that field."
**Related:** index out of range (out of bounds), data validation, NullPointerException (NullReferenceException)
**Plain:** The program looks up a label that doesn't exist in its list of labeled values.
**Simple:** Opening the contacts to find "Dentist" when you never saved one.

### unexpected token (parse error)
**Meaning:** The parser met a symbol or word where the grammar doesn't allow it, such as a stray comma or missing bracket. The real mistake is often just before the reported spot. In web apps it can mean HTML arrived where JSON was expected.
**Usage:** "Unexpected token '<' means the API returned an HTML error page, not JSON."
**Related:** syntax highlighting, linter warning, 400 Bad Request
**Plain:** The computer is reading your text or code and hits something that doesn't fit the rules of the language.
**Simple:** A sentence like "I went to the, and home" makes a reader stumble right at the odd spot.

### division by zero
**Meaning:** Dividing by zero has no defined result. Integer division usually raises an error, while floating point arithmetic in many languages yields infinity or NaN that can spread silently. It often happens with empty lists when computing averages.
**Usage:** "The average crashes when there are no orders yet, that's a division by zero."
**Related:** data validation, index out of range (out of bounds), error message
**Plain:** The program was asked to split something into zero parts, which makes no sense.
**Simple:** Sharing a cake among nobody: there is no answer to how big each piece is.

### out of memory error (OOM)
**Meaning:** A program asks for more memory than is available or allowed and fails, or the system kills it, as the Linux OOM killer does. Causes include leaks, loading huge data at once and limits set too low.
**Usage:** "The container was OOM killed, we're reading the whole file into memory."
**Related:** buffer, stream processing, maximum call stack size exceeded, no space left on device
**Plain:** The program ran out of working space in the computer and had to stop.
**Simple:** A desk so piled with papers that not one more fits, and the work comes to a halt.

### maximum call stack size exceeded
**Meaning:** A JavaScript RangeError raised when functions are nested deeper than the engine allows, almost always through recursion that never reaches its end case or two functions calling each other endlessly.
**Usage:** "The setter assigns to itself, hence maximum call stack size exceeded."
**Related:** stack data structure (LIFO), debugging, out of memory error (OOM)
**Plain:** A piece of code keeps calling itself without end until the computer refuses to go on.
**Simple:** A note that says "read this note again" would keep you busy forever, so someone has to stop you.

### no space left on device (ENOSPC)
**Meaning:** A write failed because the file system is full. It can also mean a related limit was hit, such as no free inodes or file watchers. Logs, caches, temporary files and old container images are frequent culprits.
**Usage:** "The build fails with ENOSPC, prune the old Docker images."
**Related:** retention policy, logging, out of memory error (OOM), watch mode
**Plain:** There is no more room on the disk to save anything.
**Simple:** A bookshelf packed so tight that a new book can't be pushed in anywhere.

### version conflict (peer dependency conflict)
**Meaning:** Two packages require incompatible versions of the same dependency, so the package manager can't satisfy both. A peer dependency is one a plugin expects the host project to provide. Updating or pinning compatible versions resolves it.
**Usage:** "The plugin wants the old major version of React, that's the peer dependency error."
**Related:** module not found (ImportError), virtual environment (venv), vendor directory, version manager
**Plain:** Different parts of a program insist on different editions of the same building block.
**Simple:** Two appliances need different plugs, but there is only one socket on that wall.

### SSH key rejected (Permission denied publickey)
**Meaning:** The error a server returns when none of the SSH keys your client offers is accepted. Typical causes are a public key that was never added to the account or server, the wrong user name, a key that isn't loaded, or file permissions that are too open.
**Usage:** "I get Permission denied (publickey) on push, probably because this laptop's key isn't on my Git account yet."
**Related:** SSH (Secure Shell), public key, private key, SSH agent
**Plain:** The server doesn't recognize the digital key your computer shows, so it won't let you in. SSH (Secure Shell) is a protected way to log in to another computer.
**Simple:** Your key card was never registered at the front desk, so the door stays shut even though you really do work there.

### fatal: not a git repository
**Meaning:** Git's message when you run a command in a folder that isn't inside a repository, meaning neither it nor any parent folder holds the Git data. Change into the project folder, or run git init or git clone first.
**Usage:** "It says fatal: not a git repository because you're one folder above the project."
**Related:** repository (repo), git init, git clone, working directory
**Plain:** You asked Git, the tool that tracks changes to files, to do something in a folder it isn't tracking. Usually you're just in the wrong folder.
**Simple:** Asking for your account balance at a bakery. The question is fine, you're only standing in the wrong place.

### too many open files (EMFILE)
**Meaning:** The error a program gets when it hits the operating system's limit on files, sockets and other handles it may hold open at once. It usually points to a leak where things are never closed, though a busy program may simply need a higher limit.
**Usage:** "The tool crashes with EMFILE after an hour, so something is opening config files and never closing them."
**Related:** file descriptor, resource leak, ulimit, socket
**Plain:** A program may only have a certain number of files open at the same time. This message means it has reached that number.
**Simple:** You keep taking books off the shelf and never put any back, until your desk has no room for another one.

### build failed (compilation error)
**Meaning:** The process that turns source code into a runnable program stopped without producing one, often because of a syntax mistake, a type mismatch or a missing dependency. The first error in the output is usually the one to fix, since later ones often follow from it.
**Usage:** "The build failed on the server, scroll up to the first error and ignore the forty after it."
**Related:** compiler, syntax error, dependency, build log
**Plain:** The computer couldn't turn the written code into a working program. It normally says which file and line caused the problem.
**Simple:** A print shop refuses your document because one page is broken, so no booklet comes out at all.

### deprecation warning
**Meaning:** A notice that a function, setting or feature still works but is planned for removal, usually with a suggested replacement. Ignoring it can mean that a later upgrade breaks the code.
**Usage:** "The upgrade works, but we get a deprecation warning for the old login call, so put it on the backlog."
**Related:** breaking change, migration guide, semantic versioning, upgrade
**Plain:** A message saying that something you use is outdated. It works for now, but you should switch before it disappears.
**Simple:** A sign at a bus stop says this line stops running next season. Today the bus still comes, so plan another route now.

### warning vs error
**Meaning:** An error stops a build or operation because it can't be completed correctly. A warning reports something suspicious but lets the work continue, although many teams configure their tools to treat warnings as errors.
**Usage:** "It's only a warning, but that unused result is probably a real bug, so don't just ignore it."
**Related:** linter, compiler, log level, deprecation warning
**Plain:** An error means it didn't work. A warning means it worked, but something looks risky and deserves a look.
**Simple:** A car that won't start is an error. A fuel light that comes on while you're still driving is a warning.

### silent failure (swallowed exception)
**Meaning:** Something goes wrong but nothing reports it, often because code catches an error and then ignores it. The program carries on as if all were well, and the damage is noticed much later and far from the cause.
**Usage:** "The catch block is empty, so failed uploads vanish without a trace."
**Related:** exception, error handling, logging, fail fast
**Plain:** Something didn't work, but no message appeared. People believe it succeeded until they find out the hard way.
**Simple:** A letter that can't be delivered is thrown away instead of returned, so the sender thinks it arrived.

### turn it off and on again (restart fix)
**Meaning:** Fixing a problem by restarting a program or device, which throws away bad temporary state such as stuck connections or full memory. It restores service quickly but leaves the cause in place, so save the logs first if you want to find it.
**Usage:** "A restart got it working again, but grab the logs before you do it next time."
**Related:** reboot, root cause, memory leak, log file
**Plain:** Switching something off and back on lets it start fresh. That often helps, but the problem can return because nothing was repaired.
**Simple:** Shaking out a tangled blanket and laying it flat again. It looks fine, but whatever tangled it can do so again.

### blue screen and kernel panic
**Meaning:** The whole operating system stops because its core hit an error it can't safely recover from. Windows shows a blue screen (black in newer versions) with a stop code, while Linux and macOS call it a kernel panic. Faulty drivers and failing hardware are common causes.
**Usage:** "The machine blue-screens whenever the new driver loads, send me the stop code."
**Related:** kernel, device driver, crash dump, stop code
**Plain:** The entire computer gives up and has to restart, not just one app. It does this to avoid damaging your data.
**Simple:** One broken appliance gets unplugged. A dangerous fault in the main wiring trips the breaker and the whole house goes dark.

### cryptic error message
**Meaning:** An error text that doesn't tell you what went wrong or what to do, such as a bare number or "something failed". Searching for the exact wording together with the tool name and version, and reading the logs around it, usually gives the missing context.
**Usage:** "The message just says unexpected error 1, so I turned on verbose logging to see more."
**Related:** error code, stack trace, verbose mode, log file
**Plain:** A message that confuses more than it helps. Copying it into a search engine, along with the program's name, is a normal first step.
**Simple:** A warning lamp on a washing machine that only blinks. You need the manual to learn it means the filter is clogged.

### error code
**Meaning:** A short number or name that identifies one particular kind of failure, so people and programs can react to it without parsing a sentence. It stays the same when the message text is reworded or translated.
**Usage:** "Check the error code instead of the message, the message changes with the user's language."
**Related:** error message, exit code, HTTP status code, error handling
**Plain:** A label for a specific problem. You can look it up to find out what it means and how to fix it.
**Simple:** A vending machine shows E4 and the service manual says E4 means the coin slot is jammed.

### fail fast (fail early)
**Meaning:** A design habit of stopping with a clear error as soon as something is wrong, such as a missing setting at startup, instead of carrying on with bad data. It keeps the failure close to its cause.
**Usage:** "Fail fast if the database address is missing, don't let it blow up on the first customer request."
**Related:** input validation, assertion, silent failure, error handling
**Plain:** When a program notices a problem, it says so right away rather than limping on and breaking somewhere else.
**Simple:** Checking that you have all the ingredients before you start baking, not when the dough is half made.
