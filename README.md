# 06-gradle-with-lockfile

Gradle project that already self-committed a `gradle.lockfile` (simulates a
target owner who enabled `dependencyLocking` and ran `--write-locks`
themselves before this feature existed). Expected: no action needed from
auto-detect (already has a lockfile) — but Trivy SHOULD find the vulnerability
directly from `gradle.lockfile` this time (opposite of case 05).

NOTE: `gradle.lockfile` here is hand-authored (no Gradle binary on the fixture
build machine) — it lists only the 4 direct dependencies under
`compileClasspath,runtimeClasspath`, not the full transitive closure a real
`gradle dependencies --write-locks` run would produce. Sufficient to verify
Trivy can parse the format; not fully representative of a production lockfile.

Packages: log4j-core@2.14.1 (CVE-2021-44228), mysql-connector-java@8.0.28
(GPL-2.0-or-later), hibernate-core@5.6.15.Final (LGPL-2.1), ojdbc8@21.7.0.0
(Oracle FUTC).
