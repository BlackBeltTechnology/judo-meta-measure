# AGENTS.md — `osgi-itest/src/test/java/hu/blackbelt/judo/meta/measure/osgi/itest`

Pax Exam OSGi integration tests for the measure model bundle.

| File | Purpose |
| --- | --- |
| `KarafFeatureProvider.java` | Karaf and Pax Exam helper, same shape as the Liquibase copy. Has no Zeta constants and installs no Zeta bundles. `getFreePort` drops the `IOException` cause. |
| `MeasureModelLoadITest.java` | Pax Exam test for the `northwind-measure` model. The bundle holds an empty measure model. `testModelValidation` runs `validateMeasure` (EVL). `testZetaValidation` runs the Java `MeasureValidator.validateMeasure` on the resource set. |
