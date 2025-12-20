# Naming Conventions

## General Principles

**Status**: Language-specific conventions to be finalized after technology stack selection

### Universal Conventions (Language Agnostic)

- **File Names**: Use lowercase with hyphens (kebab-case) for multi-word files
  - Example: `permit-parser.py`, `deployment-config.yaml`
- **Directory Names**: Use lowercase with underscores for modules, hyphens for documentation
  - Example: `permit_parsers/`, `test-data/`
- **Git Branch Names**: Use descriptive names with category prefixes
  - Feature: `feature/municipality-parser-montreal`
  - Bug Fix: `bugfix/ocr-accuracy-improvement`
  - Documentation: `docs/wiki-completion`

### Database Conventions

- **Table Names**: Use snake_case, plural nouns
  - Example: `building_permits`, `municipality_configs`
- **Column Names**: Use snake_case, descriptive names
  - Example: `permit_id`, `application_date`, `property_address`
- **Foreign Keys**: Use `[table_name]_id` format
  - Example: `municipality_id`, `permit_type_id`

### API Conventions

- **Endpoint Names**: Use RESTful conventions with kebab-case
  - Example: `/api/v1/building-permits`, `/api/v1/municipalities/{id}/permits`
- **Response Fields**: Use camelCase for JSON responses
  - Example: `permitId`, `applicationDate`, `propertyAddress`

### Environment Variables

- Use UPPERCASE with underscores
- Group related variables with common prefixes
  - Example: `PARSER_CONFIG_PATH`, `GCP_PROJECT_ID`, `DATABASE_URL`

## Language-Specific Conventions

**Placeholder**: Will be updated once programming language is selected

### If Python is Selected

- Follow [PEP 8 Style Guide](https://peps.python.org/pep-0008/)
- Class names: PascalCase (`PermitParser`, `MunicipalityConfig`)
- Function/method names: snake_case (`parse_permit_data`, `extract_address`)
- Constants: UPPER_SNAKE_CASE (`MAX_RETRY_ATTEMPTS`, `DEFAULT_TIMEOUT`)

### If Java is Selected

- Follow [Oracle Java Code Conventions](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html)
- Class names: PascalCase (`PermitParser`, `MunicipalityConfig`)
- Method names: camelCase (`parsePermitData`, `extractAddress`)
- Constants: UPPER_SNAKE_CASE (`MAX_RETRY_ATTEMPTS`, `DEFAULT_TIMEOUT`)

### If Node.js/TypeScript is Selected

- Follow [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)
- Interface names: PascalCase with 'I' prefix (`IPermitData`, `IMunicipalityConfig`)
- Function names: camelCase (`parsePermitData`, `extractAddress`)
- Constants: UPPER_SNAKE_CASE (`MAX_RETRY_ATTEMPTS`, `DEFAULT_TIMEOUT`)

## Docker and Infrastructure

- **Container Names**: Use project prefix with descriptive names
  - Example: `permitparser-api`, `permitparser-montreal-parser`
- **Docker Images**: Use semantic versioning tags
  - Example: `permitparser/api:1.0.0`, `permitparser/montreal-parser:latest`
- **GCP Resources**: Use consistent prefixes and descriptive names
  - Example: `permitparser-prod-db`, `permitparser-dev-storage`

## Comprehensive Project Structure

This section provides a detailed overview of the entire project structure, including descriptions for each main directory.

### Detailed Directory Tree

```
.
├── .github/  # Automation and CI/CD workflows
│   └── workflows/  # GitHub Actions workflows for CI, CodeQL, etc.
│       ├── ci.yml
│       ├── codeql.yml
│       ├── dependabot.yml
│       └── release.yml
├── Documentation/  # Project-related documentation
│   ├── Admin/  # Administrative documents
│   ├── Investigations/  # Research on tools and data sources
│   │   └── Third-Party Tools/
│   │       ├── Laval.ca - PILOT/
│   │       └── Screamingfrog_Research.md
│   └── Meeting-Notes/  # Minutes from team and stakeholder meetings
│       ├── Iteration 1/
│       ├── Iteration 2/
│       ├── Iteration 3/
│       └── Iteration 4/
├── PermitParser-Application/  # The core Python backend application
│   ├── infrastructure/  # Terraform code for cloud infrastructure (IaC)
│   │   ├── envs/
│   │   │   ├── dev/
│   │   │   ├── prod/
│   │   │   └── staging/
│   │   └── modules/
│   │       ├── gcs_buckets/
│   │       └── iam/
│   ├── src/  # Application source code
│   │   ├── models/
│   │   │   ├── CloudTask/
│   │   │   ├── Events/
│   │   │   ├── RawDocument/
│   │   │   ├── StructureNode/
│   │   │   ├── StructureRoot/
│   │   │   └── WorkUnit/
│   │   └── services/
│   │       ├── completion_tracker_service/
│   │       ├── decomposition_service/
│   │       ├── parser_service/
│   │       └── scraper_service/
│   └── tests/  # Unit and integration tests for the Python application
│       └── unit/
│           └── scraper/
├── PermitParser.wiki/  # All wiki documentation files
│   └── plantuml/  # PlantUML source files for diagrams
│       ├── img/
│       └── src/
└── Web-Portal/  # The user-facing web application
    ├── backend/  # Backend services supporting the Web-Portal
    │   ├── api/
    │   └── config/
    └── frontend/  # Next.js frontend application
        ├── app/
        │   ├── about/
        │   ├── contact/
        │   ├── login/
        │   ├── projects/
        │   └── signup/
        ├── components/
        │   └── modules/
        ├── context/
        ├── datatmp/
        ├── hooks/
        ├── models/
        ├── public/
        └── services/
```