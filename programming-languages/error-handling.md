### exceptions (exception)
**Meaning:** An anomalous or exceptional condition at runtime that transfers control to a handler; separates error-handling logic from normal flow.
**Usage:** "The parser throws a SyntaxError when it encounters unexpected tokens."
**Related:** error propagation, try-catch, raise, throw, finally, call stack unwinding

### result type (Result / Outcome)
**Meaning:** A sum type that represents either a successful value (Ok/Right) or an error (Err/Left); forces explicit error handling.
**Usage:** "The parse function returns a Result<AST, ParseError> so callers must handle both branches."
**Related:** exceptions, error propagation, maybe type, sum type, Either, checked error

### error propagation (error propagation)
**Meaning:** The mechanism by which errors travel up the call stack; can be implicit (exceptions) or explicit (result types).
**Usage:** "Using ? operator propagates the error upward without a full try-catch block."
**Related:** exceptions, result type, try-catch, finally, error handling, bail out

### panic (panic)
**Meaning:** A runtime error that immediately aborts the current thread or task; typically used for unrecoverable bugs.
**Usage:** "Index out of bounds panics the runtime in debug mode, but returns None in release."
**Related:** exception, error propagation, unrecoverable, abort, unwind, crash

### unwind semantics (unwind)
**Meaning:** Stack unwinding that runs destructors and cleanup handlers as the call stack is popped during a panic or exception.
**Usage:** "RAII objects run their destructors during stack unwinding after a panic."
**Related:** destructor, cleanup, exception, panic, resume, stack unwinding

### catch (catch)
**Meaning:** A block that declares interest in a particular exception type; execution resumes inside the block when thrown.
**Usage:** "The catch block logs the error and returns a default value to the caller."
**Related:** exception, try, finally, rethrow, error handling, exception handler

### finally (finally)
**Meaning:** A block that executes after try/catch regardless of whether an exception was thrown or caught; used for cleanup.
**Usage:** "Finally ensures the file descriptor is closed whether the operation succeeds or fails."
**Related:** exception, try, catch, cleanup, resource release, guarantee

### raise (raise / throw)
**Meaning:** Explicitly signal an exception or error condition; transfers control to the nearest handler.
**Usage:** "Raise a ValueError when the input validation fails."
**Related:** exception, throw, error signaling, propagate, abort, trigger

### assertion (assertion)
**Meaning:** A statement that checks a condition expected to always be true; if false, the program may abort or throw.
**Usage:** "Assert that the buffer size is positive before the memory copy operation."
**Related:** precondition, postcondition, runtime check, debugging, invariant, fail fast

### contract (contract / design by contract)
**Meaning:** Preconditions, postconditions, and invariants that formalize the expected behavior of a function or module.
**Usage:** "The function's contract requires that the input list is non-empty; violating it triggers a precondition failure."
**Related:** precondition, postcondition, invariant, Design by Contract, DBC, formal semantics

### precondition (precondition)
**Meaning:** A condition that must hold before a function or operation executes; violating it is undefined or throws.
**Usage:** "The sort function's precondition requires the comparator to establish a total order."
**Related:** contract, postcondition, invariant, postcondition, assumption, fail fast

### postcondition (postcondition)
**Meaning:** A condition that must hold after a function or operation completes; used to verify correctness.
**Usage:** "The postcondition ensures the output vector is sorted in ascending order."
**Related:** contract, precondition, invariant, postcondition, verification, correctness

### defensive programming (defensive programming)
**Meaning:** A coding practice that assumes failures will occur and inserts checks, defaults, and guards to withstand unexpected input.
**Usage:** "Defensive programming validates the URL scheme before constructing the network request."
**Related:** assert, guard clause, input validation, fail fast, error handling, robustness

### fail-fast (fail-fast)
**Meaning:** A strategy that reports errors as soon as they are detected, rather than attempting recovery or continuing in an inconsistent state.
**Usage:** "The service fails fast on startup if the database connection cannot be established."
**Related:** defensive programming, error handling, abort, panic, sentinel, early exit

### error code (error code)
**Meaning:** A numeric or symbolic code returned by a function to indicate the type of error that occurred; checked manually by the caller.
**Usage:** "The C function returns an error code; the caller must check it after every call."
**Related:** exception, result type, error handling, manual check, status code, Err

