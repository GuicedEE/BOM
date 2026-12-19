# Dependency refresh 2026-12-18

Guiced 2.8.0-SNAPSHOT updates 43 Versioner properties, including three explicitly requested Hibernate release-candidate updates. The audit covered 685 workspace POMs and 280 centrally referenced properties. It checked 485 distinct coordinates in the central scan and 591 including separate local overrides and hardcoded versions. Both scans reported zero XML errors and zero unresolved property usages.

## Changes

| Version property | Before | After |
|---|---|---|
| `animalsniffer.version` | 1.29.2 | 1.30.0 |
| `azure-identity.version` | 1.19.0 | 1.19.1 |
| `azure-security-keyvault-keys.version` | 4.13.0 | 4.13.2 |
| `bonigarcia.selenium.jupiter.version` | 6.3.2 | 6.4.0 |
| `classgraph.version` | 6.0.2 | 6.0.3 |
| `commercetools.version` | 20.4.0 | 20.6.0 |
| `cxf.core.version` | 4.2.4 | 4.2.5 |
| `doxia-site-renderer.version` | 2.1.0 | 2.2.0 |
| `errorprone.version` | 2.53.0 | 2.54.0 |
| `fastinfoset.version` | 2.1.1 | 2.1.2 |
| `glassfish.faces.version` | 4.1.22 | 4.1.23 |
| `jackson.annotations.version` | 2.22 | 2.23 |
| `jackson.version` | 3.3.0 | 3.3.1 |
| `jakarta.xml.jaxb.api.version` | 4.0.5 | 4.0.6 |
| `jakarta.xml.jaxb.glassfish.api.version` | 4.0.9 | 4.0.10 |
| `javaparser-core` | 3.28.2 | 3.29.0 |
| `joda.time.version` | 2.15.1 | 2.15.2 |
| `keycloak.version` | 26.8.2 | 26.8.3 |
| `maven.hibernate.enhance.version` | 8.0.0.CR2 | 8.0.0.CR3 |
| `maven.hibernate.reactive.version` | 5.1.0.CR3 | 5.1.0.CR4 |
| `maven.hibernate.version` | 8.0.0.CR2 | 8.0.0.CR3 |
| `maven.versions.version` | 2.25.3 | 2.26.0 |
| `micrometer.version` | 1.18.0 | 1.18.1 |
| `mongodb.version` | 5.15.0 | 5.17.0 |
| `netty-tcnative.version` | 2.0.86.Final | 2.0.87.Final |
| `nimbus.jose.jwt.version` | 10.11 | 10.11.1 |
| `openpdf.version` | 3.0.7 | 3.0.8 |
| `opentelemetry.instrumentation.alpha.version` | 2.33.1-alpha | 2.34.0-alpha |
| `opentelemetry.version` | 1.68.0 | 1.69.1 |
| `protobuf.version` | 4.36.2 | 4.37.0 |
| `reactor.core.version` | 3.9.0 | 3.9.1 |
| `relaxng.datatype` | 4.0.9 | 4.0.10 |
| `resteasy.version` | 6.2.20.Final | 6.2.21.Final |
| `rhino.version` | 1.9.2 | 1.9.3 |
| `rome.version` | 2.1.0 | 2.1.2 |
| `selenium.drivers.version` | 4.54.0 | 4.55.0 |
| `selenium.version` | 4.54.0 | 4.55.0 |
| `smallrye.commons.version` | 2.22.1 | 2.22.2 |
| `smallrye.reactive.version` | 4.1.1 | 4.1.2 |
| `spring.version` | 7.1.0 | 7.1.1 |
| `velocity.engine.version` | 2.4.1 | 2.5 |
| `vertx.version` | 5.2.3 | 5.2.5 |
| `xz.version` | 1.12 | 1.13 |

## Selection and exceptions

