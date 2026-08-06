# 16-action-fails-bad-dependency

`package.json` declares `totally-fake-nonexistent-pkg-xyz@99.99.99` — a
version that does not exist on the npm registry. `pnpm-lock.yaml` predates
this addition (stale), so `node_modules` is absent → detection still says
"needs action". Expected: the real auto-detect action
(`pnpm install --ignore-scripts`) fails when it runs for real → warning
"action lỗi" (actionFailedWarningLine), DISTINCT in content from the "thiếu
tool" warning. Overall scan action should still finish `success`/`failed`
normally — this must not crash the whole scan.
