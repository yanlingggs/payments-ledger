# payments-ledger

A double-entry payments ledger service with idempotent transfers and
concurrency-safe balance updates.

Built in Java 21 / Spring Boot / PostgreSQL.

---

## Context for resuming work

> **If you are picking this project up in a new conversation, paste this file
> first.** It contains everything needed to continue without re-explaining.

**Who is building this:** Yan Ling — software engineer, graduated July 2025,
currently at DSTA on an Oracle HCM implementation team with little hands-on
development. This project exists to rebuild and demonstrate production backend
skills for interviews at fintech and payments companies in Singapore.

**Working style — important:**
- **One file at a time.** Build it, explain it, commit it, then move to the next.
  Do not deliver multiple files at once.
- **Assume no prior Spring, JPA, JDBC, Docker, or Maven knowledge.** Explain
  terminology the first time it appears.
- **The goal is explanation, not completion.** Every piece must be something Yan
  can defend in an interview. Working code that can't be explained is a failure.
- Go slowly. Overwhelm is the main risk, not slow progress.

---

## Why this project

Payment systems are a good domain to demonstrate backend judgement because
correctness is visible. Money that moves twice, or disappears between two
accounts, is an obvious bug in a way that a mishandled CRUD update is not. That
makes the hard parts — idempotency, concurrency control, consistency under
partial failure — concrete and explainable.

Three properties the service is built to guarantee:

1. **Money is never created or destroyed.** Every transaction writes balanced
   entries; the ledger sums to zero at all times.
2. **A retried request does not move money twice.** Idempotency keys make
   transfers safe to retry.
3. **History cannot be rewritten.** Ledger entries are append-only, enforced by
   the database. Corrections are made by writing reversals.

---

## Current status

**Phase: Week 1 — environment setup.**

- [x] Repo created and cloned locally
- [x] Maven installed (3.9.16)
- [ ] **← IN PROGRESS:** JDK 21 install (`brew install --cask temurin@21`)
      — machine currently has JDK 11 on PATH and JDK 26 under Maven; both wrong
- [ ] `JAVA_HOME` set so `java -version` and `mvn -v` agree on 21
- [ ] Docker Desktop installed and running
- [ ] Spring Boot skeleton committed, app starts
- [ ] Postgres running via docker compose

No application code has been committed yet. The project is being built up file
by file, deliberately.

---

## Core design decisions

Decisions already made, with the reasoning. These should not be re-litigated
without a reason.

| Decision | Reasoning |
|---|---|
| Money stored as `BIGINT` in minor units | Floats cannot represent 0.10 exactly. Minor-unit digits vary by currency (SGD 2, JPY 0, KWD 3) so the divisor is looked up, never hardcoded to 100. |
| Signed `amount` column, not debit/credit columns | Textbook accounting flips sign by account type, which is confusing at this scale. Signed amounts make the invariant trivially checkable: entries per transaction sum to zero. |
| Balance materialised on `accounts`, entries authoritative | Summing millions of rows per balance check doesn't scale. The cached column is updated in the same transaction; a reconciliation job proves the two agree. |
| `ledger_entries` append-only, enforced by trigger | "No code path updates this" holds only until someone edits a row by hand. A `BEFORE UPDATE OR DELETE` trigger makes the rule hold for any caller. |
| Internal `BIGSERIAL` id + external `UUID` | Sequential ids leak volume and invite enumeration. Clients only ever see the UUID. The integer id is used internally for deterministic lock ordering. |
| Flyway owns the schema, Hibernate set to `validate` | `ddl-auto: update` lets Hibernate silently alter the schema at runtime. `validate` means the app refuses to boot on drift — a loud failure at startup rather than a quiet one later. |
| Testcontainers with real Postgres, not H2 | `SELECT … FOR UPDATE`, row locking, plpgsql triggers and JSONB either don't exist in H2 or behave differently. A suite that passes on H2 and fails in production is worse than none. |

---

## Tech stack

