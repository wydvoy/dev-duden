### exceptions (exception)
**Meaning:** An anomalous or exceptional condition at runtime that transfers control to a handler; separates error-handling logic from normal flow.
**Usage:** "The parser throws a SyntaxError when it encounters unexpected tokens."
**Related:** error propagation, raise, throw, finally
**Plain:** An exception is a signal that something unusual went wrong while the program runs. It jumps straight to code set up to deal with it, keeping error handling apart from normal steps.
**Simple:** A cook spots the milk is spoiled, stops making the cake, and calls the manager, who decides what to do.

### result type (Result / Outcome)
**Meaning:** A sum type that represents either a successful value (Ok/Right) or an error (Err/Left); forces explicit error handling.
**Usage:** "The parse function returns a Result<AST, ParseError> so callers must handle both branches."
**Related:** exceptions, error propagation, maybe type, sum type
**Plain:** A value that holds either a successful result or an error, never both. Code that receives it must check which one it got before using it.
**Simple:** A sealed envelope from the exam office holds either your grade or a note saying it is missing, and you must open it to see which.

### error propagation (error propagation)
**Meaning:** The mechanism by which errors travel up the call stack; can be implicit (exceptions) or explicit (result types).
**Usage:** "Using ? operator propagates the error upward without a full try-catch block."
**Related:** exceptions, result type, finally, error handling
**Plain:** How an error moves from the place it happened up through the functions that called it, either automatically or by each function passing it on.
**Simple:** A shop clerk cannot fix a refund problem, so they pass it to the manager, who passes it to head office.

### panic (panic)
**Meaning:** A runtime error that immediately aborts the current thread or task; typically used for unrecoverable bugs.
**Usage:** "Index out of bounds panics the runtime in debug mode, but returns None in release."
**Related:** exception, error propagation, unrecoverable, abort
**Plain:** An error that stops the current task or thread immediately. It is usually reserved for bugs the program cannot sensibly recover from.
**Simple:** A game hits an impossible situation, like a level with no exit, and just closes instead of continuing in a broken state.

### unwind semantics (unwind)
**Meaning:** Stack unwinding that runs destructors and cleanup handlers as the call stack is popped during a panic or exception.
**Usage:** "RAII objects run their destructors during stack unwinding after a panic."
**Related:** destructor, panic, resume, stack unwinding
**Plain:** When an error or panic happens, the program backs out of each unfinished function in turn, running cleanup code for each one as it leaves.
**Simple:** Leaving a hotel in an emergency, you close each door and turn off each light behind you on your way out.

### catch (catch)
**Meaning:** A block that declares interest in a particular exception type; execution resumes inside the block when thrown.
**Usage:** "The catch block logs the error and returns a default value to the caller."
**Related:** exception, finally, rethrow, error handling
**Plain:** A block of code that says which kind of error it handles. When that error is thrown, the program jumps into this block and continues from there.
**Simple:** A safety net under a tightrope walker catches them if they fall, so the show can go on.

### finally (finally)
**Meaning:** A block that executes after try/catch regardless of whether an exception was thrown or caught; used for cleanup.
**Usage:** "Finally ensures the file descriptor is closed whether the operation succeeds or fails."
**Related:** exception, try, catch, cleanup
**Plain:** A block of code that always runs after a try and catch, whether or not an error happened. It is often used for cleanup.
**Simple:** Whether the cake turns out well or burns, you always turn off the oven at the end.

### raise (raise / throw)
**Meaning:** Explicitly signal an exception or error condition; transfers control to the nearest handler.
**Usage:** "Raise a ValueError when the input validation fails."
**Related:** exception, throw, abort, trigger
**Plain:** To deliberately signal an error, which makes the program jump to the nearest code set up to handle it.
**Simple:** A referee sees a foul and blows the whistle, stopping play so the right person can deal with it.

### assertion (assertion)
**Meaning:** A statement that checks a condition expected to always be true; if false, the program may abort or throw.
**Usage:** "Assert that the buffer size is positive before the memory copy operation."
**Related:** precondition, postcondition, runtime check, invariant
**Plain:** A line of code that checks something the programmer believes must always be true. If it turns out false, the program may stop or report an error.
**Simple:** Before baking, you check the oven is on. If it is somehow off, you stop right there instead of putting the cake in.

