# 09-dotnet-with-lock

.NET project with `packages.lock.json` already present (generated via
`dotnet restore --use-lock-file`). Expected: no action, no warning.

Packages: log4net@2.0.8 (CVE-2018-1285 / GHSA-2cwj-8chv-9pp9 / GHSA-4f7c-pmjv-c25w),
MySql.Data@8.0.31 (GPL-2.0), FFmpeg.Nightly.LGPL@20200831.1.0 (LGPL-2.1-or-later),
Aspose.Cells@26.7.0 (commercial EULA).
