# sequeless-filter

sequeless-filter is a Java library that parses text filter expressions and translates them into parameterized SQL fragments. The SQL path has two steps. FilterParser builds a FilterNode tree from the expression, and FilterQueryTranslator validates the tree and returns a SqlFragment.

## Use it

Java developers use this library to convert user filter text to SQL. They call the parser and the translator from their own query code. They use `filter-sql-adapter` for the ANSI default, or `filter-sql-postgres-adapter` for PostgreSQL.

To parse filters, add `filter-core`. Use the version listed in the [Status](#status) section.

```xml
<dependency>
  <groupId>org.sequeless</groupId>
  <artifactId>filter-core</artifactId>
  <version>VERSION</version>
</dependency>
```

To translate filters to SQL, add `filter-sql-adapter` at its version from the [Status](#status) section. Maven also adds `filter-core`, because the adapter depends on it.

## Modules

The root `pom.xml` is an aggregator and ships no code.

| Module | Purpose |
| --- | --- |
| [`filter-core`](filter-core) | Parses the filter DSL into a `FilterNode` tree. Also provides the serializer, the registries, and completion utilities. |
| [`filter-sql-adapter`](filter-sql-adapter) | Translates a parsed filter into parameterized SQL through the `QueryBuilder` port. Ships an ANSI default. |
| [`filter-sql-postgres-adapter`](filter-sql-postgres-adapter) | PostgreSQL `QueryBuilder` that renders the LIKE operators as `ILIKE`. |
| [`filter-sql-testkit`](filter-sql-testkit) | Abstract JUnit 5 contract that pins operator semantics for every SQL dialect. Adapter tests extend it. |

## Design

The public contracts, the module dependencies, and the translation sequence are on the [architecture page](docs/architecture.md).

## Status

All four modules are pre-1.0 (0.x) releases. Each module has its own version. The versions come from `.release-please-manifest.json`, which release-please manages. Releases run from `.github/workflows/release.yml` on pushes to `main`.

| Module | Version |
| --- | --- |
| `filter-core` | 0.1.6 |
| `filter-sql-adapter` | 0.1.8 |
| `filter-sql-postgres-adapter` | 0.1.5 |
| `filter-sql-testkit` | 0.1.5 |

Each module inherits `org.sequeless:sequeless-build-parent` 0.1.3 as its parent, not the root `pom.xml`. Maven resolves the modules from GitHub Packages, as the root `pom.xml` declares (lines 31-35).

No product issues are open. Issue #5, the Renovate dependency dashboard, is the only open issue. Recent merged work shows the direction:

- SQL adapter semantics now match across the generic and PostgreSQL adapters, and a shared testkit pins them (PRs #23 and #24).
- Field expressions render through a sealed port, as ADR 0002 records (PRs #20 and #21).
- The Java 25 floor is recorded in ADR 0003 (PR #30).
- Comparisons now apply to date and date-time strings (PR #36).

## Build and test

Prerequisites:

- JDK 25 or later. Each module sets `maven.compiler.release` to `25` in its `pom.xml` (line 22), so consumers need the same JDK floor.
- Docker, for the Testcontainers integration tests in `filter-sql-postgres-adapter`.
- The Maven wrapper (`./mvnw`) is included, so no local Maven install is needed.

Maven reads the parent and the Sequeless modules from GitHub Packages. A local build needs a token with `read:packages`. Export it before any `./mvnw` or `mvn` run:

```bash
export GITHUB_PACKAGES_TOKEN=YOUR_READ_PACKAGES_TOKEN
```

Add a `github` server to `~/.m2/settings.xml` once. Its password reads the variable:

```xml
<settings>
  <servers>
    <server>
      <id>github</id>
      <username>YOUR_GITHUB_LOGIN</username>
      <password>${env.GITHUB_PACKAGES_TOKEN}</password>
    </server>
  </servers>
</settings>
```

CI reads the `PACKAGES_READ_TOKEN` organization secret.

Run these commands from the repository root:

```bash
make verify   # full build with tests and quality gates
make test     # fast unit tests only, skips integration tests
```

`make verify` runs `./mvnw -B verify`.

## Documentation

- [docs/filter-dsl.md](docs/filter-dsl.md): Grammar, operators, serialization, and completion for the filter DSL.
- [docs/sql-adapter.md](docs/sql-adapter.md): Translation of a `FilterNode` into parameterized SQL, and how to write a vendor `QueryBuilder`.
- [docs/architecture.md](docs/architecture.md): Public contracts, module dependencies, and the translation sequence.
- [docs/adr/](docs/adr/): Architecture decision records.
- [ADR 0002](docs/adr/0002-field-expression-port.md): Field expressions render through a sealed port.
- [ADR 0003](docs/adr/0003-java-25-floor.md): The Java 25 floor for `filter-core` and `filter-sql-adapter`.
- [CONTRIBUTING.md](CONTRIBUTING.md): Setup and contribution rules.

## Related repositories

- `sequeless-build`: supplies the parent POM, the `sequeless-bom` and the reusable CI and release workflows.
- `sequeless-query`: depends on `filter-core`, and its PostgreSQL JSONB adapter depends on `filter-sql-adapter`.
- `sequeless-store`: depends on `filter-core`.
- `sequeless-ontology`: depends on `filter-core`.
- `sequeless-prototype`: the host application. Its `sequeless-app` module imports the filter API.

## License

The [Apache License](LICENSE) governs use of this code.
