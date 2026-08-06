# 01-npm-baseline

npm project with `package-lock.json` present. Expected: system takes no
action, `ToolRun.setupWarningMessage` stays null (silent success) — npm's
lockfile already embeds license fields (npm>=7), no install needed.

Packages: lodash@4.17.15 (CVE-2020-8203), mupdf@1.28.0 (AGPL-3.0),
webextension-polyfill@0.10.0 (MPL-2.0), saxon-js@2.7.0 (SEE LICENSE IN).
