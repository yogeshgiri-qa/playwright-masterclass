# Playwright Masterclass

A structured, hands-on learning repository designed to take an SDET from Playwright fundamentals to building production-grade automation frameworks using **TypeScript**.

## Masterclass Goals

By completing this masterclass, you should be able to:

- Understand Playwright architecture and browser automation fundamentals.
- Automate modern web applications using TypeScript.
- Build reliable UI and API automation tests.
- Design maintainable automation frameworks using proven design patterns.
- Handle authentication, test data, network requests, and complex browser workflows.
- Debug failures and produce useful test reports.
- Execute tests across browsers and integrate them into CI/CD pipelines.
- Build end-to-end automation projects that demonstrate real-world SDET skills.

## Technology Stack

| Area | Technology |
|---|---|
| Programming language | TypeScript |
| Browser automation | Playwright |
| Test runner | Playwright Test |
| Package management | npm |
| IDE | Visual Studio Code |
| Version control | Git and GitHub |
| CI/CD | Jenkins / GitHub Actions / GitLab CI |
| API testing | Playwright APIRequestContext |
| Reporting | Playwright HTML Report and Trace Viewer |

---

# Masterclass Curriculum

Each module should contain:
- `README.md` — module overview and learning objectives.
- `notes/` — explanations, diagrams, examples, and reference notes.
- `practical/` — hands-on exercises and implementation tasks.

## Phase 1 — Foundations

### Module 01: Playwright Fundamentals
- What Playwright is
- History and evolution of Playwright
- Why Playwright was created
- Problems Playwright aims to solve
- Playwright vs Selenium
- Playwright vs Cypress
- Playwright vs Puppeteer
- Playwright Library vs Playwright Test
- Supported browsers and browser engines
- Supported programming languages
- Playwright capabilities and limitations
- Playwright ecosystem and documentation structure

### Module 02: Setup and Project Architecture
- Prerequisites and development environment
- Node.js and npm fundamentals required for Playwright
- Installing Playwright
- Creating a Playwright project
- Understanding the generated project structure
- Understanding `package.json` and dependencies
- Understanding `playwright.config.ts`
- Running the first test
- Running tests in headed and headless modes
- Browser installation and management
- TypeScript configuration basics

### Module 03: Playwright Architecture
- High-level Playwright architecture
- Client and server responsibilities
- Communication between client and Playwright server
- WebSocket communication
- Browser-specific protocols
- How Playwright controls Chromium, Firefox, and WebKit
- Test execution lifecycle
- Browser, context, and page relationship

## Phase 2 — Core Browser Automation

### Module 04: Locators and Selectors
- What locators are and why they matter
- Role locators
- Text locators
- Label locators
- Placeholder locators
- Test ID locators
- CSS selectors
- XPath selectors
- Chaining and filtering locators
- Handling multiple matching elements
- Strictness and locator uniqueness
- Locator best practices

### Module 05: Browser and Page Automation
- Browser launch and browser types
- Browser contexts
- Pages and multiple tabs
- Navigation methods
- Page title and URL
- Reload, back, and forward navigation
- Popups and new pages
- Frames and iframes
- Dialog handling
- Browser lifecycle management

### Module 06: Web Element Interactions
- Click and double-click
- Right-click
- Fill and type
- Clear and press
- Check and uncheck
- Radio buttons and checkboxes
- Dropdowns and select options
- Keyboard interactions
- Mouse interactions
- Drag and drop
- Hover
- Focus and blur
- Contenteditable elements

### Module 07: Waiting and Synchronization
- Why synchronization is required
- Playwright auto-waiting
- Actionability checks
- Locator waiting
- Page and navigation waiting
- Waiting for URL changes
- Waiting for responses and requests
- Waiting for load states
- Explicit waits and appropriate use
- Common synchronization mistakes
- Avoiding arbitrary timeouts

### Module 08: Assertions and Validations
- What assertions are
- Playwright `expect`
- Generic assertions
- Locator assertions
- Page assertions
- API response assertions
- Soft assertions
- Polling assertions
- Assertion timeouts
- Writing meaningful failure messages
- Assertion best practices

## Phase 3 — Test Engineering

### Module 09: Test Runner and Configuration
- Playwright Test overview
- Test files and test discovery
- Test configuration
- Projects
- Test filtering and grep
- Test timeout configuration
- Workers and parallel execution
- Retries
- Serial and parallel execution considerations
- Command-line options
- Environment-based configuration
- Test annotations and tags

