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
