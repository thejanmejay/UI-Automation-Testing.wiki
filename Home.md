# # UI Automation Testing

Welcome to the project Wiki!  
This space provides documentation, guidance, and the roadmap for contributors and users of the automation test suite.

- [Project Overview](./Project-Overview)
- [Setup Guide](./Setup-Guide)
- [Running Tests](./Running-Tests)
- [Troubleshooting](./Troubleshooting)
- [Contributing](./Contributing)

# Project Overview

This project is a UI automation testing suite using Selenium WebDriver and WebDriverManager.

## Purpose
- Automate regression testing for web applications.
- Integrate with CI/CD pipelines for continuous validation.

## Technologies Used
- Java 21
- Maven
- Selenium 4.20.0
- WebDriverManager 5.8.0
- JUnit 5

# Setup Guide

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
2. Open in Eclipse or IntelliJ.
3. Build using Maven:
mvn clean install
4. Run tests:
mvn test

---

#### 🧪 **Running Tests**
```markdown
# Running Tests

Tests can be executed via:
- IDE (Eclipse/IntelliJ): Right-click > Run
- Maven CLI:
  ```bash
  mvn test
Reports are generated in the /target/surefire-reports/ directory.

---

#### 🛠️ **Troubleshooting**
```markdown
# Troubleshooting

## Common Issues
- ❗ **WebDriverManagerException**: Update WebDriverManager or browser version.
- ❗ **CDP warning**: Safe to ignore if tests are passing, or add devtools dependency.

Feel free to open an issue if you encounter problems.
# Contributing

## Guidelines
- Fork and clone the repo.
- Create a new branch for your changes.
- Make sure to test before committing.
- Use descriptive commit messages.

Submit a pull request for review.

Thanks for contributing!
