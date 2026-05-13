# Selenium Java Automation Framework

A scalable and maintainable Selenium Automation Framework built using Java, Selenium WebDriver, TestNG, Maven, and Page Object Model (POM).

This framework is designed for Web UI Automation with support for reporting, reusable utilities, and CI/CD integration.

---

## Features

✅ Selenium WebDriver  
✅ Java Automation Framework  
✅ TestNG Integration  
✅ Page Object Model (POM)  
✅ Maven Build Management  
✅ Allure Reporting  
✅ Screenshot Capture on Failure  
✅ Cross Browser Testing  
✅ Reusable Utilities  
✅ CI/CD Ready Framework  
✅ Jenkins Integration  
✅ Docker Support  

---

## Tech Stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![TestNG](https://img.shields.io/badge/TestNG-red?style=for-the-badge)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## Project Structure

```bash
src
 ├── main
 │    ├── java
 │    │     ├── base
 │    │     ├── pages
 │    │     ├── utilities
 │    │     └── listeners
 │
 ├── test
 │    ├── java
 │    │     ├── tests
 │    │     └── runners
 │
 ├── resources
 │
 ├── test-output
 │
 └── pom.xml
```

---

## 📚 Framework Components

###  Base Layer
- WebDriver setup
- Browser initialization
- Configuration management

###  Page Layer
- Page Object classes
- Web element handling
- Reusable methods

###  Test Layer
- Test scenarios
- Assertions
- Parallel execution

###  Utilities
- Screenshot utility
- Wait utility
- Excel utility
- Config reader

---

## Reporting

- Allure Reports
- TestNG Reports
- Screenshot attachment on failure

---

## CI/CD Integration

- Jenkins Pipeline
- Maven Build Execution
- Docker Execution Support

---

## How to Run Tests

### Run using Maven

```bash
mvn clean test
```

### Generate Allure Report

```bash
allure serve allure-results
```

---

## Purpose

This repository is created to:

- Build scalable Selenium automation frameworks
- Practice enterprise automation architecture
- Demonstrate QA Automation skills
- Integrate automation with CI/CD pipelines

---

## Future Enhancements

- Selenium Grid
- GitHub Actions
- AWS Integration
- Parallel Execution
- Cross Browser Execution
- API + UI Hybrid Framework

---

## Author

Gaurav Kumar  
Senior QA Automation Engineer

---

## Support

If you find this repository useful, give it a ⭐ on GitHub.
