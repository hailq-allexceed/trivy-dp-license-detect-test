# 17-postinstall-script-blocked

Local `file:` dependency `evil-pkg` has a `postinstall` script that writes
`POSTINSTALL_RAN.txt` inside its own installed directory. Expected: the real
auto-detect action (`pnpm install --ignore-scripts`) installs `evil-pkg` but
does NOT execute its `postinstall` — verify
`node_modules/evil-pkg/POSTINSTALL_RAN.txt` is absent after the scan action
completes. Security check: confirms `--ignore-scripts` has real effect, not
just present in the command string.