### contract (contract / design by contract)
**Meaning:** Preconditions, postconditions, and invariants that formalize the expected behavior of a function or module.
**Usage:** "The function's contract requires that the input list is non-empty; violating it triggers a precondition failure."
**Related:** precondition, postcondition, invariant, Design by Contract
**Plain:** A set of written rules for a function: what must be true before it runs, what will be true after, and what must always stay true.
**Simple:** A car rental deal: you bring it back with a full tank, and they promise it starts and has working brakes.

### precondition (precondition)
**Meaning:** A condition that must hold before a function or operation executes; violating it is undefined or throws.
**Usage:** "The sort function's precondition requires the comparator to establish a total order."
**Related:** contract, postcondition, invariant, assumption
**Plain:** A condition that must be true before a function runs. If it is broken, the function may fail or behave unpredictably.
**Simple:** A recipe says "start with a preheated oven." If you skip that, the cake may not bake properly.

### postcondition (postcondition)
**Meaning:** A condition that must hold after a function or operation completes; used to verify correctness.
**Usage:** "The postcondition ensures the output vector is sorted in ascending order."
**Related:** contract, precondition, invariant, postcondition
**Plain:** A condition that must be true after a function finishes. Checking it helps confirm the function did its job correctly.
**Simple:** After a dishwasher cycle, every plate should be clean. If one is dirty, something went wrong.

### defensive programming (defensive programming)
**Meaning:** A coding practice that assumes failures will occur and inserts checks, defaults, and guards to withstand unexpected input.
**Usage:** "Defensive programming validates the URL scheme before constructing the network request."
**Related:** assert, guard clause, input validation, error handling
**Plain:** A way of coding that assumes things will go wrong, adding checks, safe default values and guards so unexpected input does not break the program.
**Simple:** A sign-up form checks that the age box holds a sensible number before saving it, instead of trusting whatever was typed.

### fail-fast (fail-fast)
**Meaning:** A strategy that reports errors as soon as they are detected, rather than attempting recovery or continuing in an inconsistent state.
**Usage:** "The service fails fast on startup if the database connection cannot be established."
**Related:** defensive programming, error handling, abort, panic
**Plain:** A strategy of reporting an error as soon as it is found, instead of trying to carry on in a possibly broken state.
**Simple:** A coffee machine notices the water tank is empty and shows a warning right away instead of making a cup of hot air.

### error code (error code)
**Meaning:** A numeric or symbolic code returned by a function to indicate the type of error that occurred; checked manually by the caller.
**Usage:** "The C function returns an error code; the caller must check it after every call."
**Related:** result type, error handling, status code, Err
**Plain:** A number or label a function returns to say which kind of error happened. The calling code must check it itself.
**Simple:** A vending machine shows "E3" on its screen, and you look up in the manual that E3 means "out of stock."

### error handling (error handling)
**Meaning:** The overall practice of detecting, reporting, and recovering from errors in a program; encompasses exceptions, result types, and defensive coding.
**Usage:** "Good error handling makes the program resilient to unexpected input and easier to debug."
**Related:** exception, result type, defensive programming, try-catch
**Plain:** The overall practice of noticing, reporting and recovering from things going wrong in a program, using tools like exceptions, error results and careful checks.
**Simple:** A navigation app loses signal, tells you so, keeps showing the last map, and reroutes once the signal returns.

### error boundary (error boundary)
**Meaning:** A component in UI frameworks that catches JavaScript errors in their child component tree and displays a fallback UI instead of crashing.
**Usage:** "The React error boundary catches runtime errors and shows a fallback screen."
**Related:** exception, UI, fallback, component
**Plain:** In user interface tools, a component that catches errors from the parts inside it and shows a backup screen instead of letting the whole page crash.
**Simple:** One video widget on a news page breaks, and a "This part couldn't load" box appears while the rest of the page works.

