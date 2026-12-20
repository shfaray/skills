---
name: gradle-precedence
description: |
  Routing patch for gradle-run, gradle-best-practices and gradle-wrapper-upgrade, whose triggers overlap on "check my build", "lint", "gradle" and "wrapper". Read this before any of them so the wrong skill does not lock the session into the wrong execution model.
  Триггеры: gradle, gradlew, билд падает, check my build, audit gradle, lint my build, upgrade the wrapper, gradle version.
---

# Gradle precedence (patch)

Three Gradle skills disagree about who may run Gradle and how. This file
decides; the named skill still owns the detail.

## Ownership

| Request | Load | Gradle execution |
|---|---|---|
| Audit / best practices / "check my build" / "lint my build files" | `gradle-best-practices` | none: read files, report findings |
| Upgrade or bump the wrapper, `distributionUrl`, Gradle version | `gradle-wrapper-upgrade` | allowed directly (`./gradlew wrapper`, `curl`) |
| Run a build, test or task; diagnose a failure; recover a run | `gradle-run` | only through `scripts/gradle_run.py` |

## Conflict rulings

1. `gradle-best-practices` never runs Gradle. If a finding needs verification,
   finish the audit, then hand the run to `gradle-run`.
2. `gradle-wrapper-upgrade` is exempt from `gradle-run`'s wrapper mandate. Its
   `./gradlew wrapper` and `curl` commands run directly; do not route them
   through `gradle_run.py`.
3. `gradle-run` owns every other invocation, including `--version`, `tasks`,
   `help` and IDE-style syncs.
4. `gradle-best-practices` "never block on a question" does not override
   `gradle-run`'s single-owner and recovery rules. During an unattended audit,
   choose the default and record it; during a run, follow `gradle-run` exactly.
5. "Check my build" alone means the audit. "The build is broken" or "this task
   fails" means `gradle-run`.
