---
targets: ["*"]
description: "Java conventions"
globs: ["**/*.java", "**/*.gradle"]
---
# Java

- Java 21, Gradle through the wrapper (`./gradlew`), JUnit 5.
- Name unit tests `*Test.java`, under `src/test/java`.
- Log through SLF4J; Logback is a runtime-only dependency.
- Inject time through a `Clock` rather than calling the system clock directly, so time-dependent
  code is testable.
- Never weaken, skip or delete tests to make a build pass. If a test is wrong, say so instead of
  changing it.
- Never edit build output: `build/`, `bin/`, `.gradle/`.
