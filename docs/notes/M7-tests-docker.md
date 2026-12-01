# M7 — Tests, Dockerfile, README

## Overview
22 automated tests against a real Postgres, a Docker image of the app, and a README.

## Tests
- **Unit (`OrderTest`):** plain `new Order(...)`, no Spring, milliseconds. Arrange -> Act -> Assert.
  For a rejected action, check BOTH: it throws AND the state didn't change.
- **Integration (`@SpringBootTest` + MockMvc):** whole app, real HTTP path, real DB.
- **Testcontainers:** `PostgreSQLContainer` as a `@Bean` with `@ServiceConnection` -> Spring
  takes the container's random URL/user/password. Needs Docker Desktop running.
- **Context caching:** test classes with the same annotations share one context + one
  container (later classes start in ~1 s).
- **Test profile:** `application-test.yml` + `@ActiveProfiles("test")` -> fake secrets
  override the real ones. Tests don't need `.env` (works in CI too).
- **Signed fake webhooks:** `StripeTestSigner` signs with the same secret as the test
  profile (HMAC-SHA256 of `timestamp.body`, header `t=...,v1=...`), so the REAL
  `Webhook.constructEvent` runs. Stripe itself is never called.
- **Idempotency test:** resending the identical event proves nothing (status check blocks
  it anyway). Instead: same event id, pointed at a second PENDING order -> it must stay PENDING.
- **Refund guards:** 401 is checked before the order lookup (else 404 vs 409 leaks which ids exist).
- Not automated: real Checkout Session / real refund (they call Stripe; tested by hand).
- Test-the-test: break the code on purpose, see the test fail, undo.

## Docker
- **Multi-stage:** JDK stage builds the jar; JRE stage runs only the jar. Smaller image,
  no compiler/source inside. Non-root `USER`.
- **Tomcat** is embedded in the jar (`BOOT-INF/lib/tomcat-embed-*`), so the image only needs Java.
- **Build needs no secrets:** `${...}` is resolved at startup, not at build. Secrets come in at
  runtime (`--env-file`, compose `env_file`). Never `--build-arg`/`ENV` for secrets (visible in layers).
- **`.dockerignore`** keeps `.env`, `target/`, `.git/` out of the build context.
- **`-DskipTests`** in the build: tests need Docker, which a build step doesn't have. Run tests first.
- **`localhost` in a container = the container itself.** DB host depends on where the app runs:
  Windows -> `localhost`, `docker run` -> `host.docker.internal`, same Compose file -> `db`.
- **Compose profile `full`:** `docker compose up` = db only (VS Code flow, no port 8080 clash);
  `docker compose --profile full up -d --build` = db + app.
- Changed `.env`? A running container keeps its old env: `up -d --force-recreate app`.

## Commands
```powershell
.\mvnw.cmd test                                   # all tests (Docker Desktop running)
docker compose --profile full up -d --build       # db + app in Docker
docker compose logs -f app
docker compose --profile full down
```
