# AGENTS.md — process-history-model

> Global code style, Javadoc rules, environment config policy, and Git conventions
> are defined in the Global CLAUDE.md. This file covers only what
> is specific to this library.

## Build & Test Commands

```shell
# Full build: compile + unit tests
mvn verify

# Build without tests
mvn package -DskipTests

# Unit tests only
mvn test

# Run a single test class
mvn test -Dtest=NoopTest

# Run a single test method
mvn test -Dtest=NoopTest#shouldSuccess

# CycloneDX BOM generation
mvn cyclonedx:makeAggregateBom
```

> There are **no integration tests** in this project (`src/it/java/` does not exist).
> The `mvn failsafe:integration-test` command from the template is not applicable here.

## Architecture

Single-module Maven library (Spring Boot 4.1.x, Java 21). This library contains all common
DTO classes for process history microservices (`user-process-history-service-api`,
`user-process-history-service-publisher`). Consumers add it as a Maven dependency.

### Package structure

```
com.epam.digital.data.platform.bphistory.model
├── HistoryProcess                  # DTO for process instance history
└── HistoryTask                     # DTO for task/activity history
```

### Key patterns

- **DTO classes only**: `HistoryProcess` and `HistoryTask` are plain DTO classes with
  Jackson-serializable fields and proper `equals()`, `hashCode()`, and getters/setters.
- **Validation**: Fields marked with `@NotNull` use Jakarta validation API.
- **DateTime handling**: All temporal fields use `LocalDateTime` with ISO 8601 format
  (`yyyy-MM-dd'T'HH:mm:ss.SSS'Z'`).
- **No logic**: These are data model classes only — no business logic or Spring components.
- **No configuration**: This library requires no external configuration or auto-configuration.

## Code Style

### Language & toolchain
- Java 21, Spring Boot 4.1.x
- Uses Lombok (`@RequiredArgsConstructor`, `@Getter`, `@Setter`, `@NonNull`)
- Use `var` for local variables where the type is obvious from context

### Dependency injection
- **Constructor injection only** — prefer Lombok `@RequiredArgsConstructor` for simplicity
- Never use `@Autowired` field injection
- Annotate beans with `@Component`; use `@Configuration` + `@Bean` for infrastructure

### Logging
- Use SLF4J directly: `private final Logger log = LoggerFactory.getLogger(getClass());`
- For static contexts (utility/helper classes): `private static final Logger LOG = LoggerFactory.getLogger(Foo.class);`
- Instance loggers use `log` (lowercase); static loggers use `LOG` (UPPER_SNAKE_CASE)

### Imports & naming
- **Never** use fully qualified class names inline — always add an import
- Classes: `PascalCase`
- Methods and variables: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- Packages: `lowercase`

### Formatting
- Max line length: 120 characters
- Indentation: 2 spaces (no tabs)
- Follow Google Java Style Guide

### Javadoc
- Add Javadoc (`/** */`) to all public classes and public/package-private methods
- Include `@param`, `@return`, `@throws` tags where applicable
- Use `{@link}`, `{@code}` for references and inline code
- Use `//` only for short clarifying comments inside method bodies — never to describe
  what a class or method does

### Copyright header
Every new file must carry the Apache 2.0 license header (update year to current):
```java
/*
 * Copyright 2026 EPAM Systems.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     https://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
```

## Testing Conventions

- **Location**: `src/test/java/` — mirrors main source package structure
- **Naming**: `*Test.java`
- **Framework**: JUnit 5
- **Method naming**: `testXxx` or `shouldXxx` style (e.g., `shouldSuccess`)
- **Current state**: Minimal testing (only `NoopTest` for Jenkins CI pass)

### Coverage exclusions (Sonar)
The following are excluded from coverage enforcement and do not need tests:
- **All DTO classes** — no business logic in these data model classes

## Git Conventions

- Commit message format: `[TICKET-ID] Short description` (imperative, under 72 chars)
- Run `mvn verify` before committing
- Never create git worktrees
