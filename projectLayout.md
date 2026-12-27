Project Specification: Flash-Sale Seat / Ticket Reservation API
Tech Stack: Java 21+, Spring Boot 3.x, PostgreSQL, Redis, Docker Compose, Flyway (or Liquibase), JUnit 5 + Testcontainers.

1. System Architecture & Infrastructure
   Single-Command Environment: Set up a docker-compose.yml that spins up the Spring Boot application, PostgreSQL, and Redis together with proper healthchecks and environment variable configuration (SPRING_DATASOURCE_URL, SPRING_DATA_REDIS_HOST, etc.).done
   Database Migrations: Manage all schema changes with Flyway or Liquibase rather than relying on spring.jpa.hibernate.ddl-auto=update.
   Clean Layering: Keep controllers thin (request validation, HTTP mapping, status codes), place transaction boundaries and locking inside @Service classes, and separate persistence entities from API request/response DTOs.
2. Data Model & State Machine
   Core Tables
   events (or ticket_tiers): Tracks total capacity, current available inventory, event metadata, and a version column if using optimistic locking.
   reservations: Tracks id (UUID), event_id, user_id, quantity, status, expires_at, created_at, and updated_at.
   idempotency_records: Stores idempotency_key, request_hash, response_status, response_body, and created_at so duplicate requests return consistent responses.
   Reservation Lifecycle
   Enforce strict state transitions in the domain/service layer:

HELD: Created when a user reserves seats. Inventory is decremented immediately, and expires_at is set (e.g., now + 5 minutes).
CONFIRMED: Transitioned from HELD when checkout succeeds before expires_at. Once confirmed, the reservation cannot expire or be re-confirmed.
CANCELLED: Transitioned from HELD if the user explicitly cancels before expiration. Available inventory is incremented back.
EXPIRED: Transitioned from HELD once expires_at passes without confirmation. Available inventory is incremented back.
Illegal Transitions: Attempting to confirm an EXPIRED or CANCELLED hold, or cancel an already CONFIRMED booking, must fail cleanly with a 409 Conflict (or 422 Unprocessable Entity) and a structured error payload (ProblemDetail / RFC 7807).
3. API Endpoints & Expected Behavior
Method & Path
Expected Behavior & Edge Cases
GET /api/events
Lists events with current available ticket counts. Optionally cache hot event read counts in Redis with a short TTL or invalidate on inventory change.
GET /api/events/{id}
Returns event details and remaining capacity (404 if not found).
POST /api/reservations
Requires an Idempotency-Key header. Validates requested quantity (e.g., 1–10 seats), checks available inventory under concurrency control, decrements stock, creates a HELD reservation with an expiration timestamp, and returns 201 Created. Returns 409 Conflict if insufficient inventory remains.
POST /api/reservations/{id}/confirm
Validates that the reservation is still in HELD status and now < expires_at. Marks it CONFIRMED and returns 200 OK. If expired or already finalized, returns 409 Conflict.
DELETE /api/reservations/{id}
Releases a HELD reservation early, marks it CANCELLED, and atomically restores the held quantity back to the event's available inventory.
GET /api/users/{userId}/reservations
Returns a user's active holds, confirmed bookings, and expired/cancelled history.

4. Concurrency Control (Preventing Overselling)
   Your mentee must pick a primary concurrency strategy, implement it inside a @Transactional boundary, and be able to explain why it works and where its bottlenecks are:

Option A — Pessimistic Locking (SELECT ... FOR UPDATE): Lock the events row during reservation creation so concurrent transactions serialize on that event's inventory row. Watch out for lock timeouts and consistent lock ordering to avoid deadlocks.
Option B — Optimistic Locking (@Version): Read the event row, decrement availability, and let JPA throw OptimisticLockingFailureException if another transaction committed first. Implement bounded retries (e.g., 3–5 attempts with slight jitter) before returning 409 Conflict or 503.
Option C — Atomic Conditional Update: Execute a single SQL statement (UPDATE events SET available_seats = available_seats - :qty WHERE id = :eventId AND available_seats >= :qty) and check the affected row count (0 means sold out).
5. Idempotency Implementation
Network timeouts during checkout or reservation creation cause clients to retry requests. The API must handle this safely:

Require an Idempotency-Key header on POST /reservations (return 400 Bad Request if missing).
Hash the incoming request body (eventId, userId, quantity).
First request with a key: Execute the reservation transaction and persist the key, request hash, HTTP status, and serialized JSON response.
Retry with the same key and same payload: Short-circuit before touching inventory and return the exact stored status code and response body.
Retry with the same key but different payload: Reject immediately with 409 Conflict or 422 Unprocessable Entity to prevent key misuse.
Concurrent identical requests: Ensure two simultaneous requests carrying the exact same Idempotency-Key don't race past the lookup check (use a unique constraint in Postgres or a short-lived Redis SET NX lock per key).
6. Hold Expiration & Inventory Recovery
Holds must release seats reliably even if Redis restarts or drops a keyspace notification:

Source of Truth in PostgreSQL: Never rely solely on Redis key expiration events to restore database inventory, as Redis Pub/Sub events are fire-and-forget and can be missed during restarts.
Scheduled Expiration Sweep: Run a Spring @Scheduled worker (e.g., every 5–10 seconds) that queries SELECT * FROM reservations WHERE status = 'HELD' AND expires_at <= NOW() LIMIT 100 FOR UPDATE SKIP LOCKED, marks those rows EXPIRED, and atomically adds their quantities back to events.available_seats. (SKIP LOCKED ensures multiple app instances can run the sweep safely without stepping on each other.)
Redis Role: Use Redis for fast read-through caching of event inventory counts, distributed idempotency locks (SET NX), or rate-limiting hot flash-sale endpoints.
7. Testing & Verification Standards
To consider the project complete, your mentee should write automated tests using Testcontainers (spinning up real PostgreSQL and Redis instances in tests):
Concurrency Stress Test: Spawn 50–100 concurrent threads (ExecutorService + CountDownLatch) all trying to reserve 1 seat on an event with only 10 seats available. Assert that exactly 10 succeed, the rest fail cleanly with 409, and final available_seats == 0 (never negative).
Idempotency Test: Fire the same POST /reservations request 5 times concurrently and sequentially with the same Idempotency-Key. Assert only 1 reservation row is created, inventory is only decremented once, and all 5 calls receive the same reservation ID.
Expiration & Race-to-Confirm Test: Create a hold with a short TTL (e.g., 2 seconds), let it expire, run/wait for the sweep, and assert that available_seats returns to its original count and a subsequent POST /confirm is rejected.
8. Documentation & Code Review Deliverables
README.md: Clear instructions to boot the stack (docker compose up), run tests (./mvnw test or ./gradlew test), and sample curl commands walking through the full lifecycle (create hold → retry with same idempotency key → confirm → test expiration).
Architecture Notes (1 page in README): Explain which locking mechanism was chosen and why, how the expiration sweep avoids double-restoring seats, and what would need to change to scale the API to 10,000 requests/second.

