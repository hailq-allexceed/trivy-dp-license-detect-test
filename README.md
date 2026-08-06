# 15-has-setup-script

Root has a setup script (`security_dependencies_setup.sh` AND `.bat` — both
included since the manual test server's OS wasn't fixed at fixture-build
time; the actual feature only ever looks for ONE of them, matching
`process.platform` on the scanning server) AND a pnpm marker (missing
node_modules) that WOULD otherwise trigger an auto-detect action. Expected:
script wins absolutely — the system runs ONLY the script, no probe, no tool
check, no auto-detect action of any kind (script priority is unconditional,
verified edge case in the original spec).

Verify via server log: only the script's own echo line appears, NO
`runCommand: pnpm ...` log line.