### Module 10: Test Fixtures and Hooks
- What fixtures are
- Built-in fixtures
- Test-scoped and worker-scoped fixtures
- Custom fixtures
- Fixture dependencies
- `beforeEach` and `afterEach`
- `beforeAll` and `afterAll`
- Fixture setup and teardown
- Sharing reusable setup
- Fixture design best practices

### Module 11: Test Data Management
- Test data design
- Static test data
- JSON test data
- Data-driven testing
- Parameterized tests
- Dynamic test data
- Test data generation
- Environment variables and secrets
- Test data setup and cleanup
- Avoiding test data dependencies

### Module 12: API Testing
- API testing fundamentals
- `APIRequestContext`
- GET, POST, PUT, PATCH, and DELETE
- Headers and query parameters
- Request payloads
- Response status and headers
- JSON response validation
- Authentication in API tests
- Reusable API clients
- API test data setup and cleanup
- Combining API and UI testing

### Module 13: Network Interception and Mocking
- Browser network lifecycle
- Monitoring requests and responses
- Waiting for network events
- Request interception
- Modifying requests
- Mocking API responses
- Blocking resources
- Simulating error responses
- Handling network failures
- WebSocket basics and inspection
- Network testing best practices

### Module 14: Authentication and Authorization
- Authentication vs authorization
- UI-based login
- API-based authentication
- Storage state
- Reusing authenticated sessions
- Cookies and local storage
- Session handling
- Multiple user sessions
- Role-based test scenarios
- Secure handling of credentials and tokens

## Phase 4 — Framework Design and Advanced Automation

### Module 15: Page Object Model
- Page Object Model fundamentals
- Why use a design pattern
- Designing page classes
- Locators and page methods
- Reusable components
- Page object initialization
- Test organization
- Avoiding oversized page objects
- Page Object Model best practices
- Alternative patterns and trade-offs

### Module 16: Advanced Playwright
- Multiple browser contexts
- Multiple users and sessions
- Advanced popup and iframe handling
- File upload and download workflows
- Browser permissions
- Geolocation and device emulation
- Locale and timezone emulation
- Clock control
- PDF generation
- Advanced keyboard and mouse workflows
- Handling complex dynamic applications

### Module 17: Debugging and Reporting
- Debugging test failures
- Playwright Inspector
- Debug mode
- Trace Viewer
- Screenshots
- Video recording
- HTML reports
- Console logs
- Network logs
- Test annotations and attachments
- Failure investigation workflow
- Flaky test diagnosis

### Module 18: Cross-Browser and Mobile Testing
- Browser projects
- Chromium testing
- Firefox testing
- WebKit testing
- Browser-specific issues
- Browser channels
- Device descriptors
- Mobile viewport and touch emulation
- Browser compatibility strategy
- Real-device testing considerations
- Cloud browser execution

### Module 19: Performance and Reliability
- Functional test reliability
- Sources of flaky tests
- Test isolation
- Stable locator strategy
- Test data independence
- Retry strategy and its limitations
- Execution time optimization
- Parallel execution considerations
- Basic page performance measurements
- When to use dedicated performance tools such as JMeter or k6

### Module 20: Security and Accessibility Testing
- Security testing fundamentals for SDETs
- Authentication and authorization test scenarios
- Input validation checks
- Secure handling of test credentials
- Basic security checks in browser workflows
- Understanding the role of SAST, DAST, and dependency scanning
- Accessibility testing fundamentals
- Semantic roles and accessible names
- Keyboard accessibility checks
- Integrating axe-core with Playwright
- Scope and limitations of browser automation for security testing

## Phase 5 — Delivery and Production Frameworks

### Module 21: CI/CD Integration
- CI/CD fundamentals
- Running Playwright in Jenkins
- Running Playwright in GitHub Actions
- Running Playwright in GitLab CI/CD
- Installing browsers in CI environments
- Environment variables and secrets
- Headless execution
- Parallel execution in pipelines
- Publishing reports and artifacts
- Test result handling
- Pipeline failure analysis

### Module 22: Framework Development
- Framework architecture
- Folder and file organization
- Configuration management
- Environment management
- Reusable utilities
- Page Object Model integration
- API client integration
- Test data layer
- Logging strategy
- Reporting strategy
- Error handling
- Authentication management
- CI/CD integration
- Framework maintainability
- Coding standards and best practices

