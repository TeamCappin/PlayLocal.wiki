# QA Testing Plan

**Last updated:** 2026-03-22

This wiki page defines PlayLocal’s testing methodology, tools, and CI/CD quality gates for both backend and frontend, including unit, integration, and end-to-end (E2E) testing. It also defines how we use **CodeCov** and **SonarCloud/SonarQube** to enforce coverage and code quality standards through **GitHub Actions** workflows.

---

## Testing Methodology & User Story Flow

### Labels (can stack)
1. **User story**  
   Issues that represent functional stories.

2. **Acceptance test**  
   Links acceptance criteria to concrete test cases.

3. **QA Review**  
   Indicates the user story is ready for QA and actively under testing. QA creates tasks under the user story for required test work (unit/integration/E2E) and tracks technical debt.

4. **Done**  
   User story completed and validated, with automated tests covering it (unit + required E2E where applicable).

---

## Our Approach

We follow a pragmatic testing strategy focused on:
- **High-value unit tests** for business logic and services
- **Targeted integration tests** for API + DB boundaries
- **Traceable E2E tests** written **per feature / per user story**
- Consistent test naming + traceability back to user stories and acceptance criteria

---

# Testing Strategy

## Backend Testing (Spring Boot)

### Unit Testing
**Scope**
- Service layer logic
- Validators, mappers, utility functions
- Business rules and domain constraints

**Tools**
- **JUnit 5**
- **Mockito**

**Coverage**
- **JaCoCo** coverage generation with **XML reports** (for CI + CodeCov + Sonar)
- Coverage target: **Minimum 80%** for production code

**Test Cases Include**
- Correctness for core workflows
- Edge cases and failure handling
- Authorization/permission checks (where applicable)
- Input validation and domain rules

---

### Integration Testing
**Scope**
- Controller → Service → Repository flows
- Database integration and persistence
- API schema correctness and serialization behavior

**Tools**
- Spring Boot Test (`@SpringBootTest`)
- Optional: Testcontainers or isolated test DB

**Key Areas**
- API response accuracy and status codes
- Transaction behavior and rollback
- Data persistence and retrieval correctness

---

## Frontend Testing (Next.js)

### Unit / Component Testing
**Scope**
- Components (UI + state)
- Hooks and utilities
- Form and validation logic

**Tools**
- **Jest**
- Recommended companion (if used): React Testing Library

**Test Cases Include**
- Rendering states (loading/empty/error/success)
- User interactions (click, input, navigation)
- Conditional rendering and validation rules

---

## End-to-End (E2E) Testing (Selenium)

### Principle: E2E tests are written **per feature / per user story**
For each user story that changes real user flows, we add:
- A **happy-path** Selenium test validating the end-to-end flow
- Optional **high-risk edge cases** only (avoid fragile UI micro-tests)

### Traceability Requirements
Each E2E test must reference:
- **User Story ID** (e.g., `US-7`)
- **Requirement ID** (e.g., `REQ-F-4`, `REQ-N-5`)
- **Risk ID** (e.g., `RISK-2`, `RISK-5`) when the test validates a risk mitigation path
- The acceptance criteria it validates

### Organization Convention
- `e2e/US-7-create-game.spec`
- `e2e/US-9-join-leave-game.spec`

### Artifacts on Failure (CI)
- Screenshots
- Browser logs (if captured)
- Backend logs (if relevant)

---

# Continuous Integration Strategy

## GitHub Actions Pipeline

All automated workflows run through GitHub Actions and integrate with **CodeCov** (coverage visibility) and **SonarCloud/SonarQube** (code quality + technical debt tracking).

### Automated Workflows (Integration with CodeCov and SonarCloud)

#### Code Quality Checks (SonarCloud / SonarQube)
Sonar is used to continuously assess code quality and maintainability:
- Linting and code formatting validation (where configured)
- Security vulnerability scanning / common security hotspots
- Code duplication detection
- Cyclomatic complexity tracking
- Technical debt & issues (maintainability issues and code smells)
- Documentation completeness checks (where enforced)

#### Automated Testing (CodeCov)
CodeCov is used to visualize and enforce coverage trends:
- Unit test execution with coverage reporting
  - Backend: **JaCoCo XML**
  - Frontend: **Jest coverage**
- Integration test suite execution (as applicable)
- Regression testing for existing features/parsers/modules

### Build and Deployment
- Docker image building and testing
- Deployment to staging environment
- Automated smoke tests post-deployment (where applicable)

---

# Code Review Process

## Pull Request Requirements
- All tests must pass before merge (backend + frontend + required E2E)
- Minimum one peer code review required
- Documentation updates must accompany feature changes
- Major architectural changes require additional review discussion in PR (no external stakeholder dependency)

## Review Criteria
- Code follows established naming conventions
- Test coverage meets minimum thresholds
- Changes include appropriate error handling
- Performance impact is documented and acceptable

---

# Branch Protection Rules
- Direct pushes to `main` branch prohibited
- Pull requests require passing CI checks (tests + quality gates)
- Squash merging preferred to maintain clean history
- Automatic deletion of feature branches after merge

---

# Testing Tools and Frameworks

## Backend (Spring Boot)
- Unit Tests: **JUnit 5**
- Mocking: **Mockito**
- Coverage: **JaCoCo (XML reports)**

## Frontend (Next.js)
- Unit/Component Tests: **Jest**
- Coverage: Jest coverage reports (consumed by CodeCov + optionally Sonar)

## E2E
- UI Automation: **Selenium**

## CI / Quality Platforms
- CI Orchestration: **GitHub Actions**
- Coverage Reporting: **CodeCov**
- Code Quality & Technical Debt: **SonarCloud / SonarQube**

---

# Quality Assurance Metrics

## Key Performance Indicators
- **Test Coverage:** Minimum **80%** for production code
- **Build Success Rate:** Target **95%** successful CI builds
- **Deployment Frequency:** Weekly releases to staging
- **Mean Time to Recovery:** Maximum **4 hours** for critical issues

## Data Quality Metrics
- **Parser Accuracy:** Minimum **95%** for structured data fields
- **Error Rate:** Maximum **2%** failed parsing attempts
- **Data Completeness:** Track percentage of successfully extracted fields
- **Consistency:** Cross-validation of data across different sources

---

# Test Data Management

## Sample Data Strategy
- **Real Data Samples:** Anonymized permits for testing accuracy
- **Synthetic Data:** Generated test cases for edge conditions
- **Version Control:** Test data stored in separate repository
- **Privacy Compliance:** All test data sanitized and anonymized

## Test Environment Management
- **Staging Environment:** Mirror of production for integration testing
- **Development Environment:** Local Docker setup for unit testing
- **CI Environment:** Automated testing in isolated containers
- **Data Refresh:** Weekly updates of test datasets

---

## Authors (Team PlayLocal)

Minh Huynh (@vibqetowi)
Omar Elmasaoudi (@Omare04)
Asif Ali Khan (@AsifAliKhan2001)
Melissa Rahman (@mE3lissa)
Younes Bouhaba (@Younesbhb)
Alexander El Ghaoui (@Ghawi25)
David Onwionoko (@d-realblank)
Steven Zrihen (@elshito)
Youssef Yacoub (@Pharo-14)
Hudson Lu (@HudsonLu)
Allaye Dicko (@allaye4)
Adib Akkari (@adssib)
