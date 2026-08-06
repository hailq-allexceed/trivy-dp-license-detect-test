# 10-dotnet-missing-lock

.NET project — `.csproj` only, `packages.lock.json` intentionally missing.
Expected: system runs `dotnet restore --use-lock-file` automatically in the
workspace clone (does NOT modify this fixture's own `.csproj` — verified
non-mutating in the original feature's Q4 research).

Packages: same 4 as `09-dotnet-with-lock`.
