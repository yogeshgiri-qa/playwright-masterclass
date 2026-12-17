# Module 1 --- Playwright Fundamentals

> **Learning track:** Playwright Masterclass\
> **Module status:** Completed\
> **Primary language for practical examples:** TypeScript\
> **Goal:** Understand what Playwright is, why it exists, how it works,
> where it fits in the automation ecosystem, and what it can and cannot
> do.

------------------------------------------------------------------------

## Learning Objectives

By the end of this module, you should be able to:

-   Explain Playwright and the problems it was designed to solve.
-   Describe how Playwright evolved and how it compares with Selenium,
    Cypress, and Puppeteer.
-   Distinguish Playwright Library from Playwright Test.
-   Explain browser engines and the browsers Playwright supports.
-   Identify the programming languages supported by Playwright.
-   Describe Playwright's major capabilities and limitations.
-   Navigate the Playwright ecosystem, tools, packages, and
    documentation.

------------------------------------------------------------------------

## 1. What Is Playwright?

Playwright is an open-source browser automation framework developed by
Microsoft. It enables developers and test engineers to automate web
browsers and validate web applications.

It can be used for:

-   End-to-end (E2E) testing
-   UI functional testing
-   Cross-browser testing
-   API testing
-   Network interception and mocking
-   Web application workflows

Playwright provides APIs that allow automation code to interact with
browser pages in a way similar to a real user.

### Simple example

``` typescript
import { test, expect } from '@playwright/test';

test('Verify application title', async ({ page }) => {
  await page.goto('https://example.com');

  await expect(page).toHaveTitle('Example Domain');
});
```

In this example:

-   `test()` defines a test case.
-   `page` represents a browser page provided by Playwright Test.
-   `page.goto()` navigates to a URL.
-   `expect()` verifies the expected page title.

------------------------------------------------------------------------

## 2. History and Evolution of Playwright

Playwright was introduced by Microsoft in 2020. It was developed by
members of the team that had previously worked on Puppeteer.

Puppeteer initially focused on automating Chromium-based browsers.
Playwright expanded the approach by providing a consistent automation
API across multiple browser engines.

### Why its evolution matters

Modern web applications are complex. They use asynchronous operations,
dynamic content, client-side rendering, APIs, and multiple browser
environments. Automation tools need to handle these behaviours reliably.

Playwright was designed to provide:

-   Cross-browser automation through a consistent API.
-   Automatic waiting for elements to become actionable.
-   Browser context isolation.
-   Built-in test-runner capabilities through Playwright Test.
-   Network interception, tracing, and debugging support.

------------------------------------------------------------------------

## 3. Why Was Playwright Created?

Playwright was created to make browser automation more reliable,
capable, and consistent across browser engines.

Traditional browser automation often required engineers to manage
timing, browser setup, synchronization, and test isolation themselves.

Playwright addresses these challenges through features such as:

1.  **Automatic waiting:** It checks whether an element is ready for an
    action before performing it.
2.  **Cross-browser support:** It supports Chromium, Firefox, and
    WebKit.
3.  **Browser contexts:** It can create isolated browser sessions
    without launching a separate browser process for every session.
4.  **Network control:** It can intercept, modify, and mock network
    requests.
5.  **Debugging tools:** It provides traces, screenshots, videos, and
    reports.
6.  **Test execution support:** Playwright Test includes fixtures,
    parallel execution, retries, and reporting.

------------------------------------------------------------------------

## 4. Problems Playwright Aims to Solve

  -----------------------------------------------------------------------
  Automation challenge                How Playwright helps
  ----------------------------------- -----------------------------------
  Tests fail because elements are not Auto-waiting and actionability
  ready                               checks

  Different browsers behave           Consistent APIs across Chromium,
  differently                         Firefox, and WebKit

  Tests interfere with each other's   Isolated browser contexts
  sessions                            

  Testers need to simulate API        Network interception and mocking
  failures                            

  Failures are difficult to           Trace Viewer, screenshots, videos,
  investigate                         and reports

  Tests take too long to execute      Parallel test execution

  Authentication setup is repeated    Storage state can be saved and
                                      reused

  UI and API workflows need to be     Browser automation and API testing
  tested together                     capabilities
  -----------------------------------------------------------------------

