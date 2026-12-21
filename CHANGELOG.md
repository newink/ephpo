# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
From 1.0.0 on, the public API stays compatible within a major line; anything
that removes or narrows it waits for the next major, as stated in
[RELEASING.md](RELEASING.md).

## [Unreleased]

## [1.0.6] - 2026-12-21

### Changed

- Updated Maven to 3.10.3 and Surefire and Failsafe to 3.7.0. The public API
  and port reservation behavior are unchanged.
- Updated GitHub Actions for CodeQL.

## [1.0.5] - 2026-12-07

### Changed

- Built and tested against JUnit 5.14.5. JUnit stays a provided dependency,
  so projects keep the JUnit version they declare. The public API and port
  reservation behavior are unchanged.
- Updated GitHub Actions for Java setup and CodeQL.

## [1.0.4] - 2026-11-23

### Changed

- Updated Maven to 3.10.2 and Qulice to 0.36.1. The public API and port
  reservation behavior are unchanged.
- Updated GitHub Actions for Java setup and CodeQL.

## [1.0.3] - 2026-11-09

### Changed

- Updated JaCoCo to 0.8.16. The public API and port reservation behavior
  are unchanged.

## [1.0.2] - 2026-10-31

### Changed

- Updated Maven to 3.10.0, Surefire and Failsafe to 3.6.1, Qulice to 0.36.0,
  and the Central publishing plugin to 0.12.0. Javadoc blocks now leave an
  empty line before the first tag, as Qulice 0.36.0 requires. The public API
  and port reservation behavior are unchanged.
- Updated GitHub Actions, including CodeQL.

## [1.0.1] - 2026-10-02

### Changed

- Updated Maven Compiler to 3.16.0, Surefire and Failsafe to 3.6.0,
  and Qulice to 0.35.1. Moved the shared registry channel into its own class,
  converted private-method Javadoc to ordinary comments, and inlined
  constants used once. The public API and port reservation behavior are
  unchanged.
- Updated GitHub Actions for Java setup, coverage uploads, and CodeQL.
- Rewrote the README with examples for JUnit and the reservation API,
  test JVM settings, and the shared registry requirement. Updated
  CONTRIBUTING.md to match the new Qulice rules.

## [1.0.0] - 2026-08-05

### Changed

- The public API is declared stable. It is unchanged from 0.1.1, so this
  release only turns the promise about it into a major number: nothing already
  published is removed or narrowed before 2.0.0.
- JUnit moved to 5.14.4 and is now managed through `junit-bom`, so one version
  covers every Jupiter and Platform artifact. The 5.x line is the last one that
  keeps the Java 11 baseline this library promises; JUnit 6 requires Java 17,
  so Dependabot is told to skip major JUnit updates until the baseline moves.

### Deprecated

- `Pool.SINGLETON` stays deprecated, but its removal moves from 0.2.0 to
  2.0.0. A stable major line cannot drop what it publishes, so the constant
  outlives the plan announced in 0.1.1.

### Fixed

- Reservations parked in the JUnit store are released by every engine from
  5.1 onwards. They used to implement only `CloseableResource`, deprecated in
  JUnit 5.13, which made engines from that version on log a warning about it;
  they now implement `AutoCloseable` as well.

## [0.1.1] - 2026-08-05

### Added

- `@API` stability annotations on every public type, so tools and users can
  tell what is stable.
- `Automatic-Module-Name: codes.ivanov.ephpo`, making the jar usable as a
  named automatic module on the module path.
- A reproducible `project.build.outputTimestamp`, so identical sources produce
  a byte-identical jar.
- An `ExtensionConfigurationException` when an `@Ephemeral` field is injected
  into a concurrent `PER_CLASS` test instance, where one instance is shared by
  threads and the field cannot hold a per-invocation port. Parameter
  injection, `PER_METHOD`, and `@Execution(SAME_THREAD)` are unaffected.
- Documentation of `ephpo.range` and `ephpo.timeout` for Maven and Gradle, of
  the parallel-execution contract, and of the registry file.

### Changed

- `Ports` is now an envelope composing `Patient`, `Bindable`, `Candidates`,
  and `Registry`. Behaviour and the public API are unchanged.
- The coverage gate runs on Java 11, 17, 21, and 25 instead of Java 11 alone.

### Deprecated

- `Pool.SINGLETON`. A pool holds no state worth sharing, so construct `Ports`
  where you need it. Scheduled for removal in 0.2.0.

### Fixed

- Releasing one reservation no longer releases the ports other reservations
  hold in the same JVM. POSIX drops every lock a process holds on a file as
  soon as that process closes any descriptor for it, so all reservations now
  share one reference-counted channel per registry file, closed only with the
  last of them.

## [0.1.0] - 2026-08-04

### Added

- Initial release: cross-process TCP port reservations for JUnit 5.
- `@Ephemeral` injection of `int` and `Integer` parameters and instance
  fields, through the `EphemeralResolver` extension, registered explicitly or
  auto-detected through the ServiceLoader.
- The `Pool`, `Ports`, and `Reservation` API for use outside JUnit.
- Host-wide coordination through byte-range locks in a single registry file
  under `${java.io.tmpdir}/ephpo`, with every candidate verified bindable on
  every local interface before it is handed out.
- `ephpo.range` and `ephpo.timeout` system properties, defaulting to
  `20000-29999` and `4000` milliseconds.
- `NoFreePortException` with actionable diagnostics when a range is exhausted.

[Unreleased]: https://github.com/newink/ephpo/compare/v1.0.6...HEAD
[1.0.6]: https://github.com/newink/ephpo/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/newink/ephpo/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/newink/ephpo/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/newink/ephpo/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/newink/ephpo/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/newink/ephpo/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/newink/ephpo/compare/v0.1.1...v1.0.0
[0.1.1]: https://github.com/newink/ephpo/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/newink/ephpo/releases/tag/v0.1.0
