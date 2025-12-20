# Testing Plan and Continuous Integration

## Testing Methodology & User Story Flow

*Labels can stack each other

- **1. User story – Marks issues that represent a functional story.**
<img width="704" height="68" alt="image" src="https://github.com/user-attachments/assets/f427fcbd-37c5-42fc-bf52-55e131ca7a31" />

- **2. Acceptance test – Links acceptance criteria to concrete test cases.**

- **3. QA Review – Indicates the user story is ready for QA and is actively under testing. The QA tester will create a task under the US for unit testing and address technical debt.**
<img width="694" height="174" alt="image" src="https://github.com/user-attachments/assets/ff257ab0-b64b-4912-a6b7-959ca0e5f8bb" />

- **4. Done – User story completed and validated, with unit tests covering it.**
<img width="685" height="51" alt="image" src="https://github.com/user-attachments/assets/cb328b48-ca2a-418e-92a7-a4a1279b3a90" />


## **Stakeholder's Current Approach**:
- **No TDD**: Stakeholder does not use Test-Driven Development
- **Unit Tests**: pytest for unit testing
- **Integration Tests**: Currently manual
- **Team Decision**: We can decide on additional testing methods

## **Our Approach**:
- Follow stakeholder's pytest-based unit testing
- Add automated integration tests (improvement over their manual tests)
- Use pytest fixtures for test data
- Focus on practical test coverage over strict TDD

## Testing Strategy

### Unit Testing

- **Scope**: Individual parser functions, data transformation logic
- **Language**: Python
- **Coverage Target**: Minimum 80% code coverage
- **Test Cases Include**:
  - Data extraction accuracy for known permit formats
  - Error handling for malformed input data
  - Data transformation and standardization logic
  - Mocking dependencies and Assertions

### Integration Testing

- **Scope**: End-to-end parser workflows, API endpoints
- **Test Environment**: Isolated test instances with sample data
- **Key Areas**:
  - Parser interaction with municipality websites
  - Database integration and data persistence
  - API response accuracy and schema compliance

### System Testing

- **Scope**: Full system workflows across multiple municipalities
- **Test Data**: Curated sample permits from each target municipality
- **Performance Testing**: Response times and resource usage under load
- **Data Quality Validation**: Accuracy of extracted vs. expected data

## Continuous Integration Strategy

### GitHub Actions Pipeline

**Automated Workflows (Integration with CodeCov and SonarCloud)**:

1. **Code Quality Checks (SonarCloud)**
   - Linting and code formatting validation
   - Security vulnerability scanning
   - Code Duplication
   - Cyclomatic Complexity
   - Technical Debt & Issues (maintainability issues and code smells)
   - Documentation completeness checks

2. **Automated Testing (CodeCov)**
   - Unit test execution with coverage reporting
   - Integration test suite execution
   - Regression testing for existing parsers

3. **Build and Deployment**
   - Docker image building and testing
   - Deployment to staging environment
   - Automated smoke tests post-deployment

### Code Review Process

**Pull Request Requirements**:

- All tests must pass before merge
- Minimum one peer code review required
- Stakeholder review required for major architectural changes
- Documentation updates must accompany feature changes

**Review Criteria**:

- Code follows established naming conventions
- Test coverage meets minimum thresholds
- Changes include appropriate error handling
- Performance impact is documented and acceptable

### Branch Protection Rules

- Direct pushes to `main` branch prohibited
- Pull requests require passing CI checks
- Squash merging preferred to maintain clean history
- Automatic deletion of feature branches after merge

## Testing Tools and Frameworks

**Placeholder**: Specific tools will be selected based on programming language choice

### Potential Tool Stack Options

**Python Selected**:

- **Unit Testing**: pytest
- **Coverage**: pytest-cov
- **Integration**: pytest with fixtures
- **Web Testing**: Selenium or Playwright
- **API Testing**: httpx or requests-mock

## Quality Assurance Metrics

### Key Performance Indicators

- **Test Coverage**: Minimum 80% for production code
- **Build Success Rate**: Target 95% successful CI builds
- **Deployment Frequency**: Weekly releases to staging
- **Mean Time to Recovery**: Maximum 4 hours for critical issues

### Data Quality Metrics

- **Parser Accuracy**: Minimum 95% for structured data fields
- **Error Rate**: Maximum 2% failed parsing attempts
- **Data Completeness**: Track percentage of successfully extracted fields
- **Consistency**: Cross-validation of data across different sources

## Test Data Management

### Sample Data Strategy

- **Real Data Samples**: Anonymized permits for testing accuracy
- **Synthetic Data**: Generated test cases for edge conditions
- **Version Control**: Test data stored in separate repository
- **Privacy Compliance**: All test data sanitized and anonymized

### Test Environment Management

- **Staging Environment**: Mirror of production for integration testing
- **Development Environment**: Local Docker setup for unit testing
- **CI Environment**: Automated testing in isolated containers
- **Data Refresh**: Weekly updates of test datasets

