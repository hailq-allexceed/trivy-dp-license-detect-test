# 18-no-lockfile-at-all

Gap case found during brainstorm review: only `package.json` exists — no
`package-lock.json`/`pnpm-lock.yaml`/`yarn.lock` at all. Detection code only
checks file NAMES (see ecosystem-profiles.ts), so this still matches the npm
profile (package.json alone) and is treated as no-op — silent, no action.

Purpose of this fixture: confirm that assumption AND separately judge whether
Trivy's actual license/vulnerability output quality degrades meaningfully
without any lockfile. If it does, that is a candidate follow-up spec-change,
not a bug in this feature.

Kết quả thực tế: 0 vulnerability, 0 license — kém (Trivy finds no vulnerabilities or licenses without a lockfile or node_modules; only package.json is insufficient for scanning)
