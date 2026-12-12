# VANTA MC — Engineering Plan

Status: PS4 architecture mapped; initial VANTA branding and source audit committed. No build or PS4 test is claimed.

## Target
Develop VANTA MC as a PS4/Orbis Minecraft Java launcher based on this repository, targeting PS4 Pro with GoldHEN on firmware 13.51. The first deliverable is a reproducible, buildable launcher variant—not a promise of a ready-to-install PKG.

## Non-negotiable constraints

- Preserve the upstream launcher and its existing data layout unless a reviewed migration is added.
- Keep all VANTA changes on the `vanta-mc` branch until they are reviewed.
- Do not commit credentials, access tokens, private account data, SDK binaries, or generated PKGs.
- Do not bundle pirated Minecraft copies, accounts, or paid content. Users provide their own legitimate Minecraft: Java Edition account and game files.
- Do not claim PS4 compatibility, FPS gains, or a successful PKG until the relevant build and console tests have actually passed.
- Keep changes small and independently testable; retain a clear rollback path.

## Confirmed repository map

- Native launcher/runner entry: `orbis-java-app/launcher.c`.
- Java runner bootstrap: `orbis-java-app/src/runner/Main.java`.
- Runner GPU/LWJGL code: `orbis-java-app/src/runner/gpu` and `orbis-java-app/src/runner/lwjgl`.
- Graphics integration/probe area: `graphics-probe/launcher`.
- Build orchestration: `./orbis` → `tools/cyrene.py`.
- Runner checks/package targets: `make -C orbis-java-app check` and `make -C orbis-java-app package`.
- Root CI currently runs the Python unit suite under `tools/tests` and `./orbis --help`.
- Full build prerequisites and pinned component model are documented in `docs/BUILDING.md`.

The detailed initial map and compatibility constraints are in [VANTA-SOURCE-AUDIT.md](VANTA-SOURCE-AUDIT.md). The PS4-specific architecture and delivery milestones are in [VANTA-PS4-ARCHITECTURE.md](VANTA-PS4-ARCHITECTURE.md).

## Work sequence

### Phase 0 — Safe bootstrap
- [x] Create and use the `vanta-mc` branch.
- [x] Keep the `main` branch untouched.
- [x] Record initial build requirements and compatibility risks.

### Phase 1 — Source audit
- [x] Identify the native runner entry, Java bootstrap, GPU/LWJGL areas and build orchestration.
- [x] Identify the existing host-test and lightweight CI entry points.
- [x] Locate the player-facing launcher UI entry and screen renderer (`graphics-probe/launcher/java/orbis/launcher/Launcher.java`, `LauncherScreen.java`).
- [ ] Trace settings persistence end-to-end. (next audit task)
- [ ] Inspect the latest branch CI run and establish a passing/failing baseline.

### Phase 2 — VANTA foundation
- [x] Apply initial VANTA branding to the window title, in-app header, and PS4 package display title.
- [ ] Review and replace the home-screen icon artwork.
- [ ] Add a disabled-by-default feature/configuration boundary.
- [ ] Preserve account handling, instance storage, and existing worlds.

### Phase 3 — Functional integration
- [ ] Implement only features supported by the existing PS4 runtime and verified APIs.
- [ ] Add tests for each changed subsystem.
- [ ] Avoid unsupported PC-only APIs and desktop-only dependencies in Orbis code.

### Phase 4 — Build and validation
- [ ] Run repository checks and GitHub Actions.
- [ ] Fix reproducible failures before expanding scope.
- [ ] Produce a PKG only after required build and packaging checks pass.
- [ ] Mark physical-console testing separately from CI validation.

### Phase 5 — PS4 Pro testing and release
- [ ] Test installation, startup, sign-in, instance creation, game launch, controller navigation, logs, and world preservation on the target console.
- [ ] Record firmware, GoldHEN version, package hash, Minecraft version, loader, and observed results.
- [ ] Publish only a tested build, with known limitations stated.

## Current blockers and handling

| Blocker | Handling |
| --- | --- |
| UI source seam not yet fully traced | Continue source audit; do not guess where to inject UI. |
| No local Linux x86_64 build host confirmed | Use documented GitHub Actions where permissions/secrets allow. |
| SDK/toolchain or release credentials unavailable | Stop at the failing stage and report the exact missing dependency. |
| PS4 hardware testing unavailable | Label artifacts CI-built but console-unverified. |
| Unsupported native/graphics behavior | Keep experiments isolated and disabled by default. |
| Regression in existing launcher behavior | Revert the isolated commit and add a regression test before retrying. |
