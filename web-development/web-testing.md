# Web Testing

Terms for testing web apps, from unit tests to browser automation.

### cross-browser testing
**Meaning:** Testing that a website or web app looks and works correctly across different browsers, engines (Chromium, Gecko, WebKit), versions and devices. It is done with automation frameworks and cloud device farms.
**Usage:** "Add WebKit to the cross-browser testing matrix; the date picker breaks in Safari."
**Related:** Playwright, Selenium, browser compatibility, end-to-end testing
**Plain:** Checking that a website works and looks right in all the common web browsers, on computers and phones.
**Simple:** Like testing a key in every lock of the building, not just your own front door.

### Cypress
**Meaning:** A JavaScript end-to-end and component testing framework that runs tests inside the browser alongside the app, with automatic waiting, time-travel snapshots and network stubbing. It supports Chromium browsers, Firefox and, experimentally, WebKit.
**Usage:** "The Cypress test fails on CI only; check the screenshot and video it saved."
**Related:** end-to-end testing, Playwright, component testing, test flakiness
**Plain:** A testing tool that automatically clicks through a website like a user would and checks that everything works.
**Simple:** Like a robot shopper that walks your store's checkout every day and reports anything broken.

### headless browser
**Meaning:** A web browser that runs without a visible window, controlled by code through protocols such as the Chrome DevTools Protocol or WebDriver. It is used for automated testing, screenshots, PDF generation and scraping.
**Usage:** "CI runs the end-to-end suite in headless Chromium, so there's no display needed."
**Related:** Playwright, Selenium, end-to-end testing, web scraping
**Plain:** A web browser that runs out of sight, without showing a window, so programs can use websites automatically.
**Simple:** Like a player piano that plays real music with nobody sitting at the keys.

### Playwright
**Meaning:** An open-source browser automation and end-to-end testing framework that drives Chromium, Firefox and WebKit through one API, with auto-waiting, parallel runs, tracing and support for several programming languages.
**Usage:** "Write the checkout test in Playwright and it runs against all three engines in parallel."
**Related:** end-to-end testing, Cypress, headless browser, cross-browser testing
**Plain:** A tool that controls web browsers automatically to test that websites work, across the major browser types.
**Simple:** Like a remote control that operates three different TVs at once to check every channel works.

### Selenium (WebDriver)
**Meaning:** A long-established browser automation project whose WebDriver API, now a W3C standard, lets test code in many languages control real browsers through browser-specific drivers. Selenium Grid runs tests across many machines and browsers.
**Usage:** "Our legacy suite runs on Selenium Grid; new tests are written in Playwright."
**Related:** headless browser, Playwright, end-to-end testing, cross-browser testing
**Plain:** A long-standing tool and standard that lets programs control real web browsers to test websites automatically.
**Simple:** Like a universal remote that works with any brand of TV through a matching adapter.

### Mock Service Worker (MSW)
**Meaning:** A JavaScript library that intercepts network requests and returns mocked responses, using a service worker in the browser and request interception in Node.js. The same handlers serve tests, local development and Storybook without changing application code.
**Usage:** "Add an MSW handler for the 500 case so the error banner test doesn't hit the real API."
**Related:** test double (mock, stub, fake, spy), Service worker, integration test
**Plain:** A tool that pretends to be the server during testing or development. The app sends its normal requests, and the tool answers with prepared fake replies.
**Simple:** Like a stand-in receptionist who answers every call with scripted replies while the real office is closed.

### Puppeteer (headless Chrome automation)
**Meaning:** A Node.js library that controls Chrome or Firefox through the DevTools Protocol or WebDriver BiDi, usually headless. It is used for end-to-end tests, screenshots, PDF generation and scraping.
**Usage:** "We render the invoices to PDF with Puppeteer in a worker container."
**Related:** headless browser, Playwright, integration test, web scraping (crawling)
**Plain:** A programming tool that drives a web browser automatically, without a person clicking. It can open pages, fill forms, take screenshots or save pages as PDF files.
**Simple:** Like a robot sitting at a computer, clicking and typing in the browser exactly as told, very fast.

### Testing Library (DOM Testing Library)
**Meaning:** A family of testing utilities (DOM, React, Vue and others) that find elements the way users do, by role, label or text, rather than by CSS selectors or component internals. Tests stay coupled to behavior, so refactors don't break them.
**Usage:** "Use getByRole('button', { name: 'Save' }) instead of querying the class name."
**Related:** unit test, ARIA role, Mock Service Worker (MSW)
**Plain:** A set of tools for testing web pages by looking for things the way a person would, such as a button labeled Save, instead of hidden technical names.
**Simple:** Checking a shop by asking a customer to find the checkout sign, not by reading the building's wiring plan.

