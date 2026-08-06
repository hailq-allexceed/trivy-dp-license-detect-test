# 19-gradle-locking-declared-no-lockfile

Gap case found during brainstorm review. `build.gradle` DOES declare
`dependencyLocking { lockAllConfigurations() }`, but `gradle.lockfile` was
never generated/committed. Detection code never reads `build.gradle` content
(only checks the filename exists), so behavior TODAY is identical to case 05:
no action, Trivy finds 0 vulnerabilities.

Why this fixture is still worth keeping: per the Task 0 spike in the original
plan, `gradlew dependencies --write-locks` WOULD succeed here (unlike case 05)
because `dependencyLocking` is already declared — this is exactly the
state a future Gradle-support upgrade would need to detect and act on. Keep
this fixture ready for when that upgrade lands.

Packages declared (not resolvable by Trivy without a lockfile): log4j-core@2.14.1
(CVE-2021-44228), mysql-connector-java@8.0.28 (GPL-2.0-or-later), hibernate-core@5.6.15.Final
(LGPL-2.1), ojdbc8@21.7.0.0 (Oracle FUTC).