**Important:** Playwright reduces common sources of test instability,
but it does not guarantee that every test will be stable. Poor test
design, unstable test data, backend failures, and external dependencies
can still cause flaky tests.

------------------------------------------------------------------------

## 5. Playwright vs Selenium

Both Playwright and Selenium are browser automation tools, but they
differ in architecture, features, and ecosystem.

  -----------------------------------------------------------------------
  Area                    Playwright              Selenium
  ----------------------- ----------------------- -----------------------
  Main purpose            Browser automation and  Browser automation and
                          testing                 testing

  Browser support         Chromium, Firefox,      Broad browser support
                          WebKit                  through WebDriver
                                                  implementations

  Waiting                 Built-in auto-waiting   Explicit and implicit
                          and actionability       waits are commonly
                          checks                  managed by the test
                                                  author

  Browser isolation       Browser contexts        Commonly separate
                                                  WebDriver sessions

  Network interception    Built-in routing and    Depends on browser,
                          mocking APIs            driver, and supported
                                                  integrations

  Test runner             Playwright Test is      Integrates with
                          available for Node.js   frameworks such as
                                                  TestNG, JUnit, NUnit,
                                                  and others

  Languages               TypeScript, JavaScript, Many languages,
                          Python, Java, C#        including Java, Python,
                                                  C#, and JavaScript

  Debugging               Trace Viewer,           Depends on the test
                          Inspector, screenshots, framework and
                          videos                  additional tooling

  Grid execution          Supported through       Mature Selenium Grid
                          compatible cloud and    ecosystem
                          remote-browser services 
  -----------------------------------------------------------------------

### Key distinction

Selenium is based on the WebDriver standard. Playwright uses its own
automation architecture and browser-specific communication mechanisms.

Neither tool is universally better. The right choice depends on the
application's needs, browser coverage, existing framework,
infrastructure, and team skills.

------------------------------------------------------------------------

## 6. Playwright vs Cypress

  -----------------------------------------------------------------------
  Area                    Playwright              Cypress
  ----------------------- ----------------------- -----------------------
  Browser support         Chromium, Firefox,      Supports selected
                          WebKit                  Chromium-based browsers
                                                  and Firefox; browser
                                                  support depends on
                                                  Cypress releases

  Language                TypeScript and          JavaScript and
                          JavaScript, plus        TypeScript
                          Python, Java, and C#    
                          APIs                    

  Execution model         Communicates with       Runs with a different
                          browsers through        architecture closely
                          Playwright's automation integrated with the
                          layer                   browser

  Multiple tabs/pages     Supports multiple pages Multi-tab workflows
                          and browser contexts    have historically had
                                                  more limitations; check
                                                  current Cypress
                                                  capabilities

  Cross-browser testing   Chromium, Firefox,      Browser support varies
                          WebKit                  

  API testing             Built-in API request    Built-in request and
                          capabilities            interception commands

  Test runner             Playwright Test         Cypress Test Runner

  Parallel execution      Supported by Playwright Supported through
                          Test and compatible CI  Cypress Cloud and
                          setups                  compatible setups
  -----------------------------------------------------------------------

### Key distinction

Playwright is designed for automation across multiple browser engines
and supports multi-page and multi-context workflows. Cypress offers a
developer-friendly test runner and interactive debugging experience.
Evaluate current feature support and project requirements before
selecting a tool.

------------------------------------------------------------------------

