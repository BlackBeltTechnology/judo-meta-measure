# AGENTS.md — `model/src/workflow`

MWE2 workflows that regenerate the measure model sources from the EMF genmodel.

| File | Purpose |
| --- | --- |
| `generateModel.mwe2` | Cleans `src-gen`, runs `EcoreGenerator` on `measure.genmodel`, then the helper, builder and runtime-model generators. Paths come from `rootPath`, `modelDir` and `javaGenPath`. `platformUri` is fixed to `hu.blackbelt.judo.meta.measure.model`. |
