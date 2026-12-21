# Website dependency refresh, 20 December 2026

The Examples release audit checked 659 Maven POMs, 281 Versioner properties and
486 coordinates. No parsing errors or unresolved usages were reported. ZXing
Core 3.6.0 was the only newly available same-major candidate compared with
the previous December 20 audit. The Google BOM now manages 3.6.0 instead of
3.5.4. No other workspace POM directly declares this coordinate.

Maven Wrapper and global Maven both reported 4.0.0-rc-7. The wrapper installed
Versioner and GoogleBOM. A standalone consumer importing GoogleBOM resolved
the expected ZXing Core 3.6.0 JAR and passed a QR encode/decode round trip.
The subsequent website audit confirmed the Barbecue and Barcode4J Light
versions from Central directory listings.

The December 18 and 19 dispositions still apply to all other candidates,
local overrides, Javadoc-only and inactive properties. Apache Maven plugin
versions remain fixed. Kotlin, Groovy and Undertow retain their tooling,
packaging and coordinated compatibility pins. Jackson annotations follow
the Jackson BOM. Project and local flatten-plugin versions remain unchanged.

Local evidence is in DevSuite/target/version-update-examples-1220.

## Approved publication refresh

The 17:41 audit compared all 486 coordinates with the validated website run.
H2 was the only new stable candidate. Versioner now manages H2 2.6.260
(previously 2.5.252) through StandaloneBOM. All previously recorded pins
remain unchanged, including the official Maven plugins.

The Maven 4.0.0-rc-7 wrapper installed Versioner and StandaloneBOM.
Persistence resolved H2 2.6.260 in test scope. All seven EmbeddedReactiveResetTest
cases passed with no skips on the module path. An isolated writable Maven cache
and reactor output directory avoided a locked REST JAR and stale unshaded
telemetry output. The ZXing round trip passed again.

Evidence is in DevSuite/target/website-approved-refresh-20261220174103.

## Project browser publication check

The live audit of 659 POMs, 281 properties and 486 coordinates matched the
previous review after the H2 update to 2.6.260. There were no new upgrades,
parse errors or unresolved usages. Central directory listings confirmed the
single Barbecue and Barcode4J Light versions. The earlier retained pins and
local overrides still apply, including the Apache Maven plugins. Both Maven
launchers reported 4.0.0-rc-7. Evidence is in
`DevSuite/target/version-update-2026-12-20-examples/`.