## 7. Playwright vs Puppeteer

  -----------------------------------------------------------------------
  Area                    Playwright              Puppeteer
  ----------------------- ----------------------- -----------------------
  Origin                  Microsoft               Google

  Primary use             Browser automation and  Browser automation and
                          testing                 web interaction

  Browser engines         Chromium, Firefox,      Primarily
                          WebKit                  Chrome/Chromium;
                                                  Firefox support is
                                                  available with
                                                  limitations depending
                                                  on version and
                                                  configuration

  Test runner             Playwright Test is      Commonly used with
                          included in its         external test
                          ecosystem               frameworks

  Auto-waiting            Built-in actionability  Waiting is available,
                          checks for locator      but test authors often
                          actions                 manage synchronization
                                                  explicitly

  Browser contexts        Supported               Supported

  Network interception    Supported               Supported

  Cross-browser           Designed around a       Historically
  consistency             consistent API across   Chromium-focused, with
                          supported engines       broader browser support
                                                  evolving over time
  -----------------------------------------------------------------------

### Key distinction

Puppeteer is a browser automation library with a strong Chromium
heritage. Playwright provides a broader cross-browser automation and
testing ecosystem, including its own test runner.

------------------------------------------------------------------------

## 8. Playwright Library vs Playwright Test

These are related but different parts of the Playwright ecosystem.

### Playwright Library

The Playwright Library provides browser automation APIs.

It allows code to:

-   Launch browsers.
-   Create browser contexts and pages.
-   Navigate to websites.
-   Locate and interact with elements.
-   Handle dialogs, files, and network requests.

It does not itself provide the full Playwright Test runner experience.

### Playwright Test

Playwright Test is the official test runner for Playwright in the
Node.js ecosystem.

It provides:

-   Test definitions using `test()`.
-   Assertions using `expect()`.
-   Fixtures such as `page`, `browser`, and `context`.
-   Parallel execution.
-   Retries.
-   Projects for browser and configuration combinations.
-   Test hooks.
-   Built-in reporting and debugging integrations.

### Example

``` typescript
import { test, expect } from '@playwright/test';

test('Verify page heading', async ({ page }) => {
  await page.goto('https://example.com');

  await expect(
    page.getByRole('heading', { name: 'Example Domain' })
  ).toBeVisible();
});
```

In this example, Playwright Test provides the test runner, fixture, and
assertion integration, while the `page` API provides browser automation.

------------------------------------------------------------------------

## 9. Supported Browsers and Browser Engines

Playwright supports three major browser engines:

  -----------------------------------------------------------------------
  Browser engine          Common browser          Rendering engine
                          associated with it      
  ----------------------- ----------------------- -----------------------
  Chromium                Google Chrome,          Blink
                          Microsoft Edge          

  Firefox                 Mozilla Firefox         Gecko

  WebKit                  Apple Safari            WebKit
  -----------------------------------------------------------------------

### Important distinctions

-   **Chromium is a browser project**, not the rendering engine. Blink
    is the rendering engine used by Chromium.
-   Chrome and Edge are Chromium-based browsers.
-   Firefox uses the Gecko engine.
-   Safari uses WebKit.
-   Playwright's WebKit build is not the same as running the actual
    Safari application. Real Safari testing may still be necessary.

### Cross-browser configuration

The same test suite can be executed against multiple browser engines by
defining projects in `playwright.config.ts`.

``` typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  projects: [
    {
      name: 'chromium',
      use: { browserName: 'chromium' },
    },
    {
      name: 'firefox',
      use: { browserName: 'firefox' },
    },
    {
      name: 'webkit',
      use: { browserName: 'webkit' },
    },
  ],
});
```

### Installing browser binaries

``` bash
# Install all browsers supported by the installed Playwright version
npx playwright install

# Install a specific browser
npx playwright install chromium
npx playwright install firefox
npx playwright install webkit

# Install browsers and required operating-system dependencies
npx playwright install --with-deps
```

### Using locally installed Google Chrome

Playwright can launch branded browsers installed on the machine by
specifying a browser channel.

``` typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    browserName: 'chromium',
    channel: 'chrome',
    headless: false,
  },
});
```

-   `browserName: 'chromium'` selects the Chromium browser family.
-   `channel: 'chrome'` requests the installed branded Google Chrome.
-   `headless: false` displays the browser window.

Chrome must be installed and discoverable by Playwright. This
configuration normally launches a separate automation browser session;
it does not automatically reuse the user's regular Chrome profile,
cookies, or logged-in session.

Microsoft Edge can be selected with `channel: 'msedge'`.

