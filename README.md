APITestAutomation
A scalable API Test Automation framework built using Playwright and TypeScript to validate REST API endpoints, verify responses, and ensure API reliability.

🚀 Project Overview
APITestAutomation is an API automation testing project designed to automate REST API testing using Playwright.

The framework focuses on validating API requests and responses, HTTP status codes, response payloads, headers, and API functionality.

🛠️ Tech Stack
Automation Tool: Playwright
Programming Language: TypeScript / JavaScript (update based on your project)
Test Framework: Playwright Test
API Testing: Playwright APIRequestContext
Package Manager: npm
Version Control: Git & GitHub
📁 Project Structure

text
APITestAutomation/
│
├── tests/
│   └── API test specifications
│
├── playwright.config.ts
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
Update this structure to match your actual project folders and files.

⚙️ Prerequisites
Make sure you have the following installed:

Node.js
npm
Visual Studio Code (recommended)
Git
📥 Installation
Clone the repository:


bash
git clone https://github.com/parurajeshqa/APITestAutomation.git
Navigate to the project directory:


bash
cd APITestAutomation
Install dependencies:


bash
npm install
▶️ Running Tests
Run all API tests:


bash
npx playwright test
Run tests in headed mode:


bash
npx playwright test --headed
Run a specific test file:


bash
npx playwright test tests/example.spec.ts
📊 Test Reports
Generate and view the Playwright HTML report:


bash
npx playwright show-report
🧪 API Testing Scenarios
The framework can cover the following API testing scenarios:

GET API requests
POST API requests
PUT API requests
PATCH API requests
DELETE API requests
HTTP status code validation
Response body validation
Response header validation
JSON schema validation
Positive and negative test scenarios
API error handling
🔍 Key Benefits
Automated REST API testing.
Reusable API test scripts.
Faster regression testing.
Improved API quality and reliability.
Easy integration with CI/CD pipelines.
Maintainable and scalable test automation.
🔄 Future Enhancements
Integrate GitHub Actions for CI/CD execution.
Add environment-based test configuration.
Implement reusable API utility methods.
Add JSON schema validation.
Integrate automated test reporting.
👨‍💻 Author
Paru Mohan

QA Automation Engineer | Playwright | API Testing | TypeScript

📌 Repository
GitHub: https://github.com/parurajeshqa/APITestAutomation

⭐ If you find this project useful, feel free to star the repository!