---

# Capstone Projects

Build these projects after developing the relevant skills in the curriculum.

1. **UI Automation Framework** — Build a maintainable UI automation framework using TypeScript and Playwright Test.
2. **API Automation Framework** — Build reusable API tests with request handling, validations, authentication, and test data management.
3. **Combined UI and API Framework** — Integrate UI and API workflows in a single test solution.
4. **Cross-Browser Automation Framework** — Execute a common test suite across Chromium, Firefox, and WebKit.
5. **Production-Grade Automation Framework** — Bring together configuration, fixtures, page objects, API clients, test data, reporting, logging, and CI/CD.

For each project, document:
- Problem statement and scope
- Requirements and assumptions
- Architecture and folder structure
- Implementation decisions
- How to install and run the project
- Test scenarios covered
- Reports and sample execution evidence
- Known limitations and future improvements

---

# Repository Structure

```text
playwright-mastery/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── 01-fundamentals/
│   ├── README.md
│   ├── notes/
│   │   └── module-01-playwright-fundamentals.md
│   └── practical/
│       └── README.md
│
├── 02-setup-and-project-architecture/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 03-playwright-architecture/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 04-locators-and-selectors/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 05-browser-and-page-automation/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 06-web-element-interactions/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 07-waiting-and-synchronization/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 08-assertions-and-validations/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 09-test-runner-and-configuration/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 10-test-fixtures-and-hooks/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 11-test-data-management/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 12-api-testing/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 13-network-interception-and-mocking/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 14-authentication-and-authorization/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 15-page-object-model/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 16-advanced-playwright/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 17-debugging-and-reporting/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 18-cross-browser-and-mobile-testing/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 19-performance-and-reliability/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 20-security-and-accessibility-testing/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 21-ci-cd-integration/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── 22-framework-development/
│   ├── README.md
│   ├── notes/
│   └── practical/
│
├── projects/
│   ├── 01-ui-automation-framework/
│   ├── 02-api-automation-framework/
│   ├── 03-ui-api-combined-framework/
│   ├── 04-cross-browser-framework/
│   └── 05-production-grade-automation-framework/
│
└── resources/
    ├── official-documentation.md
    ├── useful-tools.md
    └── learning-resources.md
```

---

# How to Use This Repository

1. Follow the modules in numerical order.
2. Read the module notes before starting practical exercises.
3. Complete the hands-on exercises before moving to the next module.
4. Use TypeScript for all Playwright practical work.
5. Commit meaningful progress to GitHub regularly.
6. Build the capstone projects after completing the relevant modules.
7. Update module checklists as you complete each topic.

## Module Progress Tracker

- [x] Module 01 — Playwright Fundamentals
- [ ] Module 02 — Setup and Project Architecture
- [ ] Module 03 — Playwright Architecture
- [ ] Module 04 — Locators and Selectors
- [ ] Module 05 — Browser and Page Automation
- [ ] Module 06 — Web Element Interactions
- [ ] Module 07 — Waiting and Synchronization
- [ ] Module 08 — Assertions and Validations
- [ ] Module 09 — Test Runner and Configuration
- [ ] Module 10 — Test Fixtures and Hooks
- [ ] Module 11 — Test Data Management
- [ ] Module 12 — API Testing
- [ ] Module 13 — Network Interception and Mocking
- [ ] Module 14 — Authentication and Authorization
- [ ] Module 15 — Page Object Model
- [ ] Module 16 — Advanced Playwright
- [ ] Module 17 — Debugging and Reporting
- [ ] Module 18 — Cross-Browser and Mobile Testing
- [ ] Module 19 — Performance and Reliability
- [ ] Module 20 — Security and Accessibility Testing
- [ ] Module 21 — CI/CD Integration
- [ ] Module 22 — Framework Development

## Official Resources

- [Playwright Documentation](https://playwright.dev/docs/intro)
- [Playwright API Reference](https://playwright.dev/docs/api/class-playwright)
- [Playwright Test Documentation](https://playwright.dev/docs/intro)
- [Playwright GitHub Repository](https://github.com/microsoft/playwright)

---

**Learning principle:** Understand the concept, learn why it exists, see how it works, implement it with TypeScript, and apply it in a realistic automation scenario.