### sentinel value (sentinel)
**Meaning:** A special value used to indicate the end of a list, stream, or the occurrence of a specific error condition.
**Usage:** "Use -1 as a sentinel to indicate that no matching record was found."
**Related:** error code, special value, marker, signal
**Plain:** A special value that marks the end of a list or stream, or signals a particular problem, such as "nothing was found."
**Simple:** A queue of people ends with a sign reading "END". The counter keeps counting until it reaches the sign, then stops.

### error object (error object)
**Meaning:** An object that contains information about an error, including its type, message, and stack trace.
**Usage:** "The error object has properties: name, message, and stack; the catch block can inspect them."
**Related:** catch, properties, message, stack
**Plain:** An object that holds information about an error, such as its kind, a message and the list of function calls that led to it.
**Simple:** A car's warning light comes with a printout saying which part failed, what went wrong, and what you did just before.

### error state (error state)
**Meaning:** A persistent representation of an error condition in a system; may be logged, displayed, or used for recovery.
**Usage:** "The application enters an error state when the database connection fails three times in a row."
**Related:** error, condition, recovery, state
**Plain:** A lasting record inside a system that something has gone wrong. It may be logged, shown to people or used to decide how to recover.
**Simple:** A printer shows a red light and "paper jam" on its screen until someone opens it and clears the paper.

### error recovery (error recovery)
**Meaning:** The process of returning a program to a normal working state after an error has occurred.
**Usage:** "The runtime performs error recovery by rolling back the transaction and retrying the operation."
**Related:** exception, rollback, retry, resume
**Plain:** The process of getting a program back to normal working order after an error has happened.
**Simple:** A video game crashes in a level, then reloads your last save point so you can keep playing.

### error logging (error logging)
**Meaning:** The practice of recording error details to a log file or monitoring system for later analysis.
**Usage:** "Error logging captures the stack trace and context when an exception occurs."
**Related:** exception, logging, monitoring, record
**Plain:** Writing down details about errors to a log file or monitoring service so people can study them later.
**Simple:** A pilot writes each problem during the flight into a logbook so mechanics can check it after landing.

### error monitoring (error monitoring)
**Meaning:** The real-time observation of errors in a running system; often using tools like Sentry or Bugsnag.
**Usage:** "Error monitoring alerts the team when the error rate spikes above the threshold."
**Related:** error, alert, Sentry, threshold
**Plain:** Watching for errors in a running system as they happen, often using dedicated services that can alert people.
**Simple:** A smoke alarm watches the kitchen all day and beeps the moment smoke appears.

### error tracking (error tracking)
**Meaning:** The systematic assignment and follow-up of error instances across releases and deployments.
**Usage:** "Error tracking assigns a unique ID to each crash so it can be grouped and prioritized."
**Related:** error, ID, release, deployment
**Plain:** Keeping a record of each error and following it up across new versions and releases until it is dealt with.
**Simple:** A repair shop gives each broken bike a ticket number and checks off each one as it gets fixed.

### error grouping (error grouping)
**Meaning:** The process of clustering similar errors together under a common fingerprint; reduces noise in error reports.
**Usage:** "Sentry groups errors by fingerprint so the team sees one issue instead of dozens of variants."
**Related:** error, fingerprint, cluster, reduce
**Plain:** Putting similar errors together under one shared label, so a team sees one issue instead of many near-copies.
**Simple:** A teacher sorts a pile of complaints and finds fifty are all about the same broken door.

### error prioritization (error prioritization)
**Meaning:** The ranking of errors by severity, frequency, or impact to determine which fixes are addressed first.
**Usage:** "The team triages errors by prioritization: crashes get fixed before cosmetic issues."
**Related:** error, severity, frequency, triage
**Plain:** Ranking errors by how serious, how frequent or how harmful they are, to decide which ones to fix first.
**Simple:** A hospital nurse sees the person with a broken leg before the one with a scraped knee.

### error severity (error severity)
**Meaning:** A classification of how serious an error is; often categorized as critical, high, medium, or low.
**Usage:** "A null pointer dereference is classified as critical severity because it can cause a crash."
**Related:** error, classification, critical, high
**Plain:** A label for how serious an error is, often sorted into levels like critical, high, medium or low.
**Simple:** A weather service marks storms as yellow, orange or red warnings depending on how dangerous they are.

