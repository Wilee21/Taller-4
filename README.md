# Registry service: integration and system tests

A small Spring Boot service that registers people and turns away invalid records. I wrote it for the Software Testing and Validation course (May–June 2026) to practice testing above the unit level: against a real database, with test doubles, and over HTTP.

A registration is rejected when the id is invalid, the age is negative, the person is not alive, under 18, or already registered. Database errors come back as an `IllegalStateException` instead of leaking out of the use case.

The code follows ports and adapters: the `Registry` use case only knows the `RegistryRepositoryPort` interface, and `RegistryRepository` implements it with JDBC on H2. That split is what makes the three kinds of tests possible:

- `RegistryTest` runs the use case against an in-memory H2 database.
- `RegistryWithMockTest` replaces the repository with Mockito to cover duplicates, saves and a failing database.
- `RegistryControllerTests` sends HTTP requests to the REST controller.

The bugs found along the way, and how each was fixed, are in [`defectos.md`](defectos.md) (in Spanish).

## Running it

Java 11 and Maven:

```bash
mvn clean verify
```

The coverage report ends up in `target/site/jacoco/index.html`. The build fails if line coverage drops below 80 %.

GitHub Actions runs the same build on every push to `main` and `develop` and keeps the test and coverage reports as artifacts.
