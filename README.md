# 03-yarn-needs-install

Same as 02 but yarn: `yarn.lock` committed, `node_modules` absent. Expected:
system runs `yarn --cwd <path> install --ignore-scripts` automatically.

Packages: lodash@4.17.15 (CVE-2020-8203), mupdf@1.28.0 (AGPL-3.0),
webextension-polyfill@0.10.0 (MPL-2.0), saxon-js@2.7.0 (SEE LICENSE IN).

## Pre-action baseline

Pre-action Trivy scan (with node_modules absent): **0 license findings**
(confirmed 2026-08-07).
Manual test: After auto-install runs, re-run `trivy fs <path> --scanners license --format json`
and verify count increases (expected: ~4 licenses detected from the dependencies).