### error frequency (error frequency)
**Meaning:** How often a particular error occurs in a system; used for prioritization and monitoring.
**Usage:** "The error frequency of the login failure is tracked hourly to detect brute-force attacks."
**Related:** error, monitor, detect, brute-force
**Plain:** How often a particular error happens in a system, used to decide what to fix first and to watch for changes.
**Simple:** A shop counts how many times this week the card reader refused a card, to see if it is getting worse.

### error rate (error rate)
**Meaning:** The number of errors occurring per unit of time or per operation; a key metric for system health.
**Usage:** "The error rate of the API endpoint is 0.5% per 1000 requests."
**Related:** error, per, time, operation
**Plain:** How many errors happen within a set amount of time or out of a set number of actions. Teams watch it to judge how healthy a system is.
**Simple:** Out of every hundred pizzas delivered, a shop counts how many arrived wrong.

### error budget (error budget)
**Meaning:** A quantified allowance of errors permitted in a service-level objective (SLO); exceeding it triggers actions.
**Usage:** "The error budget is 1% of requests; if exceeded, the team disables new deployments."
**Related:** SLO, permit, exceed, deployment
**Plain:** A fixed amount of errors a service is allowed within its reliability goal. Going over it triggers agreed actions, such as pausing new changes.
**Simple:** A kid gets three "late" passes per month. Using a fourth means no more sleepovers until next month.

### SLO (service-level objective)
**Meaning:** A defined goal for the level of service a system provides, expressed as a reliability target or error budget.
**Usage:** "The SLO is 99.9% availability per month; the error budget is the remaining 0.1%."
**Related:** error budget, availability, target, SLA
**Plain:** A goal a team sets for how reliable a service should be, such as how often it must be working. The gap allowed below perfect becomes its error budget.
**Simple:** A bus company aims for nearly every bus to arrive on time this month and tracks how many late ones it still has room for.

### SLA (service-level agreement)
**Meaning:** A contractual obligation between a service provider and a customer defining the expected level of service.
**Usage:** "The SLA guarantees 99.9% uptime per month; penalties apply if the SLA is violated."
**Related:** SLO, contract, uptime, service
**Plain:** A formal agreement between a service provider and a customer about the level of service promised, often with consequences if it is not met.
**Simple:** A pizza place promises delivery within a set time, or the pizza is free.

### error classification (error classification)
**Meaning:** The process of categorizing errors by type, source, or impact to guide debugging and fixes.
**Usage:** "Error classification groups bugs into categories: infrastructure, application, and network."
**Related:** error, category, type, source
**Plain:** Sorting errors into categories by kind, cause or impact to help decide how to investigate and fix them.
**Simple:** A mechanic sorts problems into engine, brakes or electrics before deciding who works on each car.

### error lifecycle (error lifecycle)
**Meaning:** The stages an error goes through from detection to resolution; typically includes discovery, triage, fix, and release.
**Usage:** "The error lifecycle starts with discovery in production, triage by the team, fix development, and release."
**Related:** error, discovery, triage, release
**Plain:** The stages an error goes through from being found to being fixed, usually discovery, ranking, fixing, and releasing the fix.
**Simple:** A pothole is reported, inspected, patched, and then the road reopens.

### error diagnosis (error diagnosis)
**Meaning:** The process of identifying the root cause of an error from its symptoms, stack trace, and context.
**Usage:** "Error diagnosis involves reading the stack trace, reproducing the bug, and identifying the faulty code path."
**Related:** error, root cause, stack trace, identify
**Plain:** Working out the real cause of an error from its symptoms, the list of function calls that led to it, and the surrounding situation.
**Simple:** A doctor hears your cough, asks questions, runs a test, and finds the real cause is an allergy.

### error report (error report)
**Meaning:** A structured document or system entry that captures details about an error for analysis and tracking.
**Usage:** "The error report includes the error type, message, stack trace, and environment details."
**Related:** error, details, message, stack
**Plain:** An organized record capturing details about an error, so it can be studied and followed up.
**Simple:** After a crash, a game asks "Send report?" and sends what happened, which level you were on, and your device type.

