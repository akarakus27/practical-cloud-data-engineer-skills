---
name: software-architecture-for-data-platforms
description: Use this skill when designing or reviewing the software architecture of data-platform code - module boundaries, separation of concerns, ports-and-adapters/hexagonal layering for extractors and loaders, dependency direction, configuration vs code, monolith vs per-source services, shared libraries vs duplication, and testability of pipelines. This is software/design architecture applied to data-engineering codebases, distinct from data architecture (warehouse vs lake) and from pipeline runtime patterns.
---

# Software Architecture for Data Platforms

## Purpose

This skill helps Claude Code structure the *code* of a data platform so it stays maintainable as sources, transformations, and consumers grow. This is about how the Python/SQL/orchestration code is organized - module boundaries, dependency direction, and testability - not about whether data lives in a warehouse or a lake. Good architecture here means a new source can be added, or a transform changed, without rewriting unrelated code.

## Design Principles

- **Separation of concerns**: Keep extraction, transformation, validation, and loading in distinct units. A function that queries an API, reshapes the data, and writes to BigQuery is three responsibilities that should be three pieces.
- **Ports and adapters (hexagonal)**: Define an interface for "a source" and "a sink"; implement adapters per system (MSSQL adapter, BigQuery adapter). Core pipeline logic depends on the interface, not the concrete system.
- **Dependency direction**: Business/transform logic should not import vendor SDKs directly. Push I/O to the edges so the core is pure and testable.
- **Configuration vs code**: Connection strings, table names, schedules, and thresholds are configuration. The same code runs across dev/stage/prod by swapping config, never by editing code.
- **Shared library vs duplication**: Common extract/load/validation logic belongs in one internal library, versioned and tested. Copy-pasted pipeline boilerplate is a maintenance debt that grows linearly with sources.
- **Monolith vs per-source service**: Start with one well-structured repo/orchestrator. Split a source into its own deployable only when its scaling, ownership, or release cadence genuinely diverges.
- **Testability**: If the transform logic is pure and I/O is behind adapters, it can be unit-tested without a live database. Architecture that forces a real warehouse to test anything is architecture that won't be tested.

## Decision Guidance

**Prefer a modular monolith** for a single team and a handful of sources. One repo, clear internal modules, shared library. Microservice-per-source adds deployment, networking, and observability overhead that small teams pay for without benefit.

**Introduce adapters when a second source of the same kind appears.** The first MSSQL extractor can be concrete. When the second database arrives, extract the shared interface so the difference is just an adapter.

**Push logic out of orchestration.** Airflow/Composer DAGs should wire tasks together, not contain business logic. The DAG calls into testable library functions; it is not where the transformation lives.

**Externalize configuration before the second environment.** The moment code runs in more than one environment, hard-coded names and credentials become the top source of incidents.

## Review Checklist

- **Single responsibility**: Does each module do one of extract / transform / validate / load, or are they tangled?
- **I/O at the edges**: Is transform logic free of direct SDK/DB calls so it can be unit-tested?
- **Dependency direction**: Does core logic depend on interfaces, or on concrete vendor clients?
- **Config externalized**: Can the same code run in another environment by changing config only?
- **Duplication**: Is extract/load/validation boilerplate copy-pasted across pipelines or shared in a library?
- **Orchestration thinness**: Do DAGs orchestrate, or do they hide business logic that can't be tested without the scheduler?
- **Right granularity**: Is the system a clean monolith where one would do, or prematurely split into services?
- **Testability**: Can the core logic be tested without standing up real infrastructure?

## Output Format

- **Maintainability problem**: What makes the current (or proposed) code hard to change or test.
- **Recommended structure**: A concrete module/adapter layout - named modules, named interfaces, where I/O lives.
- **Why this fits**: Reasons it suits the team size and source count, avoiding premature complexity.
- **Tradeoffs**: What the structure costs (indirection, more files) versus what it buys.
- **Minimal implementation path**: The smallest refactor that improves testability or reduces duplication first.

## Things to Avoid

- One giant function that extracts, transforms, and loads - impossible to test or reuse.
- Business logic inside Airflow tasks instead of in importable, testable library functions.
- Vendor SDK calls scattered through transform logic, coupling business rules to a specific database.
- Microservice-per-source for a small team - operational overhead with no payoff.
- Hard-coded table names, credentials, and thresholds instead of externalized configuration.
- Premature abstraction - building a generic adapter framework before the second source that would justify it.
- Copy-pasting pipeline boilerplate across sources instead of a shared, versioned internal library.
