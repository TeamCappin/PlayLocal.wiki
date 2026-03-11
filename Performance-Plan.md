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

| Target | File | Location | Notes |
|---|---|---|---|
| Periodic game lifecycle check (60 s) | `playlocal/backend/src/main/java/com/backend/playlocal/scheduler/GameLifecycleScheduler.java` | Line 21 — `@Scheduled(fixedDelayString = "${game.lifecycle.update-interval-ms:60000}")` | Interval is externally configurable via `game.lifecycle.update-interval-ms` in `application.yml` (line 36). Default is 60 000 ms. |

### 9.2 Database Indexes

All indexes are applied automatically by [Flyway](https://flywaydb.org/) at startup. The migration files are in
`playlocal/backend/src/main/resources/db/migration/`.

| Index Name | Migration File | Columns | Target Query / Goal |
|---|---|---|---|
| `idx_location_coords` | `V4__create_game_tables.sql` L26 | `location(latitude, longitude)` | Speeds up the Haversine geospatial bounding-box scan in `findNearbyGameIdsWithFilters` |
| `idx_location_city` | `V4__create_game_tables.sql` L27 | `location(city)` | Supports city-based location lookups |
| `idx_game_status` | `V4__create_game_tables.sql` L112 | `game(status)` | Supports all `WHERE status = 'SCHEDULED'` filters in game discovery and lifecycle queries |
| `idx_game_start_time` | `V4__create_game_tables.sql` L113 | `game(start_time)` | Supports `ORDER BY start_time ASC` and `start_time > :now` predicates in game list queries |
| `idx_game_sport` | `V4__create_game_tables.sql` L114 | `game(sport_id)` | Supports sport filter joins in game discovery |
| `idx_game_location` | `V4__create_game_tables.sql` L115 | `game(location_id)` | Supports location join in game detail fetch |
| `ux_user_email_active` | `V2__create_user_tables.sql` L40 | `"user"(LOWER(email)) WHERE deleted_at IS NULL` | Partial unique index — fast email lookup at login; soft-delete aware |
| `idx_user_status` | `V2__create_user_tables.sql` L115 | `"user"(status) WHERE deleted_at IS NULL` | Supports active-user filters |
| `idx_user_reliability` | `V2__create_user_tables.sql` L116 | `"user"(reliability_score) WHERE deleted_at IS NULL` | Supports `min_reliability_required` filter on game join |
| `idx_chat_message_room_created` | `V11__create_chat_tables.sql` L18–19 | `chat_message(room_id, created_at)` | Fast paginated message fetch sorted by timestamp (supports p99 < 200 ms chat load) |
| `idx_report_status` | `V6__create_moderation_tables.sql` L41 | `report(status)` | Supports moderation queue filtering |

### 9.3 Query Structure

| Query Method | File | Lines | What It Does | Backing Indexes |
|---|---|---|---|---|
| `findUpcomingGamesWithFilters` | `GameRepository.java` | L45–57 | JPQL — filters `status = 'SCHEDULED'`, `startTime > :now`, optional sport/skill/type/intensity | `idx_game_status`, `idx_game_start_time`, `idx_game_sport` |
| `findNearbyGameIdsWithFilters` | `GameRepository.java` | L72–89 | Native SQL — Haversine formula for radius search, returns IDs ordered by distance then time | `idx_location_coords`, `idx_game_status`, `idx_game_start_time` |
| `findGamesToComplete` | `GameRepository.java` | L130–131 | JPQL — selects `SCHEDULED`/`IN_PROGRESS` games where `endTime <= :now` for lifecycle scheduler | `idx_game_status`, `idx_game_start_time` |
| `findByIdWithLock` | `GameRepository.java` | L27–30 | `SELECT FOR UPDATE` (`PESSIMISTIC_WRITE`) — prevents overbooking race condition on join | Primary key lookup |

### 9.4 Service Call Frequency / Rate Limiting

Rate limits are configured in `playlocal/backend/src/main/resources/application.yml` and enforced at the filter layer.

| Limit | Config Key | File & Line | Value | Purpose |
|---|---|---|---|---|
| General API rate limit | `rate-limit.general.requests-per-minute` | `application.yml` L51 | 60 req / min per client | Protects backend from load spikes |
| Login rate limit | `rate-limit.login.max-attempts` / `rate-limit.login.window-minutes` | `application.yml` L45–47 | 5 attempts per 15 min | Prevents brute-force; reduces auth service frequency |
| Report rate limit | `rate-limit.report.max-per-hour` | `application.yml` L48–49 | 10 reports / hour | Prevents report spam |

### 9.5 Caching

| Layer | Status | Notes |
|---|---|---|
| HTTP response cache | Potential — not explicitly configured | A reverse proxy (nginx/Cloud Run) could add `Cache-Control` headers for static assets |
| Application-level cache (Redis) | **Not yet implemented** | Section 5 of this plan lists Redis as a target. No `@Cacheable` or `RedisTemplate` usage exists in the codebase as of this writing. This is documented as future work. |
| CDN | Not yet implemented | Listed as optional in Section 5 |

### 9.6 Performance Validation Artifact

A lightweight load test script is located in `testing/performance/`. See the
[README in that directory](../testing/performance/README.md) for instructions on how to run it.

The artifact validates:
- `POST /api/auth/login` — authentication latency
- `GET /api/games` — game discovery endpoint (exercises `findNearbyGameIdsWithFilters` + `findUpcomingGamesWithFilters`)
- `POST /api/games/{id}/participants` — join game (exercises `findByIdWithLock` / `SELECT FOR UPDATE`)

Expected thresholds: p95 < 500 ms for game discovery, p99 < 200 ms for all other endpoints.