### error audit (error audit)
**Meaning:** A periodic review of error logs and patterns to identify systemic issues or improvement opportunities.
**Usage:** "The quarterly error audit revealed that most crashes were caused by a race condition in the worker pool."
**Related:** error, review, pattern, systemic
**Plain:** A regular review of error records and trends to spot deeper, recurring problems or chances to improve.
**Simple:** Every few months a shop owner reads all customer complaints and notices most mention the same slow checkout.

### error drift (error drift)
**Meaning:** The gradual change in the nature or frequency of errors over time; may indicate emerging systemic problems.
**Usage:** "Error drift was observed: previously rare timeouts became common after the schema change."
**Related:** error, change, systemic, problem
**Plain:** A gradual change in what kinds of errors happen or how often, which can be an early sign of a growing problem.
**Simple:** A once-rare squeak in your bike gets a little more frequent every week, hinting something is wearing out.

### error fatigue (error fatigue)
**Meaning:** A state where developers become desensitized to frequent errors, leading to reduced alertness and delayed fixes.
**Usage:** "The team suffers from error fatigue after the weekly spike alerts fire every day."
**Related:** error, alert, desensitized, attention
**Plain:** When developers see so many errors or alerts that they stop paying close attention, so real problems get fixed later.
**Simple:** A car alarm on your street goes off every night, so when a real break-in happens, nobody looks outside.

### error fatigue syndrome (error fatigue)
**Meaning:** A occupational hazard where constant exposure to error alerts reduces effectiveness in responding to them.
**Usage:** "Burnout and error fatigue syndrome affect on-call engineers on high-volume services."
**Related:** error, alert, burnout, engineer
**Plain:** A work hazard where constant exposure to error alerts makes people worse at responding to them over time.
**Simple:** A night-shift worker whose pager buzzes all night starts ignoring it, even when a real emergency comes in.

### error handling pattern (error handling pattern)
**Meaning:** A conventional approach to handling errors in a specific language or framework; language-specific best practices.
**Usage:** "In Go, the error handling pattern is to check the error return value immediately after the function call."
**Related:** pattern, language, convention, Go
**Plain:** The usual, agreed way of handling errors in a particular programming language or tool.
**Simple:** In one family everyone checks the mailbox right after getting home; that is simply how the household does it.

### error handling best practice (best practice)
**Meaning:** Recommended guidelines for robust error handling in software; language- and context-dependent.
**Usage:** "Always handle errors explicitly; avoid swallowing exceptions or returning null."
**Related:** guideline, robust, exception, null
**Plain:** Recommended habits for handling errors reliably. What counts as best depends on the language and the situation.
**Simple:** A swimming coach teaches: always check the water depth before diving, and never swim alone.

### error handling anti-pattern (anti-pattern)
**Meaning:** A common but incorrect or harmful approach to error handling that should be avoided.
**Usage:** "Swallowing exceptions with a bare `except Exception: pass` is an anti-pattern that hides bugs."
**Related:** pattern, exception, hide, bug
**Plain:** A common way of handling errors that seems handy but causes harm, such as quietly ignoring an error so a bug stays hidden.
**Simple:** Putting tape over a car's warning light so it stops bothering you, while the engine problem keeps getting worse.

### error handling framework (framework)
**Meaning:** A library or platform providing consistent error handling across a codebase or organization; may include logging, reporting, and recovery.
**Usage:** "The team adopted an error handling framework that standardizes error types and reporting."
**Related:** library, platform, error type, reporting
**Plain:** A shared library or platform that makes a whole codebase or organization handle errors the same way, often including logging, reporting and recovery.
**Simple:** A company gives every store the same incident form and hotline, so problems are reported the same way everywhere.

### error middleware (error middleware)
**Meaning:** In web frameworks, middleware that catches errors thrown in request handlers and returns appropriate error responses.
**Usage:** "Express error middleware is the fourth argument to `app.use()` and handles thrown errors."
**Related:** Express, web, handler, catch
**Plain:** In web tools, a piece of code that catches errors from the parts handling incoming requests and sends back a suitable error reply.
**Simple:** A receptionist intercepts any failed order from the kitchen and calmly tells the customer what went wrong.

