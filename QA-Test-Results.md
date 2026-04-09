# Testing Report

## Table of Contents
- [Release 2](#release-2)
  - [2.1 Unit Testing](#11-unit-testing)
  - [2.2 Test Code Coverage](#12-test-code-coverage)
  - [2.3 SonarQube Report](#16-sonarqube-report)
- [Release 3](#release-3)
  - [3.1 Unit Testing](#31-unit-testing)
  - [3.2 Test Code Coverage](#32-test-code-coverage)
  - [3.3 SonarQube Report](#33-sonarqube-report)

## Code Quality Metrics Over Time
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=TeamCappin_PlayLocal&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=TeamCappin_PlayLocal)
[![Bugs](https://sonarcloud.io/api/project_badges/measure?project=TeamCappin_PlayLocal&metric=bugs)](https://sonarcloud.io/summary/new_code?id=TeamCappin_PlayLocal)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=TeamCappin_PlayLocal&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=TeamCappin_PlayLocal)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=TeamCappin_PlayLocal&metric=coverage)](https://sonarcloud.io/summary/new_code?id=TeamCappin_PlayLocal)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=TeamCappin_PlayLocal&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=TeamCappin_PlayLocal)

<img width="410" height="219" alt="image" src="https://github.com/user-attachments/assets/b9e6388a-b76e-4553-be6f-e0bc34a019f4" />

<img width="410" height="219" alt="image" src="https://github.com/user-attachments/assets/528b1bf0-a5b3-4222-a2dd-282187e3109b" />

<img width="410" height="219" alt="image" src="https://github.com/user-attachments/assets/ad75d3ed-c76c-498f-a148-2f87f39e1443" />
<img width="410" height="219" alt="image" src="https://github.com/user-attachments/assets/27e75bab-4118-4c4f-bbd3-f311d5804a37" />

We can see from those graphs that since the beginning of release 3 (Feb 09), we have significantly reduce the rate of bugs and duplications while improving significantly the coverage (tests) as the KLOC increased. This has been achieved by reinforcing CI/CD workflows for each PR and quality gate as well as patch coverage with Lint checks. 

# Release 2

## 2.1 Unit Testing
<img width="1213" height="681" alt="image" src="https://github.com/user-attachments/assets/cbd34f00-b2a7-4fd9-881d-de64d858c2ce" />

## 2.2 Test Code Coverage

Code coverage is monitored through **Codecov**: https://app.codecov.io/gh/TeamCappin/PlayLocal
---


## 2.3 SonarQube Report
https://sonarcloud.io/summary/new_code?id=TeamCappin_PlayLocal
<img width="1094" height="474" alt="image" src="https://github.com/user-attachments/assets/d2af2c1d-ae12-4c7f-967f-92cdbb46db27" />


# Release 3

<img width="712" height="419" alt="image" src="https://github.com/user-attachments/assets/02d1d4aa-604a-4612-9e78-ecfd46f24ea5" />

## 3.1 Unit Testing

Release 3 expands unit testing coverage to include newly implemented features such as:

- Authentication flows (Forgot Password, Reset Password, MFA)
- Email service integration
- Privacy and profile management features
- Additional backend validation and service logic

Tests follow the **AAA pattern (Arrange, Act, Assert)** and focus on:

- Service-layer logic validation
- Controller validation and request handling
- Edge cases and error handling

---

## 3.2 Test Code Coverage

Code coverage continues to be tracked via **Codecov**:  
https://app.codecov.io/gh/TeamCappin/PlayLocal  

Improvements in Release 3 include:

- Increased coverage on authentication and security-related modules  
- Better branch coverage for error scenarios  
- More consistent testing across backend services  

---

## 3.3 SonarQube Report

https://sonarcloud.io/summary/new_code?id=TeamCappin_PlayLocal  

Release 3 focuses on improving code quality by:

- Reducing **code smells**
- Fixing **maintainability issues**
- Addressing **reliability warnings**
- Improving **security hotspots**

This aligns with the technical debt user story:
> Reduce SonarQube issues and improve maintainability, reliability, and code quality.

Through different bugs and user stories to handle maintainability issues and code smells.


---

This document provides an **overview of the testing strategy, reports, and analysis** to ensure the **quality and security** of our system throughout development.