# Performance Plan

This document defines performance goals and monitoring strategies for the PlayLocal platform to ensure responsiveness, scalability, and reliability.

## 1. Performance Targets

### Response Time
- **API:** p99 < 200ms (standard), < 500ms (search-heavy)
- **Pages:** Critical pages load < 2s
- **Search:** Full search < 500ms, autocomplete < 100ms

### Throughput & Scale
- **Concurrent Users:** 1000+
- **Peak Load:** Scales horizontally to meet traffic spikes
- **Uploads/Downloads:** Throttled and monitored to prevent degradation

## 2. Availability & Reliability

- **Uptime Target:** 99%
- **RTO:** ≤ 30 minutes
- **RPO:** ≤ 5 minutes
- **Maintenance:** Planned and communicated
- **Resilience:** Redundancy, backups supported by cloud infrastructure

## 3. Resource Utilization

- **CPU:** < 70% normal, < 85% peak
- **Memory:** < 60% sustained usage
- **Database:** Indexed queries, monitored slow queries
- **Storage:** Alerts at 70% (warning), 90% (critical)
- **Cost:** Resource usage tracked to avoid waste

## 4. User Experience Metrics

- **Core Web Vitals:**
  - LCP < 2.5s
  - FID < 100ms
  - CLS < 0.1
- **TTI:** < 3.5s
- **Error Rate:** < 1%
- **Engagement Signals:** Bounce rate and session drop-offs monitored

## 5. Caching & Data Access

- **Caching Layers:** HTTP cache, application cache (e.g., Redis), optional CDN
- **Cache Hit Rate:** > 80%
- **Invalidation:** TTL-based and event-driven
- **Database:** Connection pooling, indexing, and query optimization

## 6. Search Performance

- **Latency:** < 500ms for queries
- **Index Updates:** Near real-time or frequent batch updates
- **Filters & Facets:** Responsive under load
- **Accuracy:** Search relevance monitored via user interaction

## 7. Monitoring & Testing

- **Monitoring:** APM, logs, metrics, uptime checks
- **Alerts:** Latency, error rates, and availability
- **Testing:** Load and stress testing before major releases
- **CI/CD:** Basic performance regression checks
- **Optimization:** Profiling used to identify bottlenecks

## 8. Third-Party Performance

- **Dependencies:** External API latency monitored
- **Failure Handling:** Timeouts, retries, graceful degradation
- **Critical Services:** Auth, payments, notifications tracked separately

## Performance Summary

| Metric | Target |
|------|------|
| API Response (p99) | < 200ms |
| Page Load | < 2s |
| Uptime | 99.9% |
| Concurrent Users | 10,000+ |
| Cache Hit Rate | > 80% |
| Error Rate | < 0.1% |
| Search Latency | < 500ms |
| PostgreSQL Query Time (p99) | < 50ms |
| NoSQL DB Operation Time (p99) | < 100ms |
| Key-Value Store Latency (p99) | < 10ms |

---

## 9. Performance Targets Mapped to Concrete Code Locations

This section ties each performance target from the plan above to the exact file, line, or
configuration key where it is implemented.

### 9.1 Scheduler Interval

| Target                              | File                                                                       | Location                                                                  | Notes                                                                                  |
| ----------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Periodic game lifecycle check (60 s) | `playlocal/backend/src/main/java/com/backend/playlocal/scheduler/GameLifecycleScheduler.java` | Line 19 - `@Scheduled(fixedDelayString = "${game.lifecycle.update-interval-ms:60000}")` | Interval is externally configurable via `game.lifecycle.update-interval-ms` in `application.yml`. Default is 60 000 ms. |

### 9.2 Database Indexes

All indexes are applied automatically by Flyway at startup. The migration files are in
`playlocal/backend/src/main/resources/db/migration/`.

| Index Name                     | Migration File                                | Columns                                          | Target Query / Goal                                                              |
| ------------------------------ | --------------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------------- |
| `idx_location_coords`          | `V4__create_game_tables.sql`                  | `location(latitude, longitude)`                  | Supports geospatial filtering in `findNearbyGameIdsWithFilters`                  |
| `idx_location_city`            | `V4__create_game_tables.sql`                  | `location(city)`                                 | Supports city-based location lookups                                             |
| `idx_game_status`              | `V4__create_game_tables.sql`                  | `game(status)`                                   | Supports status-based filtering on the game table                                |
| `idx_game_start_time`          | `V4__create_game_tables.sql`                  | `game(start_time)`                               | Supports time-based filtering and ordering for upcoming games                    |
| `idx_game_status_start_time`   | `V19__add_game_query_composite_indexes.sql`   | `game(status, start_time)`                       | Composite index added for hot discovery/status-update queries that always filter by both status and start time |
| `idx_game_status_end_time`     | `V19__add_game_query_composite_indexes.sql`   | `game(status, end_time)` with `WHERE end_time IS NOT NULL` | Composite partial index added for the scheduler completion query                 |
| `idx_game_sport`               | `V4__create_game_tables.sql`                  | `game(sport_id)`                                 | Supports sport filter joins in game discovery                                    |
| `idx_game_location`            | `V4__create_game_tables.sql`                  | `game(location_id)`                              | Supports location joins in game detail fetch                                     |
| `ux_user_email_active`         | `V2__create_user_tables.sql`                  | `"user"(LOWER(email)) WHERE deleted_at IS NULL` | Partial unique index for login email lookup with soft deletes                    |
| `idx_user_status`              | `V2__create_user_tables.sql`                  | `"user"(status) WHERE deleted_at IS NULL`       | Supports active-user filters                                                     |
| `idx_user_reliability`         | `V2__create_user_tables.sql`                  | `"user"(reliability_score) WHERE deleted_at IS NULL` | Supports reliability-based participation rules                                   |
| `idx_chat_message_room_created` | `V11__create_chat_tables.sql`                 | `chat_message(room_id, created_at)`              | Supports ordered chat message retrieval                                          |
| `idx_report_status`            | `V6__create_moderation_tables.sql`            | `report(status)`                                 | Supports moderation queue filtering                                              |