### error page (error page)
**Meaning:** A custom HTML page displayed to the user when an error occurs; often shows a friendly message and suggests next steps.
**Usage:** "The 404 error page not found; the 500 error page server error."
**Related:** 404, 500, user, display
**Plain:** A web page shown to visitors when something goes wrong, usually with a friendly message and suggestions for what to do next.
**Simple:** You click a broken link and see "Oops, this page isn't here. Try the homepage" instead of a blank screen.

### error response (error response)
**Meaning:** An API response that indicates an error; typically includes a status code and a machine-readable error body.
**Usage:** "The API returns a 422 Unprocessable Entity error response with details about the validation failure."
**Related:** API, status code, body, validation
**Plain:** A reply from a service saying a request failed, usually with a status number and a description a program can read.
**Simple:** You order an item that's sold out, and the shop's system replies "Order failed: item unavailable."

### error detail (error detail)
**Meaning:** Additional information about an error, such as field-level validation errors or debug context; included in the error response.
**Usage:** "The error detail lists which fields failed validation: `username: required, email: invalid`."
**Related:** error, validation, field, message
**Plain:** Extra information about an error, such as which form fields failed checks, included in the error reply.
**Simple:** A sign-up form says "Email: missing @ sign" right under the email box, not just "Something went wrong."

### error summary (error summary)
**Meaning:** A human-readable summary of an error; often displayed to the user in UI error components.
**Usage:** "The error summary reads: 'The form contains 3 errors; please correct them and resubmit.'"
**Related:** error, human-readable, user, summary
**Plain:** The program finds a problem and shows a short message. This message tells the user what went wrong, so they can fix it.
**Simple:** A game says 'Too many players!' when you try to start a match with more than five friends.

### error context (error context)
**Meaning:** Additional surrounding information captured alongside an error to aid in debugging; includes request ID, user ID, timestamps.
**Usage:** "The error context includes the request ID and user ID so the team can trace the failing request."
**Related:** error, context, request ID, timestamp
**Plain:** Extra surrounding information saved along with an error, such as which request and user were involved and when, to make finding the cause easier.
**Simple:** A lost-luggage report notes the flight number, passenger name and time, so the airline can trace the bag.

### error stack trace (error stack trace)
**Meaning:** A report of the active stack frames at a given point in the program's execution; shows the call chain leading to the error.
**Usage:** "The stack trace points to line 42 in the router where the null pointer was dereferenced."
**Related:** error, stack, frames, call chain
**Plain:** A report listing the chain of function calls that were active at a point in a program, showing the path that led to an error.
**Simple:** A trail of footprints in the snow shows every step you took from the door to where you slipped.

### error message (error message)
**Meaning:** A human-readable string describing what went wrong; displayed to the user or logged for developers.
**Usage:** "The error message reads: 'Failed to connect to database; check credentials and network.'"
**Related:** error, string, user, logged
**Plain:** A readable sentence saying what went wrong, shown to the user or written down for developers.
**Simple:** A cash machine screen says "Card expired. Please use another card."

### error name (error name)
**Meaning:** The constructor name or type identifier of an error; distinguishes between different error types in a catch block.
**Usage:** "Catch `TypeError` separately from `ReferenceError` using the error name."
**Related:** error, type, distinguish, catch
**Plain:** The name of an error's kind, which lets code tell different errors apart and handle each one differently.
**Simple:** A hospital sorts arriving patients by the label on their form: "broken arm" goes one way, "fever" another.

### error type (error type)
**Meaning:** The kind of error that occurred; categories include syntax, runtime, validation, and system errors.
**Usage:** "The error type is a validation error because the input does not match the expected schema."
**Related:** kind, runtime, validation, system
**Plain:** The category an error belongs to, such as a mistake in how code is written, a problem while running, bad input, or a system failure.
**Simple:** A mechanic first decides whether a car problem is the engine, the tires or the battery before fixing it.

