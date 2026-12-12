# VANTA MC — Engineering Plan

Status: bootstrap branch created; implementation has not started.

## Target

Develop VANTA MC as a PS4/Orbis Minecraft Java launcher based on this repository, targeting PS4 Pro with GoldHEN on firmware 13.51. The first deliverable is a reproducible, buildable launcher variant—not a promise of a ready-to-install PKG.

## Non-negotiable constraints

- Preserve the upstream launcher and its existing data layout unless a reviewed migration is added.
- Keep all VANTA changes on the `vanta-mc` branch until they are reviewed.
- Do not commit credentials, access tokens, private account data, SDK binaries, or generated PKGs.
- Do not bundle pirated Minecraft copies, accounts, or paid content. Users provide their own legitimate Minecraft: Java Edition account and game files.
- Do not claim PS4 compatibility, FPS gains, or a successful PKG until the relevant build and console tests have actually passed.
- Keep changes small and independently testable; retain a clear rollback path.

## Repository facts confirmed during bootstrap

- The project is a native PS4/Orbis launcher with a C launcher entry point and a separate Java application tree under `orbis-java-app/`.
- Build and packaging are driven by the repository's `orbis` CLI and pinned component repositories.
- The documented full build expects Linux x86_64, Python 3.12, host JDKs, LLVM/Clang, CMake, Ninja, .NET, PS4 SDK/toolchain inputs, and package tooling.
- GitHub Actions can provision the documented toolchain and build a package, but package validation alone does not prove it works on a physical PS4.
- Existing package identity and `/data/orbis-jdk` paths are compatibility-sensitive.

## Work sequence

### Phase 0 — Safe bootstrap
- Create and use the `vanta-mc` branch.
- Keep the `main` branch untouched.
- Record the build requirements and compatibility risks.

### Phase 1 — Source audit
- Map launcher UI, navigation, settings, instance management, Java runtime selection, graphics setup, and package assembly.
- Identify existing extension points before changing code.
- Inspect tests and CI workflows; establish a baseline.

### Phase 2 — VANTA foundation
- Define the VANTA branding and a minimal UI entry point using existing UI conventions.
- Add a feature/configuration boundary so VANTA-specific behavior can be disabled safely.
- Preserve account handling, instance storage, and existing worlds.

### Phase 3 — Functional integration
- Implement only features supported by the existing PS4 runtime and verified APIs.
- Add unit or integration tests for each changed subsystem.
- Avoid unsupported PC-only APIs and desktop-only dependencies in Orbis code.

### Phase 4 — Build and validation
- Run the repository's documented checks and GitHub Actions.
- Fix reproducible failures before expanding scope.
- Produce a PKG only after all required build and packaging checks pass.
- Mark physical-console testing separately from CI validation.

### Phase 5 — PS4 Pro testing and release
- Test installation, startup, sign-in, instance creation, game launch, controller navigation, logs, and world preservation on the target console.
- Record firmware, GoldHEN version, package hash, Minecraft version, loader, and observed results.
- Publish only a tested build, with known limitations stated.

## Current blockers and how they are handled

| Blocker | Safe response |
| --- | --- |
| No local Linux x86_64 build host confirmed | Use the repository's documented GitHub Actions workflow if permissions and required secrets are available. |
| SDK/toolchain or release credentials unavailable | Stop at the failing stage and report the exact missing dependency; never fabricate a build result. |
| PS4 hardware testing unavailable | Label the package as CI-built but console-unverified. |
| Feature requires unsupported native/graphics behavior | Prototype behind a feature flag and keep the stable path unchanged. |
| Regression in existing launcher behavior | Revert the isolated commit and add a regression test before retrying. |

## Immediate next tasks

1. Inventory the source tree and identify the actual UI framework and entry points.
2. Read the build/test workflows and determine which checks can run without secrets.
3. Establish a baseline CI result on this branch.
4. Propose the smallest VANTA UI change only after the source audit.
