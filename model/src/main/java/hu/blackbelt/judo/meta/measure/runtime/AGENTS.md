# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/measure/runtime`

Runtime entry points for measure models: Epsilon script validation and XMI id helpers.

| File | Purpose |
| --- | --- |
| `MeasureEpsilonValidator.java` | Runs `measure.evl` on a `MeasureModel` with `measureUtils` injected. `validateMeasure` has a plain overload, one with expected errors and warnings, and one adding a `useCache` flag. `calculateMeasureValidationScriptURI` resolves `validations/` for jar and bundle URIs. Errors from `close` are swallowed. |
| `MeasureUtils.java` | Helpers `getId`, `setId`, `all`, `validateUniqueXmiids`. `validateUniqueXmiids` throws `IllegalStateException` when no `ResourceSet` is set. `getId` casts `eResource()` to `XMLResource`. |