### error code path (error code path)
**Meaning:** The sequence of function calls and line numbers that led to the error; often extracted from the stack trace.
**Usage:** "The error code path shows the request went through middleware, router, and handler before failing."
**Related:** error, path, stack trace, sequence
**Plain:** The list of function calls and line numbers a program passed through before an error happened. Developers usually pull it from the error report to trace where things went wrong.
**Simple:** A delivery fails. The tracking log shows warehouse, truck, then front door, so you see exactly where the package got lost.

### error recovery strategy (recovery strategy)
**Meaning:** A planned approach to returning a system to a healthy state after an error; may include retries, fallbacks, or degradation.
**Usage:** "The recovery strategy is to retry the operation three times with exponential backoff before giving up."
**Related:** error, retry, degradation, strategy
**Plain:** A planned way for a program to get back to working normally after an error. The plan may try again, switch to a backup, or keep running with fewer features.
**Simple:** Your video call drops. The app tries reconnecting twice, then switches to audio only so the call can keep going.

### error fallback (fallback)
**Meaning:** An alternative path or value provided when an error occurs; used in error handling to maintain functionality.
**Usage:** "If the primary database fails, the error fallback reads from the read-only replica."
**Related:** error, alternative, path, value
**Plain:** A backup path or value a program uses when something fails, so it can keep working instead of stopping.
**Simple:** A weather app can't reach its server, so it shows the last saved forecast instead of a blank screen.

### error degradation (degradation)
**Meaning:** A controlled reduction in functionality when errors exceed the error budget; the system remains operational at a lower level.
**Usage:** "Under error degradation, the API returns limited data instead of crashing completely."
**Related:** error, budget, controlled, functionality
**Plain:** When errors pile up past an agreed limit, a program deliberately switches off some features. It keeps running, just doing less.
**Simple:** A busy shopping site hides product reviews during a rush, but you can still browse and check out.

### error isolation (error isolation)
**Meaning:** Containing an error to a small part of the system so it cannot spread and cause a larger failure.
**Usage:** "Error isolation via the circuit breaker prevents the failure from spreading to other services."
**Related:** error, contain, spread, circuit breaker
**Plain:** Keeping an error trapped inside one small part of a program so it can't spread and break the rest.
**Simple:** One tab in your browser crashes. Only that tab shows a sad face; your other tabs keep working.

### error containment (error containment)
**Meaning:** The practice of limiting the scope of an error so it does not affect other components or services.
**Usage:** "Error containment is achieved by wrapping the database call in a try-catch with a fallback."
**Related:** error, limit, scope, component
**Plain:** Limiting how far an error reaches, so one failing piece does not disturb the other parts or services around it.
**Simple:** The comments section on a news site fails to load, but the article itself still displays normally.

### error propagation chain (propagation chain)
**Meaning:** The sequence in which an error moves up the call stack through multiple function levels; each level may add context or transform it.
**Usage:** "The error propagation chain adds context at each level: timeout, then connection error, then network failure."
**Related:** error, chain, transform, stack
**Plain:** The path an error travels as it is passed upward from one function to the one that called it. Each step can add details or change the error into a different one.
**Simple:** A message gets passed up a chain of managers; each adds a note: 'cable cut', then 'no internet', then 'store offline'.

### error wrap (error wrap)
**Meaning:** To add context to an error while passing it on, keeping the original inside. In Go this is done with `fmt.Errorf("load user: %w", err)`, after which `errors.Is` and `errors.As` can still find the original.
**Usage:** "Wrap the database error with 'user lookup failed', so the log shows where it happened."
**Related:** error unwrap, error, context, re-throw
**Plain:** Adding extra explanation to an existing error before passing it on, while keeping the original error inside it.
**Simple:** You forward a friend's 'card declined' text with your own note on top: 'Couldn't buy tickets because of this.'

### error unwrap (error unwrap)
**Meaning:** To retrieve the underlying cause from a wrapped error; common in Go with `errors.Unwrap()`.
**Usage:** "The error unwrap reveals the original database connection failure from the wrapped lookup error."
**Related:** error, wrap, underlying, Go
**Plain:** Pulling the original, inner error back out of an error that had extra explanation added around it.
**Simple:** You open a forwarded message and scroll past the notes to read the very first message underneath.

