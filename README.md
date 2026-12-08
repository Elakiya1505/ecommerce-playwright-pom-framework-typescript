🛒 Ecommerce Playwright POM Framework — TypeScript
A scalable end-to-end UI test automation framework built using Playwright Test, TypeScript, and the Page Object Model (POM) design pattern for the CloudBerry Store.

This project demonstrates type-safe automation, reusable page objects, data-driven testing, cross-browser validation, and CI/CD integration for maintainable ecommerce testing.
✨ Key Highlights
- Page Object Model (POM) architecture with reusable locators and actions
- TypeScript-based page classes and typed test data
- Data-driven login testing using external JSON
- Cross-browser execution: Chromium, Firefox, WebKit and Microsoft Edge
- Tag-based sanity, regression and data-driven test execution
- Parallel execution, automatic waiting and retry support
- HTML reporting with screenshots, videos and traces on failure
- GitHub Actions workflow for CI/CD
🏗️ Architecture Overview
Test Specifications (.spec.ts)
            ↓
Page Objects (.ts)
            ↓
Locators & Reusable Actions
            ↓
CloudBerry Store
The Page Object Model separates test scenarios from UI locators and actions, reducing duplication and improving readability, maintainability and scalability.
📁 Project Structure
ecommerce-playwright-pom-framework-typescript/
├── .github/
│   └── workflows/
│       └── playwright.yml
├── pages/
│   ├── HomePage.ts
│   ├── LoginPage.ts
│   ├── AccountPage.ts
│   ├── CategoryPage.ts
│   ├── ProductPage.ts
│   ├── CheckoutPage.ts
│   └── AffiliatePage.ts
├── tests/
│   ├── TC01_LaunchApplication.spec.ts
│   ├── TC02_Login.spec.ts
│   ├── TC03_AddToCart.spec.ts
│   ├── TC04_CompletePurchase.spec.ts
│   ├── TC05_AddToWishList.spec.ts
│   └── TC06_AddAffiliate.spec.ts
├── utils/
│   └── CloudBerryStoreTestData.json
├── playwright.config.ts
├── package.json
└── README.md
🧪 Test Scenarios
Test ID	Test Scenario	Test Suite
TC01	Launch application and validate page title	Sanity, Regression
TC02	Data-driven login and account validation	Sanity, Regression, Data-driven
TC03	Add product to cart with a dynamic delivery date	Sanity, Regression
TC04	Complete purchase and validate order confirmation	Sanity, Regression
TC05	Add product to wishlist and validate success message	Regression
TC06	Register affiliate details and validate success message	Regression


⚙️ Tech Stack
- Playwright Test (v1.61.1)
- TypeScript / Node.js
- Page Object Model (POM)
- JSON test data
- Git & GitHub
- GitHub Actions
🛠️ Installation & Setup
Prerequisites: Node.js (supported LTS version), npm and Git.
Clone the repository
git clone https://github.com/Elakiya1505/ecommerce-playwright-pom-framework-typescript.git
cd ecommerce-playwright-pom-framework-typescript
Install dependencies and browsers
npm install
npx playwright install
npx playwright install msedge
Use authorized test accounts with saved shipping addresses where required. Affiliate registration requires suitable test account state. Keep credentials out of version control.
▶️ Running Tests
Command	Description
npm test	Run all tests
npm run sanity	Run sanity tests
npm run regression	Run regression tests
npm run datadriven	Run data-driven login tests
npm run report	Open the HTML report


Run a specific test
npx playwright test tests/TC04_CompletePurchase.spec.ts
Cross-browser execution
npx playwright test --project=chrome
npx playwright test --project=firefox
npx playwright test --project=safari
npx playwright test --project=edge
The chrome project uses Chromium; safari uses Playwright WebKit.
Debug mode
npx playwright test --debug
📊 Reporting
Playwright generates an HTML report and retains the following artifacts on failure:
- Screenshots
- Videos
- Trace files
Report: playwright-report/
Test artifacts: test-results/
npx playwright show-report
🚀 CI/CD Integration
The GitHub Actions workflow is configured to run tests on pushes and pull requests to main and master, and upload the HTML report as a build artifact.
GitHub Push / Pull Request → Install Dependencies → Run Tests → Upload Report
CI setup note: The current browser projects use headed mode. Configure headless mode for CI (or use a virtual display) and install Microsoft Edge on the runner before executing all four projects.
🎯 What This Project Demonstrates
- TypeScript-based test automation and typed page objects
- Clean framework design and separation of concerns
- Data-driven and end-to-end ecommerce testing
- Cross-browser testing and failure analysis
- CI/CD-ready automation practices

👩‍💻 Author
Elakiya Krishnaraj
QA & Test Automation | Playwright | TypeScript | JavaScript | Selenium

GitHub: Elakiya1505
