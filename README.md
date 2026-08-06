# 04-maven-baseline

Maven project — `pom.xml` only, no `mvn install`/build ever run (not needed;
Trivy reads `pom.xml` directly, verified in Q4 of the original spec-change).
Expected: no action, no warning.

Packages: log4j-core@2.14.1 (CVE-2021-44228 Log4Shell), mysql-connector-java@8.0.28
(GPL-2.0-or-later+FOSS exception), hibernate-core@5.6.15.Final (LGPL-2.1),
ojdbc8@21.7.0.0 (Oracle FUTC, non-SPDX).