### error cause (error cause)
**Meaning:** The fundamental reason an error occurred; often the original exception or root bug that triggered the chain of events.
**Usage:** "The error cause is a null pointer dereference in the payment service's checkout function."
**Related:** error, root cause, trigger, chain
**Plain:** The basic reason an error happened, usually the first mistake or bug that set off the chain of later failures.
**Simple:** Your lights, fridge and router all stop. The real reason: one tripped switch in the fuse box.

### try/catch (try block, try/except)
**Meaning:** A language construct that runs code in a try block and transfers control to a catch (or except) block if an exception is thrown, often with a finally block that always runs for cleanup.
**Usage:** "Don't wrap the whole handler in one try/catch that swallows everything; catch the specific error."
**Related:** exception, finally, error handling, stack unwinding
**Plain:** A way of saying "try this, and if something goes wrong, do this instead" so the program can recover rather than crash.
**Simple:** Try to pay by card; if the card is declined, pay with cash instead of walking out.

### checked vs unchecked exceptions
**Meaning:** In Java, checked exceptions must be declared in a method's signature or caught, enforced by the compiler, while unchecked exceptions (runtime exceptions and errors) need not be. Most other languages use only unchecked exceptions.
**Usage:** "Wrap the IOException in an unchecked exception so every caller doesn't need a throws clause."
**Related:** exception handling, exception hierarchy (custom exception), error handling, Java
**Plain:** Some languages force programmers to handle certain kinds of errors in advance, while other errors are allowed to go unhandled.
**Simple:** Some forms make the 'emergency contact' field mandatory, while others leave it optional and hope nothing goes wrong.

### exception hierarchy (custom exception)
**Meaning:** Organizing error types by inheritance so code can catch a broad category or a specific case, and defining custom exception classes for domain errors. Callers can then handle, for example, all NetworkError subtypes in one place.
**Usage:** "Throw a PaymentDeclined that extends PaymentError so the checkout can catch the whole family."
**Related:** exception handling, checked vs unchecked exceptions, inheritance (class inheritance), error handling
**Plain:** Grouping kinds of errors into families, so a program can react to a whole family or just one specific problem.
**Simple:** A hospital triage: some staff handle any injury, while a specialist is called only for broken bones.

### errno
**Meaning:** A thread-local integer in C and POSIX that library and system calls set to a code like ENOENT or EINTR when they fail. It must be read right after the failing call, since later calls may overwrite it.
**Usage:** "open() returned -1; check errno before logging, or the printf may clobber it."
**Related:** POSIX (Portable Operating System Interface), error code mapping (errno translation), return code, error handling
**Plain:** A number set by the system that tells a C program why the last operation failed, such as 'file not found'.
**Simple:** A note left on the counter saying why the delivery failed; read it now, because the next courier will replace it.

### exception safety guarantee (basic, strong, nothrow)
**Meaning:** Promises about program state after an exception: basic means no leaks and valid but unspecified state, strong means the operation rolls back completely, and nothrow means it never throws. They come from C++ but apply to any language with exceptions.
**Usage:** "push_back gives the strong guarantee, so on failure the vector is unchanged."
**Related:** exception handling, copy-and-swap idiom, RAII (Resource Acquisition Is Initialization), invariant
**Plain:** A promise about what condition things are left in if an operation fails partway: still usable, fully undone, or guaranteed never to fail.
**Simple:** A bank transfer that either completes fully or leaves both accounts exactly as before, never halfway.

### null object pattern
**Meaning:** A design pattern that replaces null with an object implementing the expected interface but doing nothing or returning neutral defaults. Callers can then call methods without null checks.
**Usage:** "Return a NullLogger instead of null so the code can always call log() safely."
**Related:** design pattern, null pointer dereference, option type (Option / Maybe), default value
**Plain:** Instead of 'nothing', you hand over a stand-in that behaves politely and does nothing, so nobody trips over an empty value.
**Simple:** A blank placeholder on a team roster who just says 'pass' every turn, so the game never stalls.
