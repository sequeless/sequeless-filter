# sequeless-filter

## What it is

sequeless-filter is a Java library that parses text filter expressions and translates them into parameterized SQL fragments. The SQL path has two steps: parsing and translation. FilterParser makes a FilterNode tree from the expression. FilterQueryTranslator validates the tree and gives a SqlFragment. All four modules have a 0.1.x version (filter-core 0.1.6, filter-sql-adapter 0.1.8, filter-sql-postgres-adapter 0.1.5, filter-sql-testkit 0.1.5).

## Who uses it

Java developers use this library to convert user filter text to SQL. They call the parser and the translator from their own query code. They use `filter-sql-adapter` for the ANSI default, or `filter-sql-postgres-adapter` for PostgreSQL.

## Status

All four modules are 0.x releases. release-please manages their versions. Releases run from `.github/workflows/release.yml` on pushes to `main`. Maven resolves the modules from GitHub Packages, as the root `pom.xml` declares (lines 31-35).

Java 25 is the minimum JDK. Each module sets `maven.compiler.release` to `25` in its `pom.xml` (line 22). [ADR 0003](docs/adr/0003-java-25-floor.md) records the decision.

## Modules and versions

Each module has its own version. The root `pom.xml` is an aggregator and ships no code. Each module inherits `org.sequeless:sequeless-build-parent` 0.1.3 as its parent, not the root `pom.xml`.

| Module | Purpose | Version |
| --- | --- | --- |
| [`filter-core`](filter-core) | Parses the filter DSL into a `FilterNode` tree. Also provides the serializer, the registries, and completion utilities. | 0.1.6 |
| [`filter-sql-adapter`](filter-sql-adapter) | Translates a parsed filter into parameterized SQL through the `QueryBuilder` port. Ships an ANSI default. | 0.1.8 |
| [`filter-sql-postgres-adapter`](filter-sql-postgres-adapter) | PostgreSQL `QueryBuilder` that renders the LIKE operators as `ILIKE`. | 0.1.5 |
| [`filter-sql-testkit`](filter-sql-testkit) | Abstract JUnit 5 contract that pins operator semantics for every SQL dialect. Adapter tests extend it. | 0.1.5 |

To parse filters, add `filter-core`:

```xml
<dependency>
  <groupId>org.sequeless</groupId>
  <artifactId>filter-core</artifactId>
  <version>0.1.6</version>
</dependency>
```

To translate filters to SQL, add `filter-sql-adapter` 0.1.8. It depends on `filter-core` 0.1.6, so Maven adds that module too.

## Public contracts

The table lists the four contracts that callers and vendor adapters use.

| Contract | Module | Location | Responsibility |
| --- | --- | --- | --- |
| `FilterParser` | `filter-core` | `filter-core/src/main/java/org/sequeless/filter/api/FilterParser.java:35` (`parse`) and `:58` (`parsePartial`) | `parse` returns a `FilterNode` tree and throws `FilterParseException` on invalid input. `parsePartial` never throws. |
| `FilterNode` | `filter-core` | `filter-core/src/main/java/org/sequeless/filter/api/FilterNode.java:18` | The sealed root of the filter tree. The subtypes are `FieldFilter`, `AnyFilter`, `AndFilter`, and `OrFilter`. |
| `FilterQueryTranslator` | `filter-sql-adapter` | `filter-sql-adapter/src/main/java/org/sequeless/filter/sql/api/FilterQueryTranslator.java:62` | Validates a `FilterNode` and translates it to one `SqlFragment`. The only shipped implementation is `DefaultFilterQueryTranslator`. |
| `QueryBuilder` | `filter-sql-adapter` | `filter-sql-adapter/src/main/java/org/sequeless/filter/sql/spi/QueryBuilder.java:32` | The vendor port that renders conditions, AND groups, and OR groups. `PostgresQueryBuilder` in `filter-sql-postgres-adapter` changes the LIKE operators to `ILIKE` and keeps the ANSI rules for all other operators. |

## Diagrams

The first diagram shows the module dependencies. The second diagram shows how a filter becomes SQL.

### Module dependencies

```mermaid
flowchart LR
    core[filter-core]
    adapter[filter-sql-adapter]
    pg[filter-sql-postgres-adapter]
    testkit[filter-sql-testkit]
    adapter --> core
    testkit --> adapter
    testkit --> core
    pg --> adapter
    pg --> core
    pg -. test scope .-> testkit
```

### Translation sequence

```mermaid
sequenceDiagram
    participant Caller
    participant FilterParser
    participant Translator as DefaultFilterQueryTranslator
    participant FilterValidator
    participant FieldResolver
    participant AnyFilterExpander
    participant QueryBuilder
    Caller->>FilterParser: parse(input, ops, fields)
    FilterParser-->>Caller: FilterNode
    Caller->>Translator: translate(node, resolver, fields, ops, builder)
    Translator->>FilterValidator: validate(node, ops, fields)
    FilterValidator-->>Translator: violations
    alt violations not empty
        Translator-->>Caller: throw SqlRenderException
    else no violations
        loop walk each node (recursive)
            alt FieldFilter
                Translator->>FieldResolver: resolve(path)
                Translator->>QueryBuilder: unary or binary
            else AnyFilter
                Translator->>AnyFilterExpander: expand(node)
                Translator->>FieldResolver: resolve(path) per operand
                Translator->>QueryBuilder: or(operands)
            else AndFilter or OrFilter
                Translator->>QueryBuilder: and or or
            end
        end
        Translator-->>Caller: SqlFragment
    end
```

## Build and test

Run these commands from the repository root:

```bash
make test     # fast unit tests only, skips integration tests
make verify   # full build with tests and quality gates
```

`make verify` runs `./mvnw -B verify`. The repository includes the Maven wrapper, so you need no local Maven install.

Integration tests in `filter-sql-postgres-adapter` use Testcontainers and need Docker.

## Direction

No product issues are open. Issue #5, the Renovate dependency dashboard, is the only open issue. Recent merged work shows the direction:

- SQL adapter semantics now match across the generic and PostgreSQL adapters, and a shared testkit pins them (PRs #23 and #24).
- Field expressions render through a sealed port, as [ADR 0002](docs/adr/0002-field-expression-port.md) records (PRs #20 and #21).
- [ADR 0003](docs/adr/0003-java-25-floor.md) records the Java 25 floor (PR #30).
- Comparisons now apply to date and date-time strings (PR #36).

## Links

- [CONTRIBUTING.md](CONTRIBUTING.md): Setup and contribution rules.
- [docs/filter-dsl.md](docs/filter-dsl.md): Grammar, operators, serialization, and completion for the filter DSL.
- [docs/sql-adapter.md](docs/sql-adapter.md): Translation of a `FilterNode` into parameterized SQL, and how to write a vendor `QueryBuilder`.
- [docs/adr/](docs/adr/): Architecture decision records.
