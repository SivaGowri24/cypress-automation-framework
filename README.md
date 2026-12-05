Cypress Automation Framework
Overview
This project is a Cypress-based automation framework built using JavaScript for UI and API testing.

The framework follows industry-standard automation practices such as:

Page Object Model (POM)
Reusable Custom Commands
Test Data Management using Fixtures
Mochawesome Reporting
GitHub Version Control
CI/CD Integration using GitHub Actions
Tech Stack
Cypress
JavaScript
Node.js
Git
GitHub
GitHub Actions
Mochawesome Reporter
Project Structure
cypress
├── e2e
│   └── Test Scenarios
├── fixtures
│   └── Test Data Files
├── pages
│   └── Page Object Classes
└── support
    ├── commands.js
    └── configuration files
Features
UI Automation Testing
API Testing
Data-Driven Testing
Page Object Model Framework
Custom Commands
Test Reporting using Mochawesome
Continuous Integration using GitHub Actions
Installation
Clone the repository:

git clone https://github.com/SivaGowri24/cypress-automation-framework.git
Install dependencies:

npm install
Execute Tests
Open Cypress Test Runner:

npx cypress open
Run tests in headless mode:

npx cypress run
Reporting
Mochawesome Reporter is integrated for execution reporting.

Reports are generated after test execution and can be reviewed for test results and execution details.

Version Control
The framework is managed using Git and GitHub with repository best practices including:

.gitignore configuration
Commit history tracking
Branch synchronization
Source code versioning
Author
Siva Gowri Ratnam Chitrada
