# Dependency refresh 2026-12-19

The live Guiced website pre-publication audit covered 685 POMs, 281 Versioner properties and 486 coordinates. It found no XML scan errors or unresolved property usages.

| Versioner property | Before | After |
|---|---|---|
| `amqp.client.version` | 5.38.0 | 5.39.0 |
| `protobuf.version` | 4.37.0 | 4.37.1 |

The review retained official Apache Maven plugins, Kotlin 2.1.21 for tooling compatibility, Groovy for packaging and Undertow for coordination across its artifacts. Major upgrades, Javadoc-only pins and local overrides remained separate. Central's directory listings confirmed the existing Barbecue and Barcode4J Light versions where metadata was absent. Existing special cases and inactive numeric properties remain documented in the December 18 refresh. The December 19 audit identifies `maven.jlink.version` and `maven.jar.version` as unmapped in the source scan. They are retained Maven plugin pins, and the website build checks the generated JLink version. `jackson.annotations.version` stays aligned with the Jackson BOM. The project version and local flatten plugin stay at 2.8.0-SNAPSHOT.

Maven 4.0.0-rc-7 installed Versioner, StandaloneBOM and GoogleBOM. The effective Vert.x RabbitMQ POM resolved both new versions. The RabbitMQ wrapper and Vert.x adapter passed verification, and the shaded wrapper contained all 585 upstream base classes. All 20 RabbitMQ tests passed with separate forks and the updated wrapper, including both broker-backed tests. A consumer importing GoogleBOM resolved Protobuf 4.37.1 and passed a wire-format round trip. The Firebase wrapper passed packaging verification with its independently managed Protobuf 4.33.6.

Evidence is under `DevSuite/target/version-update-2026-12-19-website/`.

## December 20 publication check

The fresh audit in `DevSuite/target/version-update-2026-12-20-website/` confirmed both updates across the same 486 coordinates. All other candidate versions and retained pins matched the previous review. The release worktree added one copy of the Website POM to the pre-push scan, with identical Lombok, MapStruct and ASM usages. No additional dependency changes were needed.