### error handling (error handling)
**Meaning:** The overall practice of detecting, reporting, and recovering from errors in a program; encompasses exceptions, result types, and defensive coding.
**Usage:** "Good error handling makes the program resilient to unexpected input and easier to debug."
**Related:** exception, result type, defensive programming, try-catch, recovery, robustness

### error boundary (error boundary)
**Meaning:** A component in UI frameworks that catches JavaScript errors in their child component tree and displays a fallback UI instead of crashing.
**Usage:** "The React error boundary catches runtime errors and shows a fallback screen."
**Related:** exception, try-catch, UI, fallback, component, crash prevention

### sentinel value (sentinel)
**Meaning:** A special value used to indicate the end of a list, stream, or the occurrence of a specific error condition.
**Usage:** "Use -1 as a sentinel to indicate that no matching record was found."
**Related:** error code, special value, marker, end-of-stream, flag, signal

### error object (error object)
**Meaning:** An object that contains information about an error, including its type, message, and stack trace.
**Usage:** "The error object has properties: name, message, and stack; the catch block can inspect them."
**Related:** exception, throw, catch, properties, name, message, stack

### error state (error state)
**Meaning:** A persistent representation of an error condition in a system; may be logged, displayed, or used for recovery.
**Usage:** "The application enters an error state when the database connection fails three times in a row."
**Related:** error, condition, failure, logging, recovery, state

### error recovery (error recovery)
**Meaning:** The process of returning a program to a normal working state after an error has occurred.
**Usage:** "The runtime performs error recovery by rolling back the transaction and retrying the operation."
**Related:** exception, rollback, retry, restart, resume, convalescence

### error logging (error logging)
**Meaning:** The practice of recording error details to a log file or monitoring system for later analysis.
**Usage:** "Error logging captures the stack trace and context when an exception occurs."
**Related:** exception, logging, monitoring, debug, record, analysis

### error monitoring (error monitoring)
**Meaning:** The real-time observation of errors in a running system; often using tools like Sentry or Bugsnag.
**Usage:** "Error monitoring alerts the team when the error rate spikes above the threshold."
**Related:** error, alert, Sentry, Bugsnag, rate, threshold

### error tracking (error tracking)
**Meaning:** The systematic assignment and follow-up of error instances across releases and deployments.
**Usage:** "Error tracking assigns a unique ID to each crash so it can be grouped and prioritized."
**Related:** error, ID, grouping, prioritize, release, deployment

### error grouping (error grouping)
**Meaning:** The process of clustering similar errors together under a common fingerprint; reduces noise in error reports.
**Usage:** "Sentry groups errors by fingerprint so the team sees one issue instead of dozens of variants."
**Related:** error, fingerprint, cluster, group, reduce, noise

### error prioritization (error prioritization)
**Meaning:** The ranking of errors by severity, frequency, or impact to determine which fixes are addressed first.
**Usage:** "The team triages errors by prioritization: crashes get fixed before cosmetic issues."
**Related:** error, severity, frequency, impact, fix, triage

### error severity (error severity)
**Meaning:** A classification of how serious an error is; often categorized as critical, high, medium, or low.
**Usage:** "A null pointer dereference is classified as critical severity because it can cause a crash."
**Related:** error, classification, critical, high, medium, low

### error frequency (error frequency)
**Meaning:** How often a particular error occurs in a system; used for prioritization and monitoring.
**Usage:** "The error frequency of the login failure is tracked hourly to detect brute-force attacks."
**Related:** error, count, rate, monitor, detect, brute-force

### error rate (error rate)
**Meaning:** The number of errors occurring per unit of time or per operation; a key metric for system health.
**Usage:** "The error rate of the API endpoint is 0.5% per 1000 requests."
**Related:** error, count, per, time, operation, metric

### error budget (error budget)
**Meaning:** A quantified allowance of errors permitted in a service-level objective (SLO); exceeding it triggers actions.
**Usage:** "The error budget is 1% of requests; if exceeded, the team disables new deployments."
**Related:** SLO, reliability, permit, exceed, disable, deployment

### SLO (service-level objective)
**Meaning:** A defined goal for the level of service a system provides, expressed as a reliability target or error budget.
**Usage:** "The SLO is 99.9% availability per month; the error budget is the remaining 0.1%."
**Related:** reliability, error budget, availability, target, SLA, objective

### SLA (service-level agreement)
**Meaning:** A contractual obligation between a service provider and a customer defining the expected level of service.
**Usage:** "The SLA guarantees 99.9% uptime per month; penalties apply if the SLA is violated."
**Related:** SLO, contract, uptime, commitment, penalty, service