### Vitest
**Meaning:** A test runner that reuses a project's Vite configuration and offers an API largely compatible with Jest. It can also run component tests in a real browser through its browser mode.
**Usage:** "The project is on Vite already, so use Vitest and skip a second build config."
**Related:** Vite, Jest, jsdom, test runner
**Plain:** A tool that automatically checks whether pieces of web code work.
**Simple:** A taste test in the same kitchen where the food is cooked.

### jsdom (simulated DOM)
**Meaning:** A JavaScript implementation of many browser standards that lets tests run against a DOM inside Node.js. It does no layout or painting, so size, visibility and scrolling need a real browser.
**Usage:** "That test can never see an overlap, jsdom has no layout."
**Related:** Vitest, DOM, headless browser, Testing Library
**Plain:** A pretend browser used for quick checks without opening a real one.
**Simple:** Rehearsing a play with chairs instead of the real set.

### component testing (component test)
**Meaning:** Testing a single UI component on its own, rendered with chosen props and user interactions. It sits between unit and end-to-end tests: faster than driving the whole app and closer to real use than testing functions.
**Usage:** "Cover the date picker states with component testing and keep one end-to-end booking."
**Related:** Testing Library, Storybook, unit test, integration test
**Plain:** Checking one part of an interface by itself, such as a form field.
**Simple:** Trying a tap on the workbench before plumbing it into the house.

### unit test for web code
**Meaning:** A fast, automated check of one small piece of web code in isolation, such as a price formatting function, a validator or a React hook. Network and other outside parts are replaced with fakes.
**Usage:** "Write a unit test for the discount calculation, including the zero and negative cases."
**Related:** Jest, Vitest, assertion, mock
**Plain:** A small program checks that one little part of a website gives the right answer.
**Simple:** Testing a single light bulb on the bench before wiring it into the house.

### integration test (web app)
**Meaning:** A test checking that several parts of a web app work together, such as a route with its middleware and a real test database, or a form component with its state and a mocked network. It catches wiring mistakes that unit tests miss.
**Usage:** "The units pass, but we need an integration test that posts to the signup endpoint and checks the database row."
**Related:** unit test, end-to-end test, test database, Supertest
**Plain:** It checks that separate pieces of a website cooperate properly, not only that each works alone.
**Simple:** Each pipe may be fine, but you still run water through the joined pipes to look for leaks.

### end-to-end test (E2E)
**Meaning:** An automated test that drives a real browser through a whole user journey, such as signing up and paying in test mode, against the running app. It gives high confidence but is slower and more fragile, so cover the important paths.
**Usage:** "Add an E2E test for checkout with Playwright, that's the one flow that must never break."
**Related:** Playwright, Cypress, headless browser, flaky test
**Plain:** A program clicks through the website the way a visitor would and checks that everything works from start to finish.
**Simple:** A test shopper who enters the store, picks an item, pays and walks out with the receipt.

### visual regression test
**Meaning:** A test that takes screenshots of pages or components and compares them with approved baseline images, flagging differences. It catches broken styling that functional tests miss. Fonts, data and animations must be stable to avoid false alarms.
**Usage:** "The visual test flagged that the button moved down after the CSS cleanup."
**Related:** screenshot, baseline, Playwright, design system
**Plain:** The computer compares before and after pictures of a website to spot unwanted changes in looks.
**Simple:** A spot-the-difference puzzle solved automatically after every change.

### snapshot test
**Meaning:** A test that saves a component's rendered markup or a function's output and fails when it later differs. It is cheap to write, but large snapshots get approved without reading, so keep them small and focused.
**Usage:** "Don't just press update on the snapshot, check whether that removed label was intended."
**Related:** Jest, baseline, assertion, visual regression test
**Plain:** The test keeps a copy of what the code produced last time and complains when it changes.
**Simple:** Keeping a photo of how you arranged a shelf, to notice if anything has moved.

### Jest
**Meaning:** A widely used JavaScript testing framework that runs test files and provides assertions, mocks, snapshots and coverage. Web projects use it for units and components, often with a simulated DOM and Testing Library.
**Usage:** "Run Jest in watch mode while you refactor the reducer."
**Related:** Vitest, Testing Library, jsdom, mock
**Plain:** Jest is a popular tool that runs automatic checks on JavaScript code and reports which ones failed.
**Simple:** A checklist that ticks itself: one command and all the checks run.

### Mocha and Chai
**Meaning:** A long-established pair in JavaScript testing: Mocha runs the tests and organizes them with describe and it, Chai supplies assertion styles such as expect and should. Fakes usually come from another library, often Sinon.
**Usage:** "This older service uses Mocha and Chai, so follow that style instead of adding Jest."
**Related:** test runner, assertion library, Sinon, Jest
**Plain:** One tool runs the tests, and the other provides the words for saying what result is expected.
**Simple:** One person calls up the contestants in order, another holds the answer sheet that says what counts as correct.

