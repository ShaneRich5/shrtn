# shrtn Christmas build guide

A step-by-step plan for learning Spring Boot by building shrtn over the Christmas break.
It's the short, repo-local version of two Notion pages, which have the code snippets and the
reasoning:

- [Learn Spring Boot by Building It](https://app.notion.com/p/4002728bba26811a884afecf811a1caa) (the how)
- [Build, Host & Maintain Plan](https://app.notion.com/p/3e92728bba2681f491a5fbf3abc58e61) (the what and why)

If this file and Notion disagree on a dependency line, trust the Notion build guide and
`CLAUDE.md`. They were written for Spring Boot 4, and the plan page's Phase 0 Flyway line is
known to be wrong.

## Ground rules

- **Type the code yourself.** Use Claude to review your code, explain stack traces and quiz
  you. Don't use it to write the code.
- **One milestone = one branch + PR.** CI (`.github/workflows/ci.yml`) has to be green before
  you merge. Commit messages follow Conventional Commits (`feat:`, `test:`, `chore:`).
- **Answer the checkpoint questions out loud** before starting the next milestone.
- **Stopping point:** milestones 0–3 are the "I know Spring Boot" part, and stopping there
  is fine. Milestones 4–7 are the "portfolio-grade" part.

## Suggested schedule

About two to four focused hours per day. Move days around freely; the order is what matters.

| Day | Milestone | Rough time |
| --- | --- | --- |
| Dec 22 | 0. Setup and the five ideas | 1–2 h |
| Dec 23 | 1. Real Postgres and Redis | 2 h |
| Dec 26–27 | 2. Create a link, follow a link | 4–6 h |
| Dec 28–29 | 3. Validation, errors, URL safety | 4–6 h |
| Dec 30 | 4. Redis cache-aside | 3–4 h |
| Dec 31 | 5. Click analytics | 3–4 h |
| Jan 2 | 6. Operational hardening | 3 h |
| Jan 3 | 7. Ship it | 2–3 h, plus owner-only account steps |

---

## Milestone 0: setup and the five ideas

**Build**
- Docker Desktop running, project open in IntelliJ, Gradle synced.
- Merge the CI PR (`ci: add build and secret-scan workflow…`) so every later PR gets checked.
- Optional: in GitHub settings, protect `main` so a PR needs green CI to merge.

**Learn**
- The five ideas in the Notion guide: the ApplicationContext, constructor injection, starters
  plus auto-configuration, `application.properties` and env-var overrides, and the request's
  path (DispatcherServlet → controller → service → repository).
- The "Coming from Laravel?" table. JPA vs Eloquent is the biggest shift.
- The Boot 4 table: `jakarta.*`, `-starter-webmvc`, `spring-boot-starter-flyway`,
  `@MockitoBean`, Testcontainers 2.x artifact names, and no versions on Boot-managed dependencies.

**Verify**
- `.\gradlew.bat build` is green locally (it needs Docker for the Testcontainers test).
- You can explain why `ShrtnApplicationTests` needs `TestcontainersConfiguration`.

## Milestone 1: run against real Postgres and Redis

Notion guide: **Phase 0**. Step 6 (Testcontainers for `contextLoads`) is already done in
the CI PR, so read it and skip it.

**Build**
- Watch `.\gradlew.bat bootRun` fail first ("Failed to configure a DataSource").
- Add `spring-boot-docker-compose` (as `developmentOnly`), `spring-boot-starter-flyway` and
  `flyway-database-postgresql`.
- Add `compose.yaml` (Postgres 18 and Redis 8) and the Phase 0 `application.properties`
  lines: `ddl-auto=validate`, `open-in-view=false`, health details, introspection endpoints.

**Learn**
- Auto-configuration and the conditions report (`bootRun --args='--debug'`).
- How Compose support (dev) and `@ServiceConnection` (tests) both hand over connection
  details, so you never type a local password.
- Why `ddl-auto=validate` and Flyway own the schema.

**Verify**
- `curl localhost:8080/actuator/health` shows `db` and `redis` both `UP`.
- `/actuator/beans` and `/actuator/mappings` open.
- CI green. Commit: `chore: local infra with docker compose and flyway`.

## Milestone 2: create a link, follow a link

Notion guide: **Phase 1**.

**Build**
- `V1__create_links.sql` (see `.claude/rules/migrations.md` for naming and types).
- `Base62Codec` (plain Java, write the test first), `Link` entity, `LinkRepository`,
  `ShortCodeGenerator` (`SecureRandom`, 7 chars), `LinkService` with the
  `saveAndFlush` retry loop, `LinkController` (`POST /api/v1/links` → 201 + `Location`)
  and `RedirectController` (`GET /{code}` → **302**).

**Learn**
- Beans and DI, JPA entities vs records, derived queries, why the retry loop must sit
  outside `@Transactional` in Postgres, 302 vs 301.
- Test slices: plain JUnit, `@DataJpaTest` + `Replace.NONE`, `@WebMvcTest` + `@MockitoBean`
  (`.claude/rules/tests.md` has the table).

**Verify**
- `curl -i -X POST … -d '{"url":"https://spring.io"}'` returns a code. `curl -i` on it
  returns `302` with a `Location` header. An unknown code returns `404`.
- A `@DataJpaTest` proves two links with the same code throw `DataIntegrityViolationException`.
- Redirect tests assert status and `Location` and never follow the redirect.

## Milestone 3: validation, errors, URL safety

Notion guide: **Phase 2**. This is the "I know Spring Boot" milestone.

**Build**
- Record DTOs (`CreateLinkRequest`, `LinkResponse`) with Bean Validation.
- `spring.mvc.problemdetails.enabled=true` and one `@RestControllerAdvice` that maps domain
  exceptions to `ProblemDetail` (409 alias taken, 404 not found, 410 expired or deleted,
  400 invalid URL).
- `ShrtnProperties` record (`@ConfigurationProperties("shrtn")`): base URL and reserved aliases.
- `UrlValidator`: http/https only, and reject loopback, private, link-local and any-local
  addresses plus your own host.
- Custom aliases and expiry.

**Learn**
- Why entities never go over the wire, who turns a validation failure into a 400, and what
  SSRF is and why this validator is a security control.

**Verify**
- A `@ParameterizedTest` of hostile URLs passes: `javascript:alert(1)`, `http://localhost/`,
  `http://127.0.0.1/`, `http://169.254.169.254/`, `http://[::1]/`, `ftp://x/`, `//evil.com`
  and a 10,000-character URL.
- Every error response is Problem Details JSON (assert it in `@WebMvcTest`).
- Write the README's "Design decisions" section and your first ADRs in `docs/adr/`.

## Milestone 4: Redis cache-aside

Notion guide: **Phase 3**.

**Build**
- A hand-written `LinkCache` over `StringRedisTemplate` (key `shrtn:link:{code}`, TTLs in
  `ShrtnProperties`, a negative-cache sentinel).
- Catch `DataAccessException` around every Redis call, count it, and fall back to Postgres.
- Set `spring.data.redis.timeout=200ms` and `connect-timeout=500ms`.
- Add the Redis container to `TestcontainersConfiguration`.

**Learn**
- Cache penetration and negative caching, TTL trade-offs, and Redis down vs Redis slow.

**Verify**
- An integration test with `@MockitoSpyBean LinkRepository` shows the second lookup skips Postgres.
- A unit test with a throwing template returns empty instead of throwing.
- Manual check: `docker compose stop redis` and redirects still work.

## Milestone 5: click analytics

Notion guide: **Phase 4**.

**Build**
- Version A: `V2__create_click_events.sql`, a `LinkClicked` event, and an
  `@Async @EventListener` that saves it. Add `GET /api/v1/links/{code}/stats`.
- Version B (stretch goal): Redis `INCR` plus a dirty set, flushed by `@Scheduled`.

**Learn**
- Events, `@Async` and its executor, `@Scheduled`, `@Query`, and what you lose when the
  process crashes.

**Verify**
- The stats endpoint returns the right count after N redirects.
- A k6 run (`docker run --rm -i grafana/k6 run - < load.js`) shows redirect p95/p99 with
  and without the cache. Put the table in the README.

## Milestone 6: operational hardening

Notion guide: **Phase 5**.

**Build**
- A fixed-window rate limiter as a `HandlerInterceptor` on create (429 + `Retry-After`).
- Micrometer timer and counters, `micrometer-registry-prometheus`.
- `logging.structured.format.console=ecs` and an `X-Request-Id` `OncePerRequestFilter`.
- Health probes on. Trim actuator exposure to `health,info,prometheus`.
- **An API key on `POST /api/v1/links`** before anything is public. Otherwise anyone can
  write to your database, and shorteners attract phishing.

**Learn**
- Filter vs interceptor order, and what should fail liveness vs readiness.

**Verify**
- The 31st create request in a minute gets `429`.
- `/actuator/prometheus` shows your metrics. `/actuator/env` and `/actuator/beans` return 404.

## Milestone 7: ship it

Notion guide: **Phase 6**. Steps marked **(owner)** need your accounts or money, so Claude
won't do them.

**Build**
- `.\gradlew.bat bootBuildImage` and run the image locally against compose.
- **(owner)** Create the hosting project (Railway Hobby, or Render free if you accept cold
  starts) with Postgres and Redis.
- **(owner)** Set `SPRING_DATASOURCE_URL` (built as a `jdbc:` URL from the parts),
  `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `SPRING_DATA_REDIS_URL` and
  `SHRTN_BASE_URL` in the platform's secret store, never in the repo.
- **(owner)** Optional short domain, plus an external uptime check on `/actuator/health`.
- `RUNBOOK.md`: deploy, roll back, restore the DB, disable a link.

**Learn**
- Buildpacks vs a Dockerfile, relaxed binding (`SPRING_DATASOURCE_URL` → `spring.datasource.url`),
  and why Compose support isn't in the production jar.

**Verify**
- The public URL creates and redirects a link.
- Restore a database backup once and write down how long it took.
- `docs/production-readiness.md` blockers are all ticked.
