# 11-monorepo-two-level

Mirrors the exact structure of the `security-check` repo this feature was
built for: root has no ecosystem marker of its own, `backend/` and
`frontend/` are each independently-detectable subdirectories. Expected: BOTH
subdirectories detected and processed independently (2 separate install
commands), root itself contributes nothing to detection.

`backend/` = pnpm, missing node_modules → `pnpm install --ignore-scripts` expected.
`frontend/` = yarn, missing node_modules → `yarn install --ignore-scripts` expected.
