# Dependency refresh 2026-12-02

Updated 39 central version properties and added a property for Hibernate Accessor. The approved release-candidate migration pairs Hibernate Reactive 5.1.0.CR3 with Hibernate ORM and the enhancer 8.0.0.CR2, Jakarta Persistence 4.0.0-M8 and Vert.x 5.2.3. Mutiny is 3.3.2 and the SmallRye Vert.x bindings are 4.1.1. [Hibernate Reactive 5.1](https://hibernate.org/reactive/releases/5.1/) · [Published dependencies](https://repo.maven.apache.org/maven2/org/hibernate/reactive/hibernate-reactive-core/5.1.0.CR3/hibernate-reactive-core-5.1.0.CR3.pom) · [ORM migration guide](https://docs.hibernate.org/orm/8.0/migration-guide/)

## Changes

| Version property | Before | After |
|---|---|---|
| `amqp.client.version` | 5.37.1 | 5.38.0 |
| `animalsniffer.version` | 1.29.1 | 1.29.2 |
| `build.helper.maven.plugin.version` | 3.8.0 | 3.9.0 |
| `checkerqual.version` | 4.4.0 | 4.5.0 |
| `errorprone.version` | 2.52.0 | 2.53.0 |
| `exec-maven-plugin.version` | 3.7.0 | 3.8.0 |
| `glassfish.faces.version` | 4.1.20 | 4.1.22 |
| `hibernate.accessor.version` | New | 0.1.0 |
| `jakarta.persistence.api.version` | 3.2.0 | 4.0.0-M8 |
| `javafx.version` | 21.0.13 | 21.0.13.1 |
| `jaxen.version` | 2.0.6 | 2.1.0 |
| `maven.hibernate.enhance.version` | 7.4.15.Final | 8.0.0.CR2 |
| `maven.hibernate.models.version` | 1.3.4 | 1.3.5 |
| `maven.hibernate.reactive.version` | 4.5.14.Final | 5.1.0.CR3 |
| `maven.hibernate.validator.version` | 9.1.6.Final | 9.2.0.Final |
| `maven.hibernate.version` | 7.4.15.Final | 8.0.0.CR2 |
| `maven.versions.version` | 2.25.1 | 2.25.3 |
| `micrometer.version` | 1.17.2 | 1.18.0 |
| `mockito.version` | 5.24.0 | 5.25.0 |
| `mongodb.version` | 5.14.0 | 5.15.0 |
| `mssql.jdbc` | 13.6.2 | 13.6.3 |
| `netty-tcnative.version` | 2.0.85.Final | 2.0.86.Final |
| `nimbus.jose.jwt.version` | 10.10 | 10.11 |
| `nimbus.oauth2.oidc.version` | 11.39 | 11.39.1 |
| `openpdf.version` | 3.0.5 | 3.0.7 |
| `postgres.version` | 42.7.14 | 42.7.15 |
| `reactor.core.version` | 3.8.8 | 3.9.0 |
| `selenium.drivers.version` | 4.52.0 | 4.54.0 |
| `selenium.version` | 4.52.0 | 4.54.0 |
| `smallrye.commons.version` | 2.21.1 | 2.22.1 |
| `smallrye.mutiny.version` | 3.3.1 | 3.3.2 |
| `smallrye.reactive.version` | 4.1.0 | 4.1.1 |
| `sonarqube.version` | 5.8.0.7211 | 5.9.0.7382 |
| `spring.version` | 7.0.10 | 7.1.0 |
| `tica.version` | 3.3.3 | 3.4.0 |
| `webauthn4j.version` | 0.32.0.RELEASE | 0.32.1.RELEASE |
| `webdrivermanager.version` | 6.4.0 | 6.4.1 |
| `wss4j.policy.version` | 4.0.2 | 4.0.3 |
| `wss4j.security.common.version` | 4.0.2 | 4.0.3 |
| `wss4j.version` | 4.0.2 | 4.0.3 |

## Audit

The dependency audit checked Maven Central metadata for 662 coordinates across 279 properties and 560 POMs. It reported zero XML errors and zero unresolved coordinate usages. The audit covers properties with identifiable coordinate usages. The individual results, metadata exceptions, unmapped properties and pre-refresh snapshot are in `target/version-update-2026-12-02/`.

All 97 frozen properties match the pre-refresh snapshot. Apache Maven plugin declarations and versions were also compared with Git in each edited POM. Third-party build tools follow the previous refresh policy. The parent shade configuration now filters versioned module descriptors at every Java release level so that Nimbus 10.11 can be packaged into the existing service modules.

The audit retained Groovy for its packaging, Undertow for cross-artifact alignment and the Kotlin standard library for the tooling that consumes it. Other major-version transitions remain separate migrations.

## Persistence migration

- Ported the Guiced archive scanner, entity instantiator, bytecode provider and JPMS service declarations to ORM 8. The explicit scanner supports registered models and named mapping resources in referenced archives. Hibernate Validator 9.2 uses the shared Hibernate Accessor 0.1.0 dependency.
- Reactive 5.1.0.CR3 creates a fresh simple foreign-key descriptor on each access while constructing a collection loader. ORM 8 CR2 expects the initialized association key on that descriptor. The wrapper retains the descriptor for the loader. Recheck this override against the next upstream release using the Activity Master enterprise bootstrap tests.
- Entity Assist read-only queries keep pre-query auto-flush disabled through the new query flush API. Activity Master uses nullable stateless lookups, loads the applicable security tokens together in ID order and uses a scalar query for cached classification ID resolution.
- With `RESOURCE_ITEM_JSON_STORE=true`, Activity Master stateless creates and updates route JSON to MongoDB. Updating an older SQL-only JSON item moves its payload into the configured collection and clears the PostgreSQL value. PostgreSQL and MongoDB retain independent commits.
- The standalone PostgreSQL examples use the runtime reflection accessor. Updated native reachability metadata covers the new JPA annotations, accessors and Hibernate query internals.

## Verification

- Built and installed the 16-project Guiced BOM/parent reactor, 107 framework/service projects, the Hibernate and Persistence wrappers, and 21 Activity Master projects. The persistence benchmark model packaged successfully. Broad rebuilds skipped tests and Javadoc.
- Passed 160 Guiced client tests, 40 ORM wrapper tests, 2 Reactive wrapper tests, 63 Guiced Persistence tests and 8 Entity Assist tests. The project's DB2 integration test is disabled pending an upstream schema extractor. A repeat Cassandra run with the fixture's local datacenter configured confirmed that the query returned the inserted row. The Entity Assist tests cover read-only and normal auto-flush behavior against PostgreSQL.
- Ran the Entity Assist criteria query and Activity Master Core and Geography queries against PostgreSQL on both the JVM and compiled GraalVM native executables.
- Passed 50 Activity Master integration tests across stateless enterprise operations, security REST, batch security, native metadata and JSON resources. The JSON suite also passed with a fixture that simulates an existing PostgreSQL-only payload.
