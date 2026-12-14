# Test Plan – Sauce Demo Store

**Application under test:** https://sauce-demo.myshopify.com/
**Prepared by:** Srinidhi MS
**Type:** Manual functional testing, web (desktop and mobile browsers)

> Paste this file into the Google Doc. `test_report.csv` and `bug_report.csv` go into the Google Sheet as two tabs.

---

## Part 1 – Test Plan

### 1. Key elements of a complete test plan for this app

| Element | For the Sauce Demo store |
|---|---|
| **Test plan ID and introduction** | TP-SAUCE-01. Covers the customer-facing storefront of a Shopify demo shop. |
| **Objectives** | Confirm that a shopper can find products, manage a cart, create and use an account, and reach checkout without errors. |
| **Scope: in** | Home page, Catalog (`/collections/all`), product detail pages, Search, Cart (`/cart`), Checkout entry, Log In / Sign up (`/account`), Wish list, header and footer links, sold-out handling. |
| **Scope: out** | Shopify admin, payment-gateway processing, real orders and refunds, email delivery, load and penetration testing. |
| **Test items and features** | Listed in Part 2, plus the cross-cutting checks below (UI, compatibility, usability). |
| **Approach** | Requirements-based manual testing with positive and negative cases, boundary values on quantity, exploratory sessions, and a short regression pass after each fix. |
| **Environment** | Chrome, Firefox and Edge (latest) on Windows/Linux; Chrome on Android; Safari on iOS. Screen widths 1440, 1024, 768 and 375 px. |
| **Test data** | Valid and invalid email formats, strong and weak passwords, quantities 0 / 1 / 2 / 99 / -1 / text, search terms that do and do not match. |
| **Entry criteria** | Site reachable, build stable, test cases reviewed, test accounts ready. |
| **Exit criteria** | 100% of planned cases executed, every Critical/High bug fixed and retested, no open blocker. |
| **Suspension / resumption** | Suspend if the site is down or the cart/checkout is blocked. Resume once the blocker is fixed. |
| **Deliverables** | Test plan, scenarios, test cases, test execution report, bug report, summary. |
| **Roles** | Test lead (plan, sign-off), tester (design and execution), developer (fixes). |
| **Schedule** | Day 1 plan and design, Day 2–3 execution, Day 4 retest and report. |
| **Risks and mitigation** | Third-party demo store can change or go offline (capture screenshots as evidence). Checkout may need real payment details (stop at the payment step). Sold-out items limit cart tests (use in-stock items). |
| **Defect management** | Each bug gets an ID, steps, expected vs actual, severity (Critical/High/Medium/Low), priority, status, and a screenshot. |

### 2. Why scope and objectives matter

- **Scope sets the boundary.** Stating what is in and out (for example, no real payments and no Shopify admin) stops time going on areas nobody asked about. It also makes it clear what "done" covers.
- **Objectives turn testing into checkable goals.** "A shopper can add an in-stock item and reach checkout" can be passed or failed. "Test the cart" cannot.
- **Effort and priority follow from them.** High-risk money paths (cart, checkout, login) get the most cases. Low-risk pages such as About Us get a smoke check.
- **They align everyone.** Developers, testers and stakeholders agree up front what will be tested and why. That avoids gaps and duplicated work, and it gives sign-off a clear basis.
- **They support exit decisions.** When every objective in scope is met and no blocker is open, testing can stop with confidence.

### 3. Types of testing to apply

| Type | What it covers here | Why it matters |
|---|---|---|
| **Functional** | Search, catalog, product page, add to cart, update/remove, login, sign up, checkout entry | Confirms each feature does what a shopper expects. This is the core value of the store. |
| **UI / visual** | Layout, images, prices, buttons, the SOLD OUT label | A broken layout or wrong price label costs sales and trust. |
| **Usability** | Navigation clarity, error messages, number of steps to buy | Shoppers leave if the flow is confusing. |
| **Compatibility (cross-browser / device)** | Chrome, Firefox, Edge, Safari, mobile widths | Customers use many browsers and phones. The site must work on all of them. |
| **Responsive** | 1440 → 375 px layouts, mobile menu | Much e-commerce traffic is mobile. |
| **Negative / validation** | Invalid email, empty fields, quantity 0, -1 or text, adding sold-out items | Makes sure bad input is handled gracefully. |
| **Regression** | Re-running key flows after fixes | Fixes must not break working features. |
| **Smoke / sanity** | Home loads, catalog loads, cart opens, login page opens | A fast go/no-go check before deeper testing. |
| **Security (basic)** | Password masking, HTTPS, no account data leaks in the URL | Protects customer data on login and sign-up. |
| **Performance (basic)** | Page load time on home and catalog | Slow pages reduce conversions. |
| **Accessibility (basic)** | Alt text on product images, keyboard navigation, contrast | Lets every customer shop, and meets accessibility guidelines. |

---

## Part 2 – Test Scenarios and Test Cases

### 1. Five main user functionalities

