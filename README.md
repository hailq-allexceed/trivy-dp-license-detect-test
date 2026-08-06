# 14-no-ecosystem-detected

Neither root nor its one subdirectory (`notes/`) contain any recognized
ecosystem marker file. Expected: guidance warning shown (FR-7.7) — the exact
message content should mention: which script filename was searched for
(`security_dependencies_setup.sh`/`.bat`, OS-dependent), where to place it,
and an example. No action of any kind, Trivy still runs (with degraded
results, acceptable per spec philosophy — "hệ thống không biết trước target
có cần setup gì").