| Layer | Choice |
|---|---|
| Language | Java 21 (LTS) |
| Framework | Spring Boot 3.5 |
| Database | PostgreSQL 16 |
| Migrations | Flyway |
| Persistence | Spring Data JPA / Hibernate, with JdbcTemplate where raw SQL is clearer |
| Build | Maven |
| Testing | JUnit 5, AssertJ, Testcontainers |
| CI | GitHub Actions |
| Load testing | k6 |
| Metrics | Micrometer → Prometheus → Grafana |
| Deploy | AWS (ECS Fargate + RDS) |

---

## The 12-week plan

Each week lists what gets built and — more importantly — **what you should be
able to explain out loud by the end of it.** The second list is the actual
deliverable. Code you can't defend is worth nothing in an interview.

### Week 1 — Environment and first run

**Build:** JDK 21 installed and `JAVA_HOME` set. Docker Desktop running. Spring
Boot skeleton generated from start.spring.io. Postgres in `docker-compose.yml`.
App starts and the Actuator health endpoint returns OK.

**Explain:** What Maven does and what `pom.xml` is. What Spring Boot gives you
over plain Java. What a container is and why the database runs in one. Why the
project folder structure is fixed rather than arbitrary.

**Commit:** `chore: initialise spring boot project`

---

### Week 2 — The schema

**Build:** Flyway wired up. `V1__initial_schema.sql` creating `accounts`,
`transactions`, `ledger_entries`, `idempotency_keys`. Check constraints. The
append-only trigger on `ledger_entries`.

**Explain:** Why money is an integer. Why entries are signed. What a check
constraint is and why it belongs in the database rather than in Java. What a
trigger is. Why immutability is enforced at the database rather than in code.
Why the file must be named `V1__…`.

**Commit:** `feat: initial ledger schema with append-only enforcement`

---

### Week 3 — Accounts API

**Build:** `Account` entity, `AccountRepository`, `AccountService`,
`AccountController`. Request and response DTOs. Bean validation. Currency
validation against ISO-4217. RFC 9457 error responses. First Testcontainers
integration tests.

**Explain:** The Controller → Service → Repository layering and why it goes one
direction. What an ORM is and what JPA actually does. Why DTOs are separate from
entities. Why the currency check lives in the service rather than the controller.
What `@Transactional` does.

**Commit:** `feat: account creation and lookup`

---

### Week 4 — Transfers, single-threaded

**Build:** `POST /v1/transfers`. Writes one `transactions` row and two
`ledger_entries` rows inside a single database transaction. Computes
`balance_after` for each. Rejects insufficient funds, currency mismatch, frozen
accounts, and self-transfers.

**Explain:** What a database transaction is and what ACID means in practice. Why
both ledger entries must commit together or not at all. What happens if the
process dies halfway through. Why the balance check and the balance update must
be in the same transaction.

**Commit:** `feat: transfers with double-entry ledger writes`

---

### Week 5 — Concurrency

**Build:** `SELECT … FOR UPDATE` with accounts locked in ascending id order.
A test that reproduces a deadlock with naive lock ordering, then the fix. A
concurrent test firing simultaneous transfers at the same account pair.

**Explain:** What a deadlock is and how deterministic lock ordering prevents it.
The difference between pessimistic and optimistic locking. What Postgres's
default `READ COMMITTED` isolation level does and doesn't protect against. Why a
lost update happens without locking.

**This is the single most valuable week for interviews.**

**Commit:** `fix: lock accounts in ascending id order to avoid deadlock`

---

### Week 6 — Idempotency

**Build:** `Idempotency-Key` header on transfers. SHA-256 request fingerprint.
The `IN_PROGRESS` / `COMPLETED` / `FAILED` state machine. Replaying the stored
response on a duplicate. 422 on key reuse with a different payload. Expiry
sweeper for old keys.

**Explain:** Why networks make at-least-once delivery unavoidable. Why the
idempotency record must commit in the *same* database transaction as the ledger
writes, and exactly what window opens if it doesn't. Why Redis alone is not
sufficient. Why the request hash is needed on top of the key.

**Commit:** `feat: idempotent transfers via request keys`

---

### Week 7 — Invariants and reversals

**Build:** The property-based concurrent test: N accounts, M randomised
transfers across T threads including deliberate duplicate keys, then assert the
ledger sums to zero, every cached balance matches its entries, no balance went
negative, and each duplicate key produced exactly one transaction. Reversal
endpoint. Reconciliation job.

