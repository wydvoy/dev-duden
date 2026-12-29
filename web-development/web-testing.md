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
**Related:** test double (mock, stub, fake, spy), Service worker, integration test (e2e test)
**Plain:** A tool that pretends to be the server during testing or development. The app sends its normal requests, and the tool answers with prepared fake replies.
**Simple:** Like a stand-in receptionist who answers every call with scripted replies while the real office is closed.

### Puppeteer (headless Chrome automation)
**Meaning:** A Node.js library that controls Chrome or Firefox through the DevTools Protocol or WebDriver BiDi, usually headless. It is used for end-to-end tests, screenshots, PDF generation and scraping.
**Usage:** "We render the invoices to PDF with Puppeteer in a worker container."
**Related:** headless browser, Playwright, integration test (e2e test), web scraping (crawling)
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