### error classification (error classification)
**Meaning:** The process of categorizing errors by type, source, or impact to guide debugging and fixes.
**Usage:** "Error classification groups bugs into categories: infrastructure, application, and network."
**Related:** error, category, type, source, guide, debug

### error lifecycle (error lifecycle)
**Meaning:** The stages an error goes through from detection to resolution; typically includes discovery, triage, fix, and release.
**Usage:** "The error lifecycle starts with discovery in production, triage by the team, fix development, and release."
**Related:** error, discovery, triage, fix, release, stages

### error diagnosis (error diagnosis)
**Meaning:** The process of identifying the root cause of an error from its symptoms, stack trace, and context.
**Usage:** "Error diagnosis involves reading the stack trace, reproducing the bug, and identifying the faulty code path."
**Related:** error, root cause, stack trace, reproduce, identify, fix

### error report (error report)
**Meaning:** A structured document or system entry that captures details about an error for analysis and tracking.
**Usage:** "The error report includes the error type, message, stack trace, and environment details."
**Related:** error, details, type, message, stack, environment

### error audit (error audit)
**Meaning:** A periodic review of error logs and patterns to identify systemic issues or improvement opportunities.
**Usage:** "The quarterly error audit revealed that most crashes were caused by a race condition in the worker pool."
**Related:** error, review, pattern, systemic, opportunity, improvement

### error drift (error drift)
**Meaning:** The gradual change in the nature or frequency of errors over time; may indicate emerging systemic problems.
**Usage:** "Error drift was observed: previously rare timeouts became common after the schema change."
**Related:** error, change, pattern, systemic, problem, time

### error fatigue (error fatigue)
**Meaning:** A state where developers become desensitized to frequent errors, leading to reduced alertness and delayed fixes.
**Usage:** "The team suffers from error fatigue after the weekly spike alerts fire every day."
**Related:** error, alert, desensitized, developers, attention, delay

### error fatigue syndrome (error fatigue)
**Meaning:** A occupational hazard where constant exposure to error alerts reduces effectiveness in responding to them.
**Usage:** "Burnout and error fatigue syndrome affect on-call engineers on high-volume services."
**Related:** error, alert, burnout, engineer, effectiveness, response

### error handling pattern (error handling pattern)
**Meaning:** A conventional approach to handling errors in a specific language or framework; language-specific best practices.
**Usage:** "In Go, the error handling pattern is to check the error return value immediately after the function call."
**Related:** pattern, language, convention, Go, Rust, best practice

### error handling best practice (best practice)
**Meaning:** Recommended guidelines for robust error handling in software; language- and context-dependent.
**Usage:** "Always handle errors explicitly; avoid swallowing exceptions or returning null."
**Related:** pattern, guideline, robust, exception, null, avoid

### error handling anti-pattern (anti-pattern)
**Meaning:** A common but incorrect or harmful approach to error handling that should be avoided.
**Usage:** "Swallowing exceptions with a bare `except Exception: pass` is an anti-pattern that hides bugs."
**Related:** pattern, bad practice, exception, hide, bug, avoid

### error handling framework (framework)
**Meaning:** A library or platform providing consistent error handling across a codebase or organization; may include logging, reporting, and recovery.
**Usage:** "The team adopted an error handling framework that standardizes error types and reporting."
**Related:** library, platform, consistent, error type, reporting, recovery

### error middleware (error middleware)
**Meaning:** In web frameworks, middleware that catches errors thrown in request handlers and returns appropriate error responses.
**Usage:** "Express error middleware is the fourth argument to `app.use()` and handles thrown errors."
**Related:** Express, web, handler, catch, response, status

### error page (error page)
**Meaning:** A custom HTML page displayed to the user when an error occurs; often shows a friendly message and suggests next steps.
**Usage:** "The 404 error page not found; the 500 error page server error."
**Related:** UI, fallback, 404, 500, user, display

### error response (error response)
**Meaning:** An API response that indicates an error; typically includes a status code and a machine-readable error body.
**Usage:** "The API returns a 422 Unprocessable Entity error response with details about the validation failure."
**Related:** API, status code, body, validation, 422, machine-readable

### error detail (error detail)
**Meaning:** Additional information about an error, such as field-level validation errors or debug context; included in the error response.
**Usage:** "The error detail lists which fields failed validation: `username: required, email: invalid`."
**Related:** error, response, validation, field, message, detail

