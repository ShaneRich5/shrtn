---
paths:
  - "src/test/**"
---

# Tests

Pick the smallest test type that covers the behaviour:

| Testing | Use |
|---|---|
| Pure logic (codec, validator, generator) | Plain JUnit 5 + AssertJ, no Spring context |
| Controllers: routing, status codes, JSON, validation | `@WebMvcTest(XController.class)` + `@MockitoBean` for services |
| Repositories, queries, DB constraints | `@DataJpaTest` + `@AutoConfigureTestDatabase(replace = Replace.NONE)` + `@Import(TestcontainersConfiguration.class)` |
| Cache behaviour, cross-layer flows, migrations | `@SpringBootTest` + `@Import(TestcontainersConfiguration.class)` |

- Real Postgres and Redis come from `TestcontainersConfiguration` (`@ServiceConnection` beans). No H2.
- Use `@ParameterizedTest` for tables of inputs, especially hostile URLs for the URL validator.
- Redirect tests assert the `302` status and `Location` header directly. Never follow the redirect.
- Each test sets up its own data. Containers are shared, so clean tables in `@BeforeEach` where needed.
- Test names describe behaviour: `returns410WhenLinkExpired`, not `testResolve2`.
