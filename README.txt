QA Playwright Automation Framework

Overview
A scalable and production-ready UI automation framework built using Playwright.
Designed to simulate real-world QA workflows with Page Object Model (POM), reusable fixtures, environment configurations, and detailed reporting.
This framework demonstrates strong capabilities in test automation, debugging, and end-to-end testing, aligning with modern QA engineering practices.

Tech Stack
Playwright (JavaScript)
Node.js
dotenv (Environment Management)
HTML Reporting
Key Features
Page Object Model (POM) architecture
Reusable fixtures for login/session handling
Environment-based configuration (.env support)
End-to-End (E2E) and Functional test coverage
Automatic screenshots & video capture on failure
HTML test reports
Scalable and modular folder structure

Project Structure
qa-playwright-framework/
│── tests/              # Test cases (auth, e2e)
│── pages/              # Page Object Models
│── fixtures/           # Reusable test fixtures
│── utils/              # Helpers, logger, test data
│── config/             # Environment config
│── reports/            # Test reports & logs
│── .env                # Environment variables
│── playwright.config.js
│── package.json

Environment Setup
Create a .env file in the root directory:

BASE_URL=https://example.com
USERNAME=admin
PASSWORD=password
Installation & Setup
# Initialize project
npm init -y

# Install dependencies
npm install -D @playwright/test dotenv

# Install browsers
npx playwright install
Running Tests
# Run all tests
npx playwright test

# Run specific test file
npx playwright test tests/auth/login.spec.js

# Run in headed mode
npx playwright test --headed

# Show HTML report
npx playwright show-report
Reporting
HTML reports generated after execution
Screenshots captured on test failure
Video recording retained for failed tests
Sample Test Scenarios
Login functionality validation
End-to-end purchase flow
Error handling & UI validation
Future Enhancements
CI/CD integration using GitHub Actions
Docker-based execution
API testing integration
Parallel test execution
Tag-based test execution (Smoke, Regression)
Learning Outcomes
Built a real-world automation framework from scratch
Implemented scalable test architecture using POM
Gained experience in debugging, reporting, and test design
Understood industry QA practices and workflows

Author
Tejas Sheshadri
Cybersecurity & QA Enthusiast
LinkedIn: https://linkedin.com/in/tejas-shesh-cybersecurity

Acknowledgment
This project is built for learning, portfolio demonstration, and showcasing QA Automation skills aligned with industry standards.

