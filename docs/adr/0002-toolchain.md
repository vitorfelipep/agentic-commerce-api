# ADR 0002 — Align the JVM build with Java 25

**Status** Accepted

## Context

The development machine has JDK 25. The Gradle runtime, compiler plugin and Spring release lines must overlap.

## Decision

Use Java 25 for the toolchain and JVM target, Kotlin JVM and Spring plugins 2.4.21, Spring Boot 4.2.0, Spring AI BOM 2.1.1 and Gradle Wrapper 9.7.0 with Kotlin DSL.

- [Spring AI 2.1](https://docs.spring.io/spring-ai/reference/getting-started.html) requires Boot 4.2.x.
- [Boot requirements](https://docs.spring.io/spring-boot/system-requirements.html) cover Java 25 and Gradle 9. [Boot dependency management](https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html) aligns Kotlin libraries at 2.4.21.
- [Gradle](https://docs.gradle.org/current/userguide/compatibility.html) runs on Java 25 from 9.1.0. The [Kotlin plugin matrix](https://kotlinlang.org/docs/gradle-configure-project.html) covers Gradle through 9.7.0 for Kotlin 2.4.21.

## Consequences

No global Kotlin or Gradle installation is required. Pin and verify the wrapper distribution checksum in phase 02. Prove compatibility with a clean build and an offline Spring context test before adding provider credentials. Recheck the linked matrices on upgrades.
