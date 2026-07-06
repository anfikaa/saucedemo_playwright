# SauceDemo Automation Testing with Playwright

## Overview

This project demonstrates basic web automation testing using **Playwright** and **JavaScript** on the SauceDemo application.

The project was created as a practice portfolio to demonstrate fundamental QA Automation skills, including positive and negative testing scenarios.

**Application Under Test (AUT)**
https://www.saucedemo.com/

---

## Tech Stack

* JavaScript
* Playwright
* Node.js

---

## Project Structure

```text
saucedemo-playwright/
│
├── tests/
│   ├── login.spec.js
│   ├── invalidLogin.spec.js
│   └── addToCart.spec.js
│
├── package.json
├── playwright.config.js
└── README.md
```

---

## Installation

Clone this repository:

```bash
git clone https://github.com/your-username/saucedemo-playwright.git
```

Move into the project folder:

```bash
cd saucedemo-playwright
```

Install dependencies:

```bash
npm install
```

Install Playwright browsers:

```bash
npx playwright install
```

---

## Running the Tests

Run all test cases:

```bash
npx playwright test
```

Run Login test only:

```bash
npx playwright test tests/login.spec.js
```

Run Invalid Login test only:

```bash
npx playwright test tests/invalidLogin.spec.js
```

Run Add to Cart test only:

```bash
npx playwright test tests/addToCart.spec.js
```

Run tests in headed mode:

```bash
npx playwright test --headed
```

View the HTML report:

```bash
npx playwright show-report
```

---

# Test Scenarios

## TC001 – Login with Valid Credentials

### Objective

Verify that a registered user can successfully log in using valid credentials.

### Test Steps

1. Open SauceDemo.
2. Enter a valid username.
3. Enter a valid password.
4. Click the **Login** button.
5. Verify the user is redirected to the Inventory page.

### Expected Result

The user is successfully logged in and redirected to the Inventory page.

---

## TC002 – Login with Invalid Password (Negative Test)

### Objective

Verify that the application prevents login when an incorrect password is entered.

### Test Steps

1. Open SauceDemo.
2. Enter a valid username.
3. Enter an invalid password.
4. Click the **Login** button.
5. Verify the error message is displayed.

### Expected Result

The login attempt is rejected and an appropriate error message is shown.

---

## TC003 – Add Product to Cart

### Objective

Verify that a logged-in user can add one product to the shopping cart.

### Test Steps

1. Login with valid credentials.
2. Click **Add to Cart** on the Sauce Labs Backpack product.
3. Verify the shopping cart badge displays **1**.

### Expected Result

The selected product is successfully added to the shopping cart.

---

# Test Coverage

| Test Case | Description                  | Type     |
| --------- | ---------------------------- | -------- |
| TC001     | Login with valid credentials | Positive |
| TC002     | Login with invalid password  | Negative |
| TC003     | Add one product to cart      | Positive |

---

## Sample Credentials

| Username      | Password     |
| ------------- | ------------ |
| standard_user | secret_sauce |

---

## Learning Objectives

This project demonstrates the following QA Automation concepts:

* Browser automation using Playwright
* UI element interaction
* Assertions and verification
* Positive testing
* Negative testing
* End-to-end user workflow
* Basic test organization

---

## Future Improvements

Planned enhancements for this project include:

* Implementing the Page Object Model (POM)
* Using Playwright Fixtures
* Generating Allure Reports
* Running tests in parallel
* Integrating with GitHub Actions (CI/CD)
* Adding screenshots and videos for failed test cases
* Parameterizing test data
