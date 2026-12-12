# VANTA MC — PS4 Architecture and Delivery Plan

Status: architecture mapped from the current `vanta-mc` source branch. This document is a plan, not a claim that a new PKG has been built or tested.

## Product definition

VANTA MC is a distinct PS4/Orbis-branded launcher project built on the existing open-source Cyrene launcher/runtime foundation. It targets PS4 and PS4 Pro, not Android. Its own identity, UI decisions, configuration and release process must remain separate from upstream changes.

The project does not bundle Minecraft game files or accounts and does not bypass Microsoft authentication or ownership checks. Offline profile metadata can be created, selected and persisted without Microsoft sign-in; issuing an offline session and preparing a game launch still require a saved Microsoft account that owns Minecraft: Java Edition.

## Existing architecture confirmed in source

| Layer | Current source | Responsibility |
| --- | --- | --- |
| PS4 native entry and JNI runner | `orbis-java-app/launcher.c` | Starts the Java runtime and bridges Orbis services |
| Java runner | `orbis-java-app/src/runner` | Runtime bootstrap, GPU and LWJGL integration |
| Launcher entry | `graphics-probe/launcher/java/orbis/launcher/Launcher.java` | Recovers pending work, resolves launch requests, refreshes account session, starts game |
| Main launcher UI | `graphics-probe/launcher/java/orbis/launcher/LauncherScreen.java` | Instances, versions, mods, account, settings and browsing screens |
| Account handling | `graphics-probe/launcher/java/orbis/launcher/AccountStore.java` and Microsoft auth classes | Stores account metadata and protected refresh credentials; offline profile metadata can be created and selected without Microsoft sign-in, but issuing an offline session and preparing a game launch still require a saved Microsoft account that owns Minecraft: Java Edition |
| Version management | `graphics-probe/launcher/java/orbis/launcher/VersionStore.java` | Downloads and installs supported Minecraft versions and loader profiles |
| Instance/configuration | `InstanceStore.java`, `LauncherConfig.java` | Per-instance game directories, settings and runtime selection |
| Build/package | `./orbis`, `tools/cyrene.py`, `orbis-java-app/Makefile` | Builds launcher/runtime components and assembles a PS4 PKG |

## Platform constraints

- Target: PS4 / PS4 Pro (Orbis), with firmware and GoldHEN compatibility to be validated on hardware.
- The current build requires a Linux x86_64 build host and a specific set of JDK, LLVM/Clang, .NET, SDK and packaging inputs. A phone-only workflow cannot compile this project locally.
- A successful GitHub source commit is not a successful build. CI, PKG validation and physical-console tests must be reported separately.
- Memory, graphics, controller input, filesystem behavior and supported Java/Minecraft versions must be measured on the console. Do not promise desktop parity or a fixed FPS target.
- Preserve existing title ID, data paths and world data unless a migration is designed, tested and documented.

## Delivery milestones

### M0 — Baseline and safe branch
- Keep all VANTA work on `vanta-mc`; do not change `main`.
- Record source ownership, build prerequisites and test entry points.
- Establish CI baseline before functional changes.

### M1 — Product identity
- VANTA MC branding in the window, main screen and package display title.
- Review icon/artwork and remaining visible upstream branding.
- Add a VANTA-specific version/about screen only after the UI extension point is verified.

### M2 — Launch reliability
- Trace and test instance selection, launch request recovery, account refresh, failure rollback and log handling.
- Preserve credential redaction and the ownership gate for installation, offline-session issuance and game launch. Offline profile metadata is independent of Microsoft sign-in, like a local identity manager; it does not grant game entitlement.
- Test controller, keyboard and mouse navigation on console.

### M3 — Game and mod compatibility
- Verify supported Minecraft/Java combinations against the shipped Orbis runtimes.
- Verify Fabric/Quilt/Forge/NeoForge individually; do not expose a loader/version combination until tested.
- Audit mod compatibility and installation safety. No PC-only APIs are assumed to work on Orbis.

### M4 — Performance and stability
- Measure startup time, memory use, frame pacing, thermal behavior and world-load stability on PS4 and PS4 Pro.
- Change JVM defaults only with repeatable measurements and regression tests.
- Keep experimental graphics options disabled until validated.

### M5 — Release
- Build and validate a reproducible PKG in CI.
- Publish checksums, exact source commit, firmware/runtime matrix and known limitations.
- Mark console validation explicitly; do not label a CI-only artifact as console-tested.

## Immediate next engineering tasks

1. Inspect the branch's current GitHub Actions workflows and obtain a baseline run.
2. Trace settings persistence and test coverage end-to-end.
3. Audit visible product branding and app icon assets.
4. Make one isolated, test-backed UI change at a time.
5. Attempt a full build only when the workflow's required secrets and pinned dependencies are available.

## Explicit non-goals

- No bundled Minecraft binaries, paid content, accounts or third-party copyrighted assets.
- No Microsoft authentication or entitlement bypass.
- No claims of a ready-to-install PKG, working game launch, specific FPS or firmware compatibility without corresponding test evidence.
