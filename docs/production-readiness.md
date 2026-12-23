# shrtn production readiness

Audited 2026-12-21 against `main` at `12919c4` (the Spring Initializr skeleton). Parked
project: the aim is for it to be safe and buildable, with a clear path forward, not shipped.

**Verdict: not deployable yet, by design.** There's no domain code: no routes, schema or
endpoints beyond Actuator. Once the open PRs merge, the skeleton is buildable and checked in
CI. [build-guide.md](build-guide.md) is the path from here to a deployable service.

Ranks: **blocker** = must fix before any public deploy, **should** = fix before relying on
it, **nice** = worth doing.

## Findings

| # | Area | Finding | Rank | Status |
| --- | --- | --- | --- | --- |
| 1 | CI | There was no CI workflow, so nothing checked a PR. | blocker | Fixed in #1: `./gradlew build` on Java 21 plus a gitleaks scan. Green. |
| 2 | Build/tests | `./gradlew build` failed without a database, because the `@SpringBootTest` `contextLoads` test needs a datasource for the JPA starter. | blocker | Fixed in #1: Testcontainers Postgres via `@ServiceConnection` (Phase 0 step 6 of the Notion guide). |
| 3 | Build | `gradlew` was committed as `100644`, so Linux CI would get "Permission denied". | should | Fixed in #1. |
| 4 | Dependencies | Spring Boot 4.1.1 (August 2026). 4.1.3 is the current 4.1 patch. | should | Fixed in #2 (stacked on #1). Green. |
| 5 | Dependencies | No automated update PRs. | should | Fixed in #1: Dependabot for Gradle (minor/patch grouped) and Actions. |
| 6 | Dependencies | Boot 4.1's free (OSS) support ends mid-2027, and 4.2 shipped in November 2026. | nice | Owner: plan the 4.2 upgrade after the Christmas build-out (see the Notion plan, section 8). |
| 7 | Secrets | gitleaks 8.28.0 (pinned, checksum-verified) over the full history found nothing. A manual grep of the tree and history for keys, tokens and private keys also found nothing. `.gitignore` already ignores `.env*`. | — | Clean. The repo is private. |
| 8 | Config | There's no `compose.yaml`, though `CLAUDE.md` says `bootRun` uses one. No Flyway, `ddl-auto` unset, no `ShrtnProperties`. | should | Build guide milestone 1. Left to the owner on purpose, because it's the first learning step. |
| 9 | Security | No auth or rate limit on create (no create endpoint exists yet). A public shortener without them gets abused for phishing. | blocker (before deploy) | Build guide milestones 3 and 6: URL validator, rate limit, API key. |
| 10 | Security | Actuator exposure isn't trimmed yet. The guide enables `beans`, `env`, `mappings` and `conditions` locally, and those must not reach production. | blocker (before deploy) | Build guide milestone 6. |
| 11 | Deployment | No image, host, env vars, domain, uptime check, backups or runbook. | blocker (before deploy) | Build guide milestone 7. The account steps belong to the owner. |
| 12 | Repo hygiene | No README or LICENSE, and `docs/adr/` (which `CLAUDE.md` mentions) doesn't exist yet. | nice | Owner, alongside milestone 3. |
| 13 | Local build | I couldn't verify a local build: this sandbox can't reach the Gradle plugin portal or Maven Central. GitHub Actions is the verification. | — | Run `.\gradlew.bat build` once locally after merging #1. |

## Only the owner can do

- Review and merge #1, then #2 (it retargets to `main` once #1 merges).
- Optional: turn on branch protection for `main` and require the `Build and test` check.
- Everything under "(owner)" in build guide milestone 7: the hosting account, Postgres/Redis
  add-ons, production env vars and secrets, and any domain purchase.
