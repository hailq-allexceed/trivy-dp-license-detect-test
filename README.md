# 12-root-shadows-subdir

Root is an npm workspace root (`package.json` + `package-lock.json`) that ALSO
matches `packages/foo/` as a subdirectory with its own `package.json`.
Expected: detection algorithm processes ONLY the root — `packages/foo/` is
completely ignored (per spec: "root match ≥1 profile → không xét subdirectory").
Verify via server logs/warning content: nothing should mention `packages/foo`.

Root packages: lodash@4.17.15 (CVE-2020-8203), mupdf@1.28.0 (AGPL-3.0),
webextension-polyfill@0.10.0 (MPL-2.0), saxon-js@2.7.0 (SEE LICENSE IN).
