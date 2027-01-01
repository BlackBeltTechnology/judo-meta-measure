# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/measure/validation`

Java-side measure validation: constraint names, the checked exception and the validator that runs the rule classes.

| File | Purpose |
| --- | --- |
| `MeasureConstraints.java` | Final class with constraint names (`NoCircularReferencesOfMeasureWithTerms`, `MeasureSymbolIsUnique`, `UnitSymbolIsUniqueInMeasure`), critique names, and `guard*` method names. `GUARD_UNIT_SYMBOL_IS_UNIQUE` is not used by any rule. |
| `MeasureValidationException.java` | Checked exception for failed measure validation. Default message is `Measure model validation failed`. Constructors take a message, a cause, or both. |
| `MeasureValidator.java` | `validateMeasure` runs `MeasureValidations` and `UnitValidations` through `ValidationRegistry`. It throws `MeasureValidationException` on ERROR results, unless the error counts match `expectedErrors` and, when given, the warning counts match `expectedWarnings`. WARNINGs never throw. Expected errors with zero actual errors do not throw. |
