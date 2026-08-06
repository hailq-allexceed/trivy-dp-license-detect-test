# 05-gradle-no-lockfile

Gradle project — `build.gradle` present, NO `dependencyLocking` declared, no
`gradle.lockfile`. Expected: Gradle profile detected (shows up in
`detectedEcosystems`) but no action ever runs (no-op profile, per Task 0 spike
in the original feature plan — `--write-locks` cannot safely self-enable
locking). Trivy should return ZERO vulnerability results for this ecosystem —
a known, accepted limitation, not a bug.

Packages declared (not resolvable by Trivy without a lockfile): log4j-core@2.14.1
(CVE-2021-44228), mysql-connector-java@8.0.28 (GPL-2.0-or-later), hibernate-core@5.6.15.Final
(LGPL-2.1), ojdbc8@21.7.0.0 (Oracle FUTC).