### 9.3 Query Structure

| Query Method                   | File                  | What It Does                                                        | Backing Indexes                               |
| ----------------------------- | --------------------- | ------------------------------------------------------------------- | --------------------------------------------- |
| `findUpcomingGamesWithFilters` | `GameRepository.java` | Filters scheduled future games and orders by `startTime`            | `idx_game_status_start_time`, `idx_game_sport` |
| `findNearbyGameIdsWithFilters` | `GameRepository.java` | Performs native geospatial search and orders by distance then `start_time` | `idx_location_coords`, `idx_game_status_start_time` |
| `findGamesNeedingStatusUpdate` | `GameRepository.java` | Finds scheduled games whose start time has passed                   | `idx_game_status_start_time`                  |
| `findGamesToComplete`          | `GameRepository.java` | Finds scheduled or in-progress games whose end time has passed      | `idx_game_status_end_time`                    |
| `findByIdWithLock`             | `GameRepository.java` | Locks a game row during join to prevent overbooking race conditions | Primary key lookup                            |

### 9.4 Service Call Frequency / Rate Limiting

Rate limits are configured in `playlocal/backend/src/main/resources/application.yml`.

| Limit                  | Config Key                                               | Value                  | Purpose                         |
| ---------------------- | -------------------------------------------------------- | ---------------------- | ------------------------------- |
| General API rate limit | `rate-limit.general.requests-per-minute`                 | 60 req / min per client | Protects backend from load spikes |
| Login rate limit       | `rate-limit.login.max-attempts` and `rate-limit.login.window-minutes` | 5 attempts per 15 min  | Prevents brute-force attempts   |
| Report rate limit      | `rate-limit.report.max-per-hour`                         | 10 reports / hour      | Prevents report spam            |

### 9.5 Caching

| Layer                       | Status              | Notes                                                            |
| --------------------------- | ------------------- | ---------------------------------------------------------------- |
| HTTP response cache         | Potential           | Could be added at the reverse-proxy layer for static assets      |
| Application-level cache (Redis) | Not yet implemented | No `@Cacheable` or `RedisTemplate` usage currently exists in the codebase |
| CDN                         | Not yet implemented | Still optional future work                                       |

### 9.6 Performance Validation Artifact
Lightweight artifact location:

- `performance/api_timing_check.sh`
- `performance/README.md`

This artifact validates:

- `POST /api/v1/auth/login` (authentication timing)
- `GET /api/v1/games?lat=...&lon=...&radiusKm=...` (geospatial discovery timing)
- `POST /api/v1/games/{id}/join` (join path timing, backed by `findByIdWithLock` / pessimistic lock)

Run command:

```bash
./performance/api_timing_check.sh
```

Live execution evidence (local Docker stack, 5 iterations):

| Endpoint | Samples | Avg (ms) | P95 (ms) | Min (ms) | Max (ms) | Target | Result |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `POST /auth/login` | 5 | 107.31 | 266.07 | 64.16 | 266.07 | <= 200 | WARN |
| `GET /games` | 5 | 42.03 | 110.19 | 23.15 | 110.19 | <= 500 | PASS |
| `POST /games/{id}/join` | 5 | 14.54 | 30.43 | 8.72 | 30.43 | <= 200 | PASS |

Observed join outcomes during the run:

- First iteration: successful join (`CONFIRMED`)
- Later iterations: idempotent "Already joined this game" responses for the same user/game pair

### 9.7 Reviewer Verification Steps (Acceptance Tests)

1. Open this performance document and confirm targets are tied to concrete implementation points in sections 9.1, 9.2, 9.3, and 9.4.

2. Verify the performance artifact exists at [performance/api_timing_check.sh](../performance/api_timing_check.sh) and [performance/README.md](../performance/README.md).

3. Confirm section 9.6 explains what the artifact validates for login latency (`POST /api/v1/auth/login`), geospatial discovery latency (`GET /api/v1/games` with coordinates), and join-path latency (`POST /api/v1/games/{id}/join`).

4. Run the artifact using:

```bash
./performance/api_timing_check.sh
```

5. Confirm the script output includes endpoint timing metrics (avg and p95) and join outcomes, demonstrating measurable and repeatable validation.