1. **Browse catalog and view product details**: Home, Catalog, product page
2. **Search products**: header Search
3. **Shopping cart**: add, update quantity, remove, sold-out handling
4. **Customer account**: Sign up, Log In, Forgot password
5. **Checkout**: proceed from the cart to Shopify checkout

### 2. A test scenario for each (high-level goal)

| ID | Functionality | Scenario |
|---|---|---|
| TS-01 | Browse | Shopper browses the catalog and opens a product to see its details. |
| TS-02 | Search | Shopper searches for a product by name and finds it. |
| TS-03 | Cart | Shopper adds an in-stock product to the cart and adjusts the order. |
| TS-04 | Account | A new shopper registers and then logs in to their account. |
| TS-05 | Checkout | Shopper proceeds from the cart to checkout to place an order. |

### 3. Positive and negative scenarios

| ID | Type | Scenario |
|---|---|---|
| TS-01-P | Positive | Catalog lists every product with name, image and price. Clicking one opens its detail page. |
| TS-01-N | Negative | Opening a product URL that does not exist shows a "not found" page, not a crash. |
| TS-02-P | Positive | Searching "jacket" returns Grey jacket and Noir jacket. |
| TS-02-N | Negative | Searching a nonsense term returns a clear "no results" message. |
| TS-03-P | Positive | Adding Grey jacket updates "My Cart (1)" and the cart shows the item, price and total. |
| TS-03-N | Negative | A SOLD OUT product (Bronze sandals) cannot be added to the cart. |
| TS-03-N2 | Negative | Quantity 0, negative or text is rejected or removes the line. It is never saved as an invalid amount. |
| TS-04-P | Positive | Sign up with valid details creates an account. Log In with it succeeds. |
| TS-04-N | Negative | Log In with a wrong password shows an error and keeps the user logged out. |
| TS-04-N2 | Negative | Sign up with an invalid email or empty required fields is blocked with a message. |
| TS-05-P | Positive | Check Out with items in the cart opens the Shopify checkout with the same items and total. |
| TS-05-N | Negative | Check Out with an empty cart does not start a checkout and tells the user the cart is empty. |

### 4. Test scenario vs. test case

| | Test scenario | Test case |
|---|---|---|
| **What** | A one-line, high-level *what to test*: a user goal. | A detailed *how to test*: preconditions, exact steps, data and expected result. |
| **Level of detail** | Low. "User adds a product to the cart." | High. Step 1 open `/collections/all`, step 2 click Grey jacket, step 3 click Add to Cart, expected "My Cart (1)". |
| **Derived from** | Requirements and user stories | Scenarios: one scenario usually expands into several test cases (positive, negative, boundary). |
| **Purpose** | Coverage: make sure no feature is missed. | Execution: repeatable, pass/fail evidence. |
| **Who uses it** | Test leads, BAs, stakeholders, for planning and review | Testers, for running and reporting |

---

## Part 3 – Test Scripts

### 1. Positive and negative test cases

All test cases, with steps, data and expected results, are in **`test_report.csv`** (Google Sheet, tab **Test Report**). Fill in *Actual Result* and *Status* while you run them. Record anything that fails in **`bug_report.csv`** (tab **Bug Report**).

Summary: 24 cases. TC-01–05 Browse, TC-06–08 Search, TC-09–15 Cart, TC-16–21 Account, TC-22–24 Checkout. 14 are positive and 10 are negative.

### 2. Handling browser interactions in the test script

- **Locate elements reliably.** Prefer stable attributes (`id`, `name`, `data-*`), then short CSS selectors, and use XPath only for text-based lookups such as "the product named Grey jacket". Avoid absolute XPaths that break when the layout changes.
- **Entering text.** Wait until the field is visible and enabled, `clear()` it, then `send_keys()` the test data. Read the data from a data file instead of hard-coding it. Never store real passwords in the script; keep them in environment variables.
- **Clicking buttons and links.** Wait for *element to be clickable* before clicking. After the click, wait for the result (a new URL, the cart count changing, or an error message) instead of pausing for a fixed time.
- **Explicit waits, no `sleep()`.** Use `WebDriverWait` with Expected Conditions (`visibility_of_element_located`, `element_to_be_clickable`, `url_contains`, `text_to_be_present_in_element`). This makes scripts both faster and stable.
- **Dropdowns and quantity fields.** Use the `Select` class for `<select>` elements. For quantity inputs, clear and type the value, then click *Update* and assert the new line total.
- **Pop-ups, alerts and new tabs.** Switch to them (`switch_to.alert`, `switch_to.window`) and back again. Close cookie or newsletter pop-ups before continuing.
- **Assertions.** Compare actual and expected values (title, URL, cart count, price, error text) at each checkpoint, so a failure points to the exact step.
- **Page Object Model.** Wrap each page (Home, Catalog, Product, Cart, Login) in a class with its locators and actions. Tests then read like the scenario, and a locator change is fixed in one place.
- **Evidence and clean-up.** Take a screenshot on failure, log each step, and always close the browser in teardown, even when the test fails.