### Mobile device emulation

Playwright can emulate aspects of mobile browsers using device
descriptors.

This is browser emulation, not native mobile application automation.
Native Android and iOS apps require tools such as Appium or
platform-specific automation frameworks.

------------------------------------------------------------------------

## 10. Supported Programming Languages

Playwright provides language-specific APIs for:

-   TypeScript
-   JavaScript
-   Python
-   Java
-   C#

### Important distinction

The official Playwright Test runner is part of the Node.js ecosystem and
is used with JavaScript or TypeScript.

Other language bindings are commonly integrated with their respective
test frameworks:

  Language                  Common test framework
  ------------------------- -------------------------
  TypeScript / JavaScript   Playwright Test
  Python                    Pytest
  Java                      JUnit or TestNG
  C#                        NUnit, MSTest, or xUnit

For this learning track, practical examples and framework development
will use **TypeScript with Playwright Test**.

------------------------------------------------------------------------

## 11. Playwright Capabilities and Limitations

### 11.1 Major capabilities

#### 1. Web UI automation

Automate browser interactions such as navigation, clicks, form entry,
dropdowns, and assertions.

#### 2. Cross-browser testing

Run tests against Chromium, Firefox, and WebKit.

#### 3. Automatic waiting

Playwright checks actionability conditions before performing supported
locator actions. This reduces the need for many manual waits.

#### 4. Browser contexts and test isolation

Create isolated browser sessions with separate cookies, local storage,
and session storage.

#### 5. API testing

Use `APIRequestContext` to send HTTP requests and validate API
responses.

``` typescript
import { test, expect } from '@playwright/test';

test('Verify users API', async ({ request }) => {
  const response = await request.get(
    'https://jsonplaceholder.typicode.com/users/1'
  );

  expect(response.status()).toBe(200);

  const responseBody = await response.json();
  expect(responseBody.id).toBe(1);
});
```

#### 6. Combined UI and API testing

Use API calls to prepare test data or validate backend state, then use
the browser to verify the user-facing workflow.

#### 7. Network interception and mocking

Intercept requests and provide controlled responses.

``` typescript
await page.route('**/api/users', async route => {
  await route.fulfill({
    status: 500,
    contentType: 'application/json',
    body: JSON.stringify({
      message: 'Internal Server Error',
    }),
  });
});
```

#### 8. Debugging and reporting

Playwright supports:

-   Screenshots
-   Videos
-   Trace Viewer
-   Playwright Inspector
-   HTML reports
-   Browser console and network inspection

#### 9. Parallel execution and retries

Playwright Test can execute tests in parallel and retry failed tests
when configured.

#### 10. Additional browser capabilities

Playwright also supports workflows involving:

-   File uploads and downloads
-   Browser permissions
-   Geolocation
-   Locale and timezone emulation
-   Authentication state
-   Multiple pages and users
-   PDF generation
-   WebSocket inspection
-   Clock control

### 11.2 Important limitations

  -----------------------------------------------------------------------
  Area                    Limitation              Commonly used
                                                  alternative or
                                                  complement
  ----------------------- ----------------------- -----------------------
  Native mobile apps      Does not automate       Appium, XCUITest, UI
                          native Android or iOS   Automator
                          applications            

  Performance/load        Not designed for        JMeter, k6, Gatling
  testing                 large-scale load        
                          generation              

  Database testing        Does not provide a      SQL clients and
                          dedicated database      database libraries
                          testing framework       

  Actual Safari           Playwright WebKit is    Real Safari and
                          not the actual Safari   Apple-device testing
                          application             

  Real mobile hardware    Device emulation cannot Real devices and device
                          reproduce every         farms
                          real-device behaviour   

  Security testing        Not a complete security OWASP ZAP, Burp Suite,
                          testing solution        SAST/DAST tools

  Test stability          Does not eliminate all  Good test design,
                          flaky tests             reliable data, and
                                                  stable environments
  -----------------------------------------------------------------------

