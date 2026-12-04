# Architecture

This page covers the public contracts, the module dependencies, and the translation sequence.

## Public contracts

The table lists the four contracts that callers and vendor adapters use.

| Contract | Module | Location | Responsibility |
| --- | --- | --- | --- |
| `FilterParser` | `filter-core` | `filter-core/src/main/java/org/sequeless/filter/api/FilterParser.java:35` (`parse`) and `:58` (`parsePartial`) | `parse` returns a `FilterNode` tree and throws `FilterParseException` on invalid input. `parsePartial` never throws. |
| `FilterNode` | `filter-core` | `filter-core/src/main/java/org/sequeless/filter/api/FilterNode.java:18` | The sealed root of the filter tree. The subtypes are `FieldFilter`, `AnyFilter`, `AndFilter`, and `OrFilter`. |
| `FilterQueryTranslator` | `filter-sql-adapter` | `filter-sql-adapter/src/main/java/org/sequeless/filter/sql/api/FilterQueryTranslator.java:62` | Validates a `FilterNode` and translates it to one `SqlFragment`. The only shipped implementation is `DefaultFilterQueryTranslator`. |
| `QueryBuilder` | `filter-sql-adapter` | `filter-sql-adapter/src/main/java/org/sequeless/filter/sql/spi/QueryBuilder.java:32` | The vendor port that renders conditions, AND groups, and OR groups. `PostgresQueryBuilder` in `filter-sql-postgres-adapter` changes the LIKE operators to `ILIKE` and keeps the ANSI rules for all other operators. |

## Module dependencies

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

## Translation sequence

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
