# VANTA MC — Initial Source Audit

Date: 2026-12-13
Branch: `vanta-mc`
Status: initial repository map; no runtime or console validation claimed.

## Confirmed architecture

- The repository is a PS4/Orbis Minecraft Java launcher, not a blank launcher template.
- The player-facing launcher and its build orchestration are distinct from the Java runner package.
- `orbis-java-app/launcher.c` is a substantial native launcher/runner entry point.
- `orbis-java-app/src/runner/Main.java` is the Java runner bootstrap.
- The runner has separate GPU/LWJGL packages under `orbis-java-app/src/runner/gpu` and `orbis-java-app/src/runner/lwjgl`.
- `graphics-probe/launcher` contains the launcher-side graphics integration/probe work; inspect this before changing rendering behavior.
- `orbis` delegates to `tools/cyrene.py`. The CLI supports separate bootstrap, launcher, native, assets, seal, package, and export steps.
- `orbis-java-app/Makefile` provides the runner package/check targets.
- Existing host tests live under `orbis-java-app/tests`; the root CI workflow currently runs `python3 -m unittest discover -s tools/tests -v` and `./orbis --help`.

## Compatibility constraints

- Keep the existing application identity and `/data/orbis-jdk` storage layout stable.
- The runner package is Java 17 based; newer Minecraft versions select separately installed Java 21/25 runtimes.
- The runner's GPU mode is explicitly constrained by a tested LWJGL profile. The current documentation names Minecraft 1.18.2 / LWJGL 3.2.2 as the registered profile and warns that metadata resolution alone does not prove game execution.
- Native graphics, SDL, OpenAL, Mesa, LWJGL and JDK components are pinned/released separately. Do not casually bump component revisions or replace native libraries.
- The documented full build needs Linux x86_64, Python 3.12, host JDKs, LLVM/Clang, CMake, Ninja, .NET, PS4 SDK/toolchain inputs and package tooling.
- GitHub CI/package validation cannot replace testing on a physical PS4 Pro.

## Safe implementation order

1. Map the actual launcher UI source and its build target; do not confuse the runner bootstrap with the launcher UI.
2. Trace settings persistence and instance launch flow before adding a VANTA setting.
3. Add a disabled-by-default VANTA feature boundary using existing configuration conventions.
4. Add isolated host tests for parsing/defaults and verify existing data paths remain untouched.
5. Run the lightweight CI checks first. Run the full package workflow only when required repository secrets and toolchain inputs are available.
6. Label all FPS expectations as unmeasured until tested on the target PS4 Pro with a recorded game version, render distance, resolution and world.

## First implementation patch

- The player-facing application is implemented in `graphics-probe/launcher/java/orbis/launcher/`; `Launcher.java` starts the screen and `LauncherScreen.java` owns the rendered interface.
- The initial VANTA identity now appears in the GLFW window title and top navigation header through one shared `APP_NAME` constant.
- `orbis-java-app/Makefile` now sets the PS4 package display title to `VANTA MC`; title ID and content ID are intentionally unchanged for compatibility.
- `LauncherLogicTest` asserts the shared product name. The Java launcher host test has not yet been run in this environment.

## Findings that block a responsible code patch

- The precise player-facing UI source entry point and its extension conventions have not yet been traced end-to-end.
- No baseline CI run has yet been inspected for this branch.
- No physical PS4 Pro test environment is available through this repository connection.

## Next concrete task

Inspect the launcher UI directory and the relevant build target, then identify the smallest reversible UI/configuration seam. Do not alter the runner, graphics libraries, memory allocation, or package identity as a speculative optimization.
