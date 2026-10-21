# shrtn

URL shortener built with Spring Boot 4.1 and Java 21. Postgres is the source of truth and Redis is a cache in front of it. The redirect path is read-heavy and latency-sensitive; the create path is low-volume.

## Commands

```bash
./gradlew bootRun     # starts Postgres + Redis via compose.yaml (Docker must be running)
./gradlew test        # unit + slice + Testcontainers integration tests
./gradlew build       # compile, test, package
```

Development is on Windows. In PowerShell use `.\gradlew.bat`.

## Spring Boot 4 — don't write Boot 2/3 code

- Imports are `jakarta.*`, never `javax.*`.
- Starters are modular. Use `spring-boot-starter-webmvc`, not `-web`. Flyway needs `spring-boot-starter-flyway`, because `flyway-core` alone won't auto-configure.
- In tests use `@MockitoBean` / `@MockitoSpyBean`, not `@MockBean` / `@SpyBean`.
- Testcontainers is 2.x: artifacts are `testcontainers-postgresql` and `testcontainers-junit-jupiter`, and `PostgreSQLContainer` is in `org.testcontainers.postgresql`.
- Don't put versions on dependencies that Boot manages.

## Conventions

- Constructor injection only, no field `@Autowired`.
- Controllers take and return records (DTOs), never JPA entities.
- Errors are RFC 9457 `ProblemDetail`, produced centrally in a `@RestControllerAdvice`. Controllers throw domain exceptions.
- Flyway owns the schema. Keep `spring.jpa.hibernate.ddl-auto=validate`.
- App settings go in a `@ConfigurationProperties("shrtn")` record, not in scattered `@Value` fields.
- Short-code collisions are handled by the DB unique constraint plus retry. Never check-then-insert.
- Redirects use 302, not 301.
- Redis failures must degrade to Postgres. Never let a Redis error 5xx a redirect.
- Commits use Conventional Commits (`feat:`, `fix:`, `chore:`, `test:`, `docs:`).

## Docs

- Plan (architecture, design decisions, phases): https://app.notion.com/p/3e92728bba2681f491a5fbf3abc58e61
- Step-by-step build guide: https://app.notion.com/p/4002728bba26811a884afecf811a1caa
- Design decisions are recorded as ADRs in `docs/adr/`.