### error summary (error summary)
**Meaning:** A human-readable summary of an error; often displayed to the user in UI error components.
**Usage:** "The error summary reads: 'The form contains 3 errors; please correct them and resubmit.'"
**Related:** error, human-readable, user, UI, summary, display

### error context (error context)
**Meaning:** Additional surrounding information captured alongside an error to aid in debugging; includes request ID, user ID, timestamps.
**Usage:** "The error context includes the request ID and user ID so the team can trace the failing request."
**Related:** error, context, request ID, user ID, timestamp, debugging

### error stack trace (error stack trace)
**Meaning:** A report of the active stack frames at a given point in the program's execution; shows the call chain leading to the error.
**Usage:** "The stack trace points to line 42 in the router where the null pointer was dereferenced."
**Related:** error, stack, frames, call chain, line 42, dereferenced

### error message (error message)
**Meaning:** A human-readable string describing what went wrong; displayed to the user or logged for developers.
**Usage:** "The error message reads: 'Failed to connect to database; check credentials and network.'"
**Related:** error, string, describe, user, logged, developer

### error name (error name)
**Meaning:** The constructor name or type identifier of an error; distinguishes between different error types in a catch block.
**Usage:** "Catch `TypeError` separately from `ReferenceError` using the error name."
**Related:** error, type, distinguish, TypeError, ReferenceError, catch

### error type (error type)
**Meaning:** The kind of error that occurred; categories include syntax, runtime, validation, and system errors.
**Usage:** "The error type is a validation error because the input does not match the expected schema."
**Related:** error, kind, syntax, runtime, validation, system

### error code path (error code path)
**Meaning:** The sequence of function calls and line numbers that led to the error; often extracted from the stack trace.
**Usage:** "The error code path shows the request went through middleware, router, and handler before failing."
**Related:** error, path, stack trace, sequence, function, call

### error recovery strategy (recovery strategy)
**Meaning:** A planned approach to returning a system to a healthy state after an error; may include retries, fallbacks, or degradation.
**Usage:** "The recovery strategy is to retry the operation three times with exponential backoff before giving up."
**Related:** error, retry, fallback, degradation, strategy, planned

### error fallback (fallback)
**Meaning:** An alternative path or value provided when an error occurs; used in error handling to maintain functionality.
**Usage:** "If the primary database fails, the error fallback reads from the read-only replica."
**Related:** error, alternative, path, value, maintain, functionality

### error degradation (degradation)
**Meaning:** A controlled reduction in functionality when errors exceed the error budget; the system remains operational at a lower level.
**Usage:** "Under error degradation, the API returns limited data instead of crashing completely."
**Related:** error, budget, controlled, functionality, remain, operational

### error isolation (error isolation)
**Meaning:** Containing an error to a small part of the system so it cannot spread and cause a larger failure.
**Usage:** "Error isolation via the circuit breaker prevents the failure from spreading to other services."
**Related:** error, contain, spread, circuit breaker, failure, larger

### error containment (error containment)
**Meaning:** The practice of limiting the scope of an error so it does not affect other components or services.
**Usage:** "Error containment is achieved by wrapping the database call in a try-catch with a fallback."
**Related:** error, limit, scope, try-catch, fallback, component

### error propagation chain (propagation chain)
**Meaning:** The sequence in which an error moves up the call stack through multiple function levels; each level may add context or transform it.
**Usage:** "The error propagation chain adds context at each level: timeout, then connection error, then network failure."
**Related:** error, chain, add context, transform, each level, stack

### error wrap (error wrap)
**Meaning:** To add context to an existing error when re-throwing or propagating it; common in Go with `fmt.Errorf("%w: %v", wrap, err)`.
**Usage:** "The error wraps the original database error with a custom message: 'user lookup failed'."
**Related:** error, wrap, context, re-throw, Go, fmt.Errorf

### error unwrap (error unwrap)
**Meaning:** To retrieve the underlying cause from a wrapped error; common in Go with `errors.Unwrap()`.
**Usage:** "The error unwrap reveals the original database connection failure from the wrapped lookup error."
**Related:** error, wrap, underlying, Go, errors.Unwrap, retrieve

### error cause (error cause)
**Meaning:** The fundamental reason an error occurred; often the original exception or root bug that triggered the chain of events.
**Usage:** "The error cause is a null pointer dereference in the payment service's checkout function."
**Related:** error, root cause, original, fundamental, trigger, chain
