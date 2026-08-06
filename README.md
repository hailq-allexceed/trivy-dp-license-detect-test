# 02-pnpm-needs-install

pnpm project with `pnpm-lock.yaml` committed but `node_modules` intentionally
absent (simulates "just cloned, never installed"). Expected: system runs
`pnpm --dir <path> install --ignore-scripts` automatically before Trivy scans
— pnpm-lock.yaml has no `license` field, Trivy needs real node_modules to read
license metadata for this ecosystem (verified empirically in the original
feature's Q4 research).

Packages: lodash@4.17.15 (CVE-2020-8203), mupdf@1.28.0 (AGPL-3.0),
webextension-polyfill@0.10.0 (MPL-2.0), saxon-js@2.7.0 (SEE LICENSE IN).

## Pre-action baseline

Pre-action Trivy scan (with node_modules absent): **0 license findings**
(confirmed 2026-08-07).
Manual test: After auto-install runs, re-run `trivy fs <path> --scanners license --format json`
and verify count increases (expected: ~4 licenses detected from the dependencies).
