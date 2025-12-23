# Naming Conventions
## General Principles
**Status**: Language-specific conventions to be finalized after technology stack selection
### Universal Conventions (Language Agnostic)
- **File Names**: Use lowercase with hyphens (kebab-case) for multi-word files
  - Example: `sport-event.py`, `user-location-config.yaml`
- **Directory Names**: Use lowercase with underscores for modules, hyphens for documentation
  - Example: `event_managers/`, `user_auth/`, `geolocation-service/`
- **Git Branch Names**: Use descriptive names with category prefixes
  - Feature: `feature/event-matching-algorithm`
  - Bug Fix: `bugfix/location-accuracy-improvement`
  - Documentation: `docs/wiki-completion`
### Database Conventions
- **Table Names**: Use snake_case, plural nouns
  - Example: `sports_events`, `user_profiles`, `event_participants`, `user_locations`
- **Column Names**: Use snake_case, descriptive names
  - Example: `event_id`, `user_id`, `event_date`, `location_latitude`, `location_longitude`, `sport_type`, `participant_count`
- **Foreign Keys**: Use `[table_name]_id` format
  - Example: `user_id`, `event_id`, `sport_id`
### API Conventions
- **Endpoint Names**: Use RESTful conventions with kebab-case
  - Example: `/api/v1/sports-events`, `/api/v1/users/{id}/events`, `/api/v1/events/nearby`
- **Response Fields**: Use camelCase for JSON responses
  - Example: `eventId`, `userId`, `eventDate`, `locationLatitude`, `sportType`
### Environment Variables
- Use UPPERCASE with underscores
- Group related variables with common prefixes
  - Example: `GCP_PROJECT_ID`, `DATABASE_URL`, `GEOLOCATION_API_KEY`, `JWT_SECRET`
## Language-Specific Conventions
**Placeholder**: Will be updated once programming language is selected
### If Python is Selected
- Follow [PEP 8 Style Guide](https://peps.python.org/pep-0008/)
- Class names: PascalCase (`SportEvent`, `UserProfile`, `EventMatcher`)
- Function/method names: snake_case (`get_nearby_events`, `calculate_event_reliability`, `validate_user_location`)
- Constants: UPPER_SNAKE_CASE (`MAX_EVENT_RADIUS_KM`, `DEFAULT_TIMEOUT`, `MIN_PARTICIPANTS_FOR_EVENT`)
### If Java is Selected
- Follow [Oracle Java Code Conventions](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html)
- Class names: PascalCase (`SportEvent`, `UserProfile`, `EventMatcher`)
- Method names: camelCase (`getNearbyEvents`, `calculateEventReliability`, `validateUserLocation`)
- Constants: UPPER_SNAKE_CASE (`MAX_EVENT_RADIUS_KM`, `DEFAULT_TIMEOUT`, `MIN_PARTICIPANTS_FOR_EVENT`)
### If Node.js/TypeScript is Selected
- Follow [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)
- Interface names: PascalCase with 'I' prefix (`ISportEvent`, `IUserProfile`, `IEventMatcher`)
- Function names: camelCase (`getNearbyEvents`, `calculateEventReliability`, `validateUserLocation`)
- Constants: UPPER_SNAKE_CASE (`MAX_EVENT_RADIUS_KM`, `DEFAULT_TIMEOUT`, `MIN_PARTICIPANTS_FOR_EVENT`)
## Docker and Infrastructure
- **Container Names**: Use project prefix with descriptive names
  - Example: `playlocal-api`, `playlocal-event-service`, `playlocal-geolocation-service`
- **Docker Images**: Use semantic versioning tags
  - Example: `playlocal/api:1.0.0`, `playlocal/event-service:latest`
- **GCP Resources**: Use consistent prefixes and descriptive names
  - Example: `playlocal-prod-db`, `playlocal-dev-storage`, `playlocal-prod-firestore`