### test assertion (expect)
**Meaning:** A statement in a test that must be true for it to pass, such as expect(total).toBe(30). When it fails, the runner reports the expected and actual values. Assert on what users or callers can observe.
**Usage:** "The test clicks the button but has no assertion, so it passes even when nothing happens."
**Related:** test case, matcher, Jest, Chai
**Plain:** It is the line in a test that says what the answer should be.
**Simple:** After baking, you check "the middle is no longer wet". If it is, the cake fails.

### mock, stub and spy
**Meaning:** Stand-ins used in tests. A stub returns prepared answers, a spy records how a function was called, and a mock also carries expectations about those calls. Many JavaScript tools blur the words, for example jest.fn().
**Usage:** "Stub the payment API to return a declined card, and spy on the email function to check it isn't called."
**Related:** test double, Jest, Mock Service Worker, dependency injection
**Plain:** These are fake parts that replace real ones during testing, so nothing real gets charged or sent.
**Simple:** A fire drill uses a pretend fire: everyone practices the steps and someone notes who did what.

### test fixture (test data)
**Meaning:** The known data and setup a test starts from, such as seeded users in a test database or a saved API response. In tools like Playwright, fixtures also set up and clean up things like a logged-in page.
**Usage:** "Load the order fixtures before each test so they don't depend on each other."
**Related:** seed data, setup and teardown, factory, test database
**Plain:** It is the prepared starting situation that every test begins with.
**Simple:** Setting the chessboard to the same position before practicing one particular move.

### test selector (data-testid)
**Meaning:** The way a test finds an element on the page. A data-testid attribute stays stable when styles or wording change, though selecting by role or label is often preferred because it matches how users find things.
**Usage:** "The test broke because it targeted a CSS class, use the button role or a data-testid."
**Related:** Testing Library, Playwright, ARIA role, DOM
**Plain:** It is like a name tag on a part of the page, so tests can find it reliably.
**Simple:** A labeled key hook: however you repaint the hallway, the key is still under its label.

### page object model (POM)
**Meaning:** A pattern where each page or component gets a class holding its selectors and actions, such as login(), and tests call those. When the interface changes, you update one place instead of many tests.
**Usage:** "Move the checkout selectors into a page object, five tests repeat them."
**Related:** end-to-end test, test selector, Playwright, abstraction
**Plain:** The details of how to use a page are written down once, and all tests reuse them.
**Simple:** A remote control's play button: when the machine inside changes, you still press the same button.

### auto-waiting
**Meaning:** A browser testing tool's habit of waiting until an element is ready, for example visible and enabled, before acting or asserting. It replaces fixed sleeps and reduces flaky tests, up to a timeout.
**Usage:** "Delete those five second sleeps, Playwright waits for the button on its own."
**Related:** flaky test, Playwright, timeout, end-to-end test
**Plain:** The testing tool patiently waits for a button to be usable before clicking it.
**Simple:** Waiting for the green light before crossing, instead of counting to thirty and hoping.

### flaky browser test
**Meaning:** A browser test that sometimes passes and sometimes fails without a code change, usually from timing, animations, shared test data or real network calls. Wait for conditions, isolate data and fix or quarantine it so failures keep meaning something.
**Usage:** "That login test fails one run in ten, it clicks before the page is hydrated."
**Related:** auto-waiting, race condition, retry, test isolation
**Plain:** A test that gives different results on different tries, so nobody knows whether to trust it.
**Simple:** A bathroom scale that shows a different number each time you step on it, although nothing changed.

### trace viewer and test recording
**Meaning:** Tools that replay a test run step by step, with screenshots, DOM snapshots, network requests and console output, or as video. Playwright's trace viewer is an example. They help explain failures that only happen in CI.
**Usage:** "Download the trace from the failed CI run and you'll see the cookie banner covered the button."
**Related:** Playwright, CI, screenshot, flaky test
**Plain:** It lets you replay what happened during a failed automatic test, as if watching it back.
**Simple:** Security camera footage after something fell over: you see exactly who bumped the table.

### codegen for tests (test recorder)
**Meaning:** A tool that watches you click through a site and writes matching test code, such as Playwright codegen. It is a quick starting point, but add meaningful assertions and tidy the selectors before keeping it.
**Usage:** "Record the flow with codegen, then clean up the selectors and add real checks."
**Related:** Playwright, end-to-end test, test selector, assertion
**Plain:** You use the website once while a tool writes down your steps as a test it can repeat.
**Simple:** A friend notes every step while you cook, and you correct the vague lines before calling it a recipe.

### code coverage for web projects
**Meaning:** A measure of how much code runs during tests, by lines, branches or functions, produced by tools such as Istanbul or V8 coverage. It shows untested areas, but a high number doesn't prove the tests check anything useful.
**Usage:** "Coverage shows the error branch of the form never runs in any test."
**Related:** unit test, branch coverage, Istanbul, CI
**Plain:** It tells you which parts of the code the tests actually tried out.
**Simple:** A map of the streets a night guard walked. Walking past doesn't mean every door was checked.

