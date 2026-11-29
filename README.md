# Library API

Ruby on Rails 8 API-only application for a library recruitment task. The repository contains the running stack, library catalog, reader registry, borrowing history, and durable return reminders.

## Start

```bash
docker compose up --build
```

Compose waits for PostgreSQL, prepares the application and queue databases, then starts the API and Solid Queue worker. No manual migration step is needed. The API is at <http://localhost:3000>, the OpenAPI UI at <http://localhost:3000/api-docs>, and the generated specification at <http://localhost:3000/api-docs/v1/swagger.yaml>.

If port 3000 is occupied, use `APP_PORT=3001 docker compose up --build` and replace `3000` with `3001` in the examples. PostgreSQL is also available to local tests at `127.0.0.1:5433` (`DB_PORT` changes this port). The queue database and application database live in PostgreSQL's named `postgres_data` volume. `docker compose down` and rebuilding images preserve data. `docker compose down --volumes` removes it intentionally.

Run `bin/compose-smoke` to verify this behavior in a separately named Compose project. It creates a reader, a book, and a borrowing; persists an enqueued reminder while the worker is stopped; recreates the worker and application containers; then confirms the reminder, borrowing history, API, and OpenAPI document remain available. The script removes only its own project and volume on exit. Set `SMOKE_APP_PORT` if port 3005 is occupied.

## Example requests

The current HTTP surface exposes a health endpoint, API documentation, books, and readers:

```bash
curl -i http://localhost:3000/up
curl -i http://localhost:3000/api-docs/v1/swagger.yaml
curl -X POST http://localhost:3000/books \
  -H 'Content-Type: application/json' \
  -d '{"book":{"serial_number":123456,"title":"Dune","author":"Frank Herbert"}}'
curl -X POST http://localhost:3000/readers \
  -H 'Content-Type: application/json' \
  -d '{"reader":{"library_card_number":654321,"full_name":"Ada Lovelace","email":"ada@example.com"}}'
curl 'http://localhost:3000/books?page=1&per_page=20'
curl http://localhost:3000/books/123456
curl -X POST http://localhost:3000/books/123456/borrowings \
  -H 'Content-Type: application/json' \
  -d '{"borrowing":{"library_card_number":654321}}'
curl -X POST http://localhost:3000/books/123456/returns
curl -X DELETE -i http://localhost:3000/books/123456
curl http://localhost:3000/readers/654321
docker compose exec web ./bin/rails runner 'pp BorrowingReminder.order(:created_at).pluck(:kind, :payload)'
```

`GET /up` returns HTTP 200 when Rails starts successfully. `POST /books` and `POST /readers` return `201`; `GET /books` returns only non-archived books and paginates with `page` and `per_page` (default 20, maximum 100). `GET /books/:serial_number` returns the borrowing history from newest to oldest. `POST /books/:serial_number/borrowings` creates a 30-day borrowing, schedules reminders for three days before and on the due date, and `POST /books/:serial_number/returns` closes the active borrowing. The worker rechecks the borrowing before generating a reminder; the generated Action Mailer payload is logged and saved in `borrowing_reminders`. `DELETE /books/:serial_number` archives an available book with `204`; it returns `409` for a borrowed book. Successful responses use `application/json`. Errors use RFC 9457 `application/problem+json` with `type`, `title`, `status`, `detail`, and field-level `errors` where applicable.

## Tests and quality gate

With Ruby 3.4.13, the project bundle, and the Compose database running, run:

```bash
bundle install
docker compose up -d db
bin/quality
```

The pre-commit gate runs RuboCop with autocorrection, Reek, test database preparation, and RSpec with 100% line and branch coverage for `app/`. The pre-push hook then runs Mutant against the domain methods and requires every generated mutation to be killed. Reek excludes Rails migration DSL files and framework callback classes; application and test code remain checked.

To run the gate inside Docker against a separate test database:

```bash
docker compose run --rm -e RAILS_ENV=test -e DATABASE_URL=postgresql://library:library@db:5432/momentum_task_test web bin/quality
```

If `POSTGRES_PASSWORD` is set, substitute its value for `library` in those test URLs.

The checked-in OpenAPI 3.1 contract is generated from executable Rswag request specs. Regenerate and verify it after changing an endpoint:

```bash
bash bin/openapi-quality
```

## Production deployment

Pushing to `main` deploys after the `scan_ruby`, `lint`, and `test` jobs finish successfully. GitHub Actions uploads the immutable commit release to `maciej-ciemborowicz.eu`, builds a Podman image there, and restarts the application and Solid Queue worker through systemd. PostgreSQL data is stored outside releases at `/var/lib/library-api/postgres`, so image and release rebuilds do not remove it.

The API is available at <https://maciej-ciemborowicz.eu/library/api> and the interactive OpenAPI documentation at <https://maciej-ciemborowicz.eu/library/api-docs>. This is a public demonstration environment containing fictional data only; authentication is intentionally outside the recruitment-task scope. The deployment needs the `DEPLOY_SSH_PRIVATE_KEY` repository secret. The corresponding public key must allow the `ciembor` account to connect to `maciej-ciemborowicz.eu`. The server keeps its production environment in `/etc/library-api/application.env`; create it once from `deploy/env/production.env.example`, replacing `DB_PASSWORD` with a long random value. This file is never uploaded from GitHub.

## Architecture diagrams

