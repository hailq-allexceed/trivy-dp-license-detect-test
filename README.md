# 13-polyglot-single-dir

Single directory matches BOTH the pnpm profile (`pnpm-lock.yaml`, missing
`node_modules`) AND the Maven profile (`pom.xml`) at once. Expected: both
profiles processed independently, no mutual exclusion — `pnpm install
--ignore-scripts` runs (pnpm needs it), Maven does nothing (never needs
action). `detectedEcosystems` in the confirm-flow response should list both.

Packages: lodash@4.17.15 (CVE-2020-8203, pnpm) + log4j-core@2.14.1
(CVE-2021-44228, Maven).
