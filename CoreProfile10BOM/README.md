# Guiced Jakarta Core Profile 10 BOM

For a [Jakarta Core Profile 10](https://jakarta.ee/specifications/coreprofile/10/) assembly, import `guiced.net:jakarta-core-profile-10-bom` at the Guiced runtime version before the general Guiced BOM in the application's `dependencyManagement`. Maven uses the first imported management entry when both BOMs manage a coordinate.

| API | Version |
| --- | --- |
| Jakarta Annotations | 2.1.1 |
| Jakarta CDI and CDI language model | 4.0.1 |
| Jakarta Interceptors | 2.1.0 |
| Jakarta Dependency Injection | 2.0.1 |
| Jakarta REST | 3.1.0 |
| Jakarta JSON Processing | 2.1.3 |
| Jakarta JSON Binding | 3.0.4 |
| Jakarta EL, used by the CDI API | 5.0.1 |

Use the individual API JARs on the runtime module path. The Jakarta platform aggregate contains the same packages and would give them a second owner. The Annotations JAR contains `jakarta.annotation.ManagedBean`, required by the Core Profile 10 signature baseline.

The Guiced JSON representation modules remain part of the assembly. JSON-P and JSON-B provider behavior is tracked in [Services #80](https://github.com/GuicedEE/Services/issues/80) and [Representations #1](https://github.com/GuicedEE/Representations/issues/1). The complete signature suite is tracked in [BOM #11](https://github.com/GuicedEE/BOM/issues/11).
