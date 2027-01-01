# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/measure/validation/rules`

Validation rule classes for `Measure` and `Unit`, annotated for the zeta validation framework.

| File | Purpose |
| --- | --- |
| `MeasureValidations.java` | Rules under `@ValidationContext(Measure.class)`: `noCircularReferencesOfMeasureWithTerms` and `measureSymbolIsUnique` (errors), `baseUnitShouldBeDefined` and `measureNameIsUnique` (critiques). Guards `guardNoCircularReferencesOfMeasureWithTerms` and `guardMeasureSymbolIsUnique` return `boolean`. |
| `UnitValidations.java` | Rules under `@ValidationContext(Unit.class)`: `unitSymbolIsUniqueInMeasure` (error, guarded by `guardUnitSymbolIsUniqueInMeasure`), `unitNameIsUnique` and `unitSymbolIsUnique` (critiques). Pass when no containing measure (`unitSymbolIsUniqueInMeasure`, `unitNameIsUnique`) or empty symbol (`unitSymbolIsUnique`). |