### 11.3 Where Playwright fits in an SDET toolkit

  Testing area                   Suitable tool or approach
  ------------------------------ -------------------------------------------------
  Web UI automation              Playwright
  Cross-browser testing          Playwright
  API functional testing         Playwright or RestAssured
  Native mobile automation       Appium
  Performance and load testing   JMeter or k6
  Database validation            SQL and database clients
  Security testing               OWASP ZAP, Burp Suite, and other security tools
  Accessibility testing          Playwright with axe-core

Playwright can be part of a broader quality engineering toolkit. It does
not need to replace every specialized testing tool.

------------------------------------------------------------------------

## 12. Playwright Ecosystem and Documentation Structure

### 12.1 Important npm packages

  -----------------------------------------------------------------------
  Package                             Purpose
  ----------------------------------- -----------------------------------
  `playwright`                        Browser automation library

  `playwright-core`                   Core automation functionality
                                      without the standard bundled
                                      browser installation

  `@playwright/test`                  Official Playwright Test runner for
                                      Node.js
  -----------------------------------------------------------------------

For most TypeScript-based end-to-end testing projects,
`@playwright/test` is the usual starting point.

### 12.2 Built-in tools

#### Codegen

Records browser interactions and generates example Playwright code.

``` bash
npx playwright codegen https://example.com
```

#### UI Mode

Provides an interactive interface for running and debugging tests.

``` bash
npx playwright test --ui
```

#### Trace Viewer

Opens a recorded trace for investigation.

``` bash
npx playwright show-trace trace.zip
```

Other useful tools include:

-   Playwright Inspector
-   HTML Reporter
-   Playwright extension for Visual Studio Code

### 12.3 CI/CD ecosystem

Playwright can be integrated with common CI/CD systems, including:

-   Jenkins
-   GitHub Actions
-   GitLab CI/CD
-   Azure DevOps

A typical CI pipeline contains these steps:

1.  Check out the source code.
2.  Set up the required Node.js version.
3.  Install project dependencies.
4.  Install the required Playwright browsers and system dependencies.
5.  Execute automated tests.
6.  Generate test reports and artifacts.
7.  Publish reports and test results.

### 12.4 Cloud browser execution

Playwright tests can also run on cloud browser platforms, depending on
provider support and configuration.

Examples include:

-   BrowserStack
-   LambdaTest
-   Sauce Labs

These services can help execute tests across browser and
operating-system combinations without maintaining every environment
locally.

### 12.5 Understanding Playwright documentation

The official documentation has two particularly useful types of content:

**Guides**

-   Explain concepts and workflows.
-   Describe when and why to use a feature.
-   Provide step-by-step examples.

**API Reference**

-   Documents classes, methods, properties, parameters, and return
    values.
-   Helps when implementing a specific feature or understanding exact
    API behaviour.

**Recommended learning approach:** Read the relevant guide first to
understand the concept, then use the API Reference when implementing it.

Official documentation: https://playwright.dev/docs/intro

------------------------------------------------------------------------

## Module 1 --- Completion Checklist

-   [x] 1. What Playwright is
-   [x] 2. History and evolution of Playwright
-   [x] 3. Why Playwright was created
-   [x] 4. Problems Playwright aims to solve
-   [x] 5. Playwright vs Selenium
-   [x] 6. Playwright vs Cypress
-   [x] 7. Playwright vs Puppeteer
-   [x] 8. Playwright Library vs Playwright Test
-   [x] 9. Supported browsers and browser engines
-   [x] 10. Supported programming languages
-   [x] 11. Playwright capabilities and limitations
-   [x] 12. Playwright ecosystem and documentation structure

------------------------------------------------------------------------

## Module Summary

Playwright is a browser automation framework that provides a consistent
API for automating Chromium, Firefox, and WebKit. It supports multiple
programming languages and offers capabilities for UI automation, API
testing, network interception, browser isolation, debugging, and CI
execution.

Playwright Test adds a complete test-running experience for TypeScript
and JavaScript projects, including fixtures, assertions, parallel
execution, retries, and reporting.

Understanding these fundamentals provides the foundation for the next
stage: setting up a Playwright project and learning its project
structure and execution model.