`rails-erd` with `ruby-graphviz` generates the entity relationship diagram in UML notation from Active Record associations and `yard` generates the UML class diagram from Ruby source. The ERD labels each end of a relationship with its cardinality, for example `1`, `0..1`, and `0..*`. Both are development-only dependencies. Install Graphviz first (`brew install graphviz` on macOS or `apt-get install graphviz` on Debian/Ubuntu). Start the Compose database, then generate both SVG files against the test database:

```bash
bundle install
docker compose up -d db
RAILS_ENV=test DATABASE_URL=postgresql://library:library@127.0.0.1:5433/momentum_task_test \
  bin/diagrams
```

The command writes `docs/diagrams/erd.svg` and `docs/diagrams/classes.svg`. Pass a destination directory as its only argument when a different location is needed. Commit refreshed diagrams whenever model associations or the application class structure changes.

### Entity relationship diagram

![Entity relationship diagram](docs/diagrams/erd.svg)

### Class diagram

![Class diagram](docs/diagrams/classes.svg)

## HTTP contract

| Endpoint | Success | Error responses |
| --- | --- | --- |
| `POST /books` | `201` with a book | `400`, `422` |
| `GET /books` | `200` with paginated books | `400` |
| `GET /books/:serial_number` | `200` with full borrowing history | `404` |
| `DELETE /books/:serial_number` | `204` | `404`, `409` |
| `POST /readers` | `201` with a reader | `400`, `422` |
| `GET /readers/:library_card_number` | `200` with a reader | `404` |
| `POST /books/:serial_number/borrowings` | `201` with borrowing timestamps | `400`, `404`, `409` |
| `POST /books/:serial_number/returns` | `200` with the return timestamp | `404`, `409` |

Every JSON success response has a top-level `data` object. Error responses follow RFC 9457 and use `application/problem+json`; for example:

```json
{
  "type": "about:blank",
  "title": "Validation failed",
  "status": 422,
  "detail": "The submitted data is invalid.",
  "errors": { "title": ["can't be blank"] }
}
```

## Quality Gate

### 1. Pre-commit

- **RuboCop (`rubocop -a`)** — used for linting. The `-a` flag automatically fixes code style issues, saving both tokens and time.
- **Reek** — I always include it in my own projects, as it significantly improves the quality of agent-generated code. It sometimes leads to overengineering, but in the long run, I prefer overengineered code to underengineered code.
- **RSpec with SimpleCov and a 100% coverage requirement** — while this does not guarantee test quality or comprehensive coverage of all possible scenarios, it encourages the agent to think more carefully about what it is doing.

### 2. Pre-push

- **Mutant** — performs mutation testing to further ensure that tests are meaningful and properly cover the code. Mutation testing is limited to critical domain logic as a compromise, since it is time-consuming. This could be optimized further, as running mutation tests on every push is not always necessary.

### 3. CI (GitHub Actions)

- **Security** — Brakeman performs static security analysis of the application code, while Bundler Audit checks dependencies for known vulnerabilities.
- **Linting, tests, test coverage, and mutation testing** — all checks are performed again in CI.
- `openapi-quality` — validates the OpenAPI specification and ensures that `swagger/v1/swagger.yaml` is up to date.
- `compose_smoke` — verifies that the container works correctly, including basic integration tests, volume persistence, and the API documentation.

## Design Decisions

1. **Soft delete (archiving) instead of physically deleting books.** This allows us to retain and access historical borrowing records. The endpoint uses the HTTP `DELETE` method even though the book is not physically removed.

2. **Dynamically calculated borrowing status instead of a separate column in the `books` table.** This avoids duplicating state by creating a `Borrowing` record and updating the book's status separately. It also eliminates the need for two database changes within a transaction.

3. **SQL `CHECK` constraints in addition to model validations.** Rails provides readable API errors, while database-level constraints offer an additional layer of protection against invalid data.

4. **`BorrowBook`, `ReturnBook`, and `ArchiveBook` services.** These follow the Single Responsibility Principle and make testing easier.

5. **Transactions and locking on the `Book` record when borrowing, returning, or archiving a book.** Two concurrent requests could otherwise read the same `available` state. Locking prevents conflicting operations, and an HTTP `409 Conflict` response is returned when a conflict occurs.

6. **30 days = 720 hours.** The task did not explicitly specify whether this meant 30 full calendar days or 720 hours, so I assumed the latter.

7. **Solid Queue.** A natural choice for an MVP of this size using Rails 8. If traffic increases in the future, it can be migrated to Redis and Sidekiq.

8. **`BorrowingReminderSchedule`.** A borrowing record may be successfully persisted while the attempt to enqueue a job fails. Persisting the reminder schedule within the same transaction preserves the information that the reminder still needs to be enqueued.

9. **Persisting the reminder payload in the database.** This allows us to inspect which reminders were created. The task does not send real email, so the payload is evidence of the prepared reminder rather than proof of delivery.

10. **RFC 9457-compliant errors.** The API client always receives a consistent error structure. This makes it easier to build a frontend or another API client, as `404`, `409`, and `422` responses contain predictable fields rather than varying Rails exceptions depending on the endpoint.

11. **Swagger and OpenAPI.** Manually maintained documentation often drifts out of sync with the actual code. In this approach, tests describe actual requests and responses, and the YAML specification is generated from them. Any endpoint change that is not reflected in the API contract causes the quality gate to fail.
