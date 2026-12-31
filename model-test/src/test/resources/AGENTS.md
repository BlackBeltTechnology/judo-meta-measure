# `model-test/src/test/resources` — Karaf provisioning for the model-test runs

| File | Purpose |
|---|---|
| `test-features.xml` | Karaf feature repository `judo-TEST` (schema `features/v1.5.0`) declaring one installable feature `test` v`1`: `wrap`, `shell`, `scr` as `prerequisite="true"`, then `osgi-utils`, `tinybundles`, `epsilon-runtime`. Every `<repository>` URL interpolates a POM property (`${epsilon-runtime-version}`, `${karaf-features-version}`), so the file only works resource-filtered. No CXF features: tests do not need them, Karaf 4.5 does not start with them. See change: karaf45-jakarta-runtime. |