- Use stable releases within the current major and preserve OpenTelemetry's existing alpha variants. All 97 frozen properties, the unused Maven JAR plugin pin and the local flatten plugin version remain unchanged. The Versions plugin advances to 2.26.0. No official Apache Maven plugin changed.
- [Jackson BOM 3.3.1](https://repo.maven.apache.org/maven2/tools/jackson/jackson-bom/3.3.1/jackson-bom-3.3.1.pom) specifies annotations 2.23. The effective Guiced Vert.x POM resolves all 64 managed Jackson 3 artifacts to 3.3.1. SnakeYAML Engine remains at 3.2, above the YAML module's 3.0.1 dependency.
- [SmallRye bindings 4.1.2](https://repo.maven.apache.org/maven2/io/smallrye/reactive/smallrye-mutiny-vertx-bindings-projects/4.1.2/smallrye-mutiny-vertx-bindings-projects-4.1.2.pom) use Mutiny 3.3.2 and Vert.x 5.2.3. Guiced manages Vert.x at 5.2.5.
- [Hibernate Reactive 5.1.0.CR4](https://repo.maven.apache.org/maven2/org/hibernate/reactive/hibernate-reactive-core/5.1.0.CR4/hibernate-reactive-core-5.1.0.CR4.pom) targets ORM 8.0.0.CR3 and Vert.x 5.2.4. Guiced uses Vert.x 5.2.5. Persistence remains 4.0.0-M8 and Hibernate Models remains 1.3.5.
- OpenTelemetry instrumentation 2.34.0-alpha still references the incubating configuration return type. The telemetry wrapper redirects those references to the stable 1.69.1 API and excludes the superseded interface and helpers. Remove the relocation and filter together when the instrumentation uses the stable type.
- Retain Kotlin for tooling compatibility, Groovy for packaging and Undertow for cross-artifact alignment. Keep Moditect 1.3.0.Final over the numerically equivalent 1.3.0. Do not downgrade properties when Central lacks their current version.
- Central returned no metadata for barcode4j-light and barbecue. The expanded scan also had metadata gaps for six local benchmark artifacts, three Core Profile TCK artifacts and jcip-annotations. Separate Vert.x pins in Activity Master and Entity Assist, Commercetools benchmark overrides and RESTEasy TCK versions remain independently managed.
- The following numeric properties have no active POM reference and remain unchanged. `maven-shade-transformers`, `aop.version`, `dropwizard.version`, `bcprov.15.version`, `bcprov.16.version`, `slf4j.log4j2.version`, `maven.hibernate.jpa.persistence.version`, `jakarta.com.sun.activation.version`, `jakarta.xml.jaxws.api.version`, `primefaces.version`, `qdox.version`, `jcache.api.version`, `mssql.driver.jdbc`, `logmanager.processor.version`, `jbosslog.version`, `junit.platform.version`, `selenium.jupiter.version`, `vertx.mutiny.version`.

## Local verification

- Maven 4.0.0-rc-7 on JDK 25 installed 132 projects with the guicedee-boms, services, guicedee and guicedee-native profiles and forced JAR creation. The broad build skipped tests and Javadoc.
- Passed 173 client tests, 20 focused Vert.x codec and JSON tests and one audit regression test. Packaged the persistence benchmark model and confirmed Hibernate enhancement on AuditEntry with javap.
- Compared upstream class entries against seven shaded JARs covering BSON, MongoDB core and reactive streams, OpenPDF, Reactor Core, CXF Core and Vert.x Kafka. All upstream base classes were present. Bytecode differences included Jakarta annotation and CXF XML schema relocations.
- Local audit results, the snapshot baseline, effective POM, wrapper comparisons and build logs are under `target/version-update-2026-12-18/`. Full integration and native executable tests were outside this run.

## Hibernate and telemetry verification

The single-key collection loader override remains necessary. With the original CR4 loader verified byte for byte in the wrapper, PostgreSQL bootstrap in `TestActivityMasterStatelessEnterprise` failed at `SimpleForeignKeyDescriptor.createKeyDomainResult` line 279. Reactive creates a new descriptor on each access, so the descriptor reading `associationKey.table()` has no initialized key. Retaining one descriptor per loader fixes the failure. Recheck with a clean wrapper build on the next upgrade.

The patched loader exposed a second failure when Reactive accessed `EmptyStatementInspector`. The ORM descriptor now exports the JDBC internal, audit and SQL insert packages specifically to Reactive. The packaged module descriptor covers the ORM packages referenced by the Reactive classes.

The 155-project install compiled the new versions with tests skipped. Following the wrapper fixes, 43 ORM tests, 2 Reactive tests, 8 telemetry tests, 25 persistence tests, 36 stateless enterprise tests and 7 geography tests passed. The PostgreSQL reset test logged a managed HTTP listener shutdown error after the Guice context stopped. Its assertions passed. Both native-image support modules compiled, and javap confirmed enhanced benchmark entities with ORM 8.0.0.CR3. Native executables were not rebuilt. Evidence is under `target/hibernate-28/`.
