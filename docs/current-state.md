# Current State: Payments Service

## Local Runtime

- Technology: Java 17, Spring Boot, Maven.
- Development HTTP port: `9069`.
- Development database: PostgreSQL, exposed locally on `9269` and reachable in
  Docker as `payments-db:5432`.
- Build command:

  ```bash
  docker build --no-cache -f Dockerfile.dev -t selena-payments-service:latest .
  ```

- The development container expects the shared Docker network
  `selena-dev_app_network` and a local `.env` file based on `.env.example`.
- The entrypoint waits for PostgreSQL, creates the service role/database when
  needed, validates Liquibase, applies migrations, and starts Spring Boot.

## Health and Observability

- Actuator exposes `/actuator/health`, `/actuator/info`, and
  `/actuator/prometheus`.
- Spring Boot readiness and liveness probes are enabled at
  `/actuator/health/readiness` and `/actuator/health/liveness`.
- A correlation ID filter and structured log pattern are present.

## Database and Migrations

- The service owns a PostgreSQL database.
- Liquibase changelog: `src/main/resources/db/changelog/db.changelog.yaml`.
- Existing tables: `payments` and `payment_outbox_events`.
- The payments table includes idempotency uniqueness for
  `(user_id, idempotency_key)` and indexes for booking, user, status, and
  creation time.

## Existing HTTP API

- `POST /api/payments`
- `GET /api/payments?bookingId=` with pagination and sorting
- `GET /api/payments/{id}`
- `POST /api/payments/{id}/confirm`
- `POST /api/payments/{id}/cancel`
- `POST /api/payments/{id}/refund`

## Tests

- `PaymentServiceTest`.
- `PaymentControllerTest`.
- `StubPaymentProviderTest`.
- `PaymentOwnershipGuardTest`.
- Standard commands: `mvn test` and `mvn verify`.

## Known MVP Gaps

- The request flow still contains temporary ownership/authentication behavior,
  although authorization is out of the dev MVP scope.
- Payment amount and currency must be obtained from bookings-service instead of
  trusting a client request.
- The provider stub needs deterministic test-token behavior and deterministic
  provider transaction identifiers.
- Payment state changes currently include direct booking updates; the outbox
  must become the sole reliable delivery mechanism.
- The outbox publisher persists events, but a retrying delivery worker is still
  required.
- Payment events require an idempotent receiver in bookings-service.
- No Kubernetes manifests exist in this service repository.

## Working Tree

The repository worktree was clean when this document was created.