**Explain:** What an invariant is and why testing invariants beats testing
individual cases. Why corrections are written as reversals rather than updates.
What the reconciliation job would catch.

**Commit:** `test: concurrent invariant suite`

---

### Week 8 — Packaging

**Build:** Multi-stage Dockerfile producing a small runtime image. Full GitHub
Actions pipeline: build, test, build image, push. Externalised configuration —
no secrets in the repo. Graceful shutdown. Actuator health and readiness probes.

**Explain:** Why the build stage and runtime stage are separate. How Docker layer
caching works and why dependency layers come before source layers. Why config
comes from the environment rather than the jar. The difference between liveness
and readiness.

**Commit:** `build: containerise service with multi-stage image`

---

### Week 9 — Deployment

**Build:** Deployed to AWS — ECS Fargate plus RDS Postgres. Secrets in AWS
Secrets Manager. Migrations running safely on deploy. A real URL that responds.

**Explain:** How schema migrations run without downtime, and why destructive
migrations need to be split across releases. Why the database is not publicly
reachable. What happens on rollback when a migration has already applied.

**Commit:** `ops: deploy to AWS ECS with managed Postgres`

---

### Week 10 — Observability

**Build:** Micrometer metrics exported to Prometheus. Grafana dashboard showing
request rate, error rate, and latency percentiles. Structured JSON logging with
a correlation id per request. An alert rule on error rate.

**Explain:** Why p99 latency matters more than the mean. What the RED method is.
Why logs need correlation ids. What you would actually look at first during an
incident.

**Commit:** `feat: metrics, structured logging and dashboards`

---

### Week 11 — Load testing and tuning

**Build:** k6 script driving concurrent transfers. Find where the service falls
over. Benchmark pessimistic versus optimistic locking under both low and high
contention. Fix the bottleneck. Record before-and-after numbers.

**Explain:** Where the contention actually was and how you found it. Why the
optimistic/pessimistic trade-off flips with contention level. The numbers — RPS,
p50, p99, error rate, before and after.

**This week produces the single strongest sentence on the resume.**

**Commit:** `perf: reduce lock contention on hot accounts`

---

### Week 12 — Write-up

**Build:** README rewritten as a design document — schema, guarantees, trade-offs
considered and rejected, load-test results, architecture diagram, curl examples.
Resume bullets drafted from real numbers. Mock interview on the project.

**Explain:** The whole thing, in five minutes, to someone who has never seen it.

**Commit:** `docs: design document and benchmark results`

---

## Running locally

```bash
# start the database
docker compose up -d
docker compose ps          # wait for "healthy", not just "running"

# run the tests
mvn verify

# run the service
mvn spring-boot:run
```

Create an account:

```bash
curl -X POST http://localhost:8080/v1/accounts \
  -H "Content-Type: application/json" \
  -d '{"ownerId":"11111111-1111-1111-1111-111111111111","currency":"SGD"}'
```

---

## Repository layout

```
payments-ledger/
├── docker-compose.yml              Postgres for local development
├── pom.xml                         Maven build and dependencies
├── docs/
│   └── design.md                   Schema, idempotency flow, concurrency notes
├── src/main/java/com/ledger/
│   ├── account/                    Account entity, repository, service, API
│   ├── transfer/                   Transfers and idempotency (week 4+)
│   └── common/                     Currency handling, error responses
├── src/main/resources/
│   ├── application.yml             Spring configuration
│   └── db/migration/               Flyway migrations, V1__ onwards
├── src/test/java/com/ledger/       Integration tests, Testcontainers
└── .github/workflows/ci.yml        Build and test on every push
```

---

## Conventions

- Commits use conventional prefixes: `feat:`, `fix:`, `test:`, `docs:`,
  `chore:`, `perf:`, `build:`, `ops:`.
- One branch per milestone, merged via pull request once CI is green.
- Migrations are never edited after being committed — add a new `V{n}__` file.
- No secrets in the repo. Local credentials come from `.env`, CI from GitHub
  Actions secrets.