### testing trophy and test pyramid
**Meaning:** Two guides for balancing tests. The pyramid favors many unit tests, fewer integration tests and few end-to-end tests. The trophy, popular for frontend code, puts the most weight on integration tests, on a base of static checks.
**Usage:** "Following the testing trophy, we test the whole form with a mocked network instead of every tiny component."
**Related:** unit test, integration test, end-to-end test, static analysis
**Plain:** They are pictures that suggest how many of each kind of test a project should have.
**Simple:** Like a food pyramid: it says which kind to have plenty of and which only a little.

### fake timers
**Meaning:** A test tool's replacement for the clock and timer functions such as setTimeout, so a test can jump ahead in time instantly and control the current date. Restore the real timers afterwards.
**Usage:** "Use fake timers and advance five seconds to check that the toast disappears."
**Related:** setTimeout, Jest, Vitest, debounce
**Plain:** The test pretends time has passed, so nobody has to sit and wait.
**Simple:** Turning the hands of an alarm clock forward to hear it ring now.

### act() warning
**Meaning:** A React testing message saying a state update happened outside act(), so the test may check the screen before React finished. Often an async update wasn't awaited. Wait with Testing Library helpers such as findBy or waitFor.
**Usage:** "The act warning means the fetch resolves after the test already ended, await the result text."
**Related:** React Testing Library, state update, async test, waitFor
**Plain:** React, a tool for building pages, warns that something on screen changed while the test wasn't paying attention.
**Simple:** Taking a group photo while people are still moving into place, so the picture may not show the final result.

### accessibility test in CI
**Meaning:** Automatic checks, for example with axe or Lighthouse, that run in the build pipeline and flag barriers such as missing labels or low contrast. They catch only part of the problems, so keyboard and screen reader testing is still needed.
**Usage:** "The pipeline failed because the new icon button has no accessible name."
**Related:** axe, WCAG, CI, screen reader
**Plain:** Each time the code changes, a program looks for things that would make the website hard to use for people with disabilities.
**Simple:** A spell checker finds typos but can't tell whether your letter makes sense, so a person still reads it.

### device emulation (responsive mode)
**Meaning:** A developer tools mode that imitates a phone or tablet's screen size, pixel density, touch input and user agent. It is handy for layout work but uses your computer's browser engine, so real device quirks can be missed.
**Usage:** "It looked fine in responsive mode, but on a real iPhone the address bar covers the button."
**Related:** viewport, media query, touch events, CPU throttling
**Plain:** Your computer's browser pretends to be a phone, so you can see roughly how a page will look there.
**Simple:** Trying a sofa in a room planner: good for size, but you still don't know how it feels.

### BrowserStack and Sauce Labs
**Meaning:** Cloud services that provide many browsers, operating systems and devices to test websites on, by hand or through automated test runs. Teams use them to cover setups they don't own.
**Usage:** "Nobody here has an old Android phone, check the checkout on BrowserStack."
**Related:** cross-browser testing, real device testing, end-to-end test, CI
**Plain:** These are services where you borrow other phones and browsers over the internet to see how your website behaves.
**Simple:** A costume rental: you try outfits you don't own, then hand them back.

### API test (Supertest)
**Meaning:** A test that sends requests to your server's endpoints and checks status codes, headers and response bodies, without a browser. Supertest does this for Node.js apps, calling the app directly without deploying it.
**Usage:** "Add a Supertest case that expects 401 when the token is missing."
**Related:** integration test, REST API, status code, Express
**Plain:** A program asks the server questions directly and checks the answers. API means application programming interface.
**Simple:** Phoning the pizza shop to check they take orders properly, without walking into the store.

### manual testing (QA)
**Meaning:** A person using the website to look for problems before release, following a checklist or exploring freely. It finds awkward wording, odd layouts and surprising paths that automated tests miss. QA means quality assurance.
**Usage:** "Give QA an hour on staging with a phone before we ship the new signup."
**Related:** exploratory testing, staging site, test plan, bug report
**Plain:** Someone clicks through the website by hand to find what is broken or confusing.
**Simple:** Walking through a new apartment before moving in and opening every tap and window yourself.

### test watch mode
**Meaning:** A test runner mode that stays running, watches files and reruns the tests affected by each save. It gives feedback within seconds while coding, while CI runs the full suite separately.
**Usage:** "Leave Vitest in watch mode in the second terminal."
**Related:** Vitest, Jest, feedback loop, CI
**Plain:** The tests run again by themselves every time you save your work.
**Simple:** A proofreader at your shoulder who rechecks a paragraph the moment you change it.
