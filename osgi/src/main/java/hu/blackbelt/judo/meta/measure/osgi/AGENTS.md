# AGENTS.md — `osgi/src/main/java/hu/blackbelt/judo/meta/measure/osgi`

OSGi declarative service that loads measure models from bundles and publishes them as services.

| File | Purpose |
| --- | --- |
| `MeasureModelBundleTracker.java` | OSGi component reading the `Measure-Models` bundle header and registering each `MeasureModel` service. Uses `MeasureRegisterCallback` and `MeasureUnregisterCallback`. Structure matches the Liquibase tracker. |
