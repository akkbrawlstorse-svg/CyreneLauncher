# VANTA Voxel — Free Original PS4 Sandbox

Status: concept and technical feasibility plan only. No playable game or PKG has been built.

## Important distinction

VANTA MC cannot become a free copy of Minecraft Java Edition merely by changing the launcher. Minecraft's game code, assets and entitlement checks are separate from the launcher. This project will not bypass Microsoft authentication, distribute Minecraft files, or reuse Minecraft code/assets.

The fully free alternative is an original voxel sandbox for PS4, developed under the VANTA name with original code, textures, sounds, UI and world-generation rules. It may take inspiration from the broad voxel-sandbox genre, but must not copy Minecraft's protected expression, branding, assets or source.

## First playable scope

1. Single-player creative mode.
2. Chunked voxel terrain with a small original block palette.
3. First-person camera and PS4 controller input.
4. Place and remove blocks.
5. Save/load a local world.
6. Basic terrain generation with a fixed seed.
7. Pause/settings screen and clear performance limits.

Survival mechanics, crafting, mobs, multiplayer, mod loaders and large worlds are out of scope until the first playable build is stable.

## Technical investigation

- Confirm whether the current PS4 Java runtime can host a separate original game module without depending on Minecraft classes or assets.
- Inspect existing renderer, input bridge, filesystem and packaging interfaces before selecting an implementation.
- Prefer the smallest prototype that can draw a scene, read controller input and save a test world.
- Measure memory, frame pacing and chunk load cost on real PS4 hardware. Do not promise FPS before testing.
- Keep all VANTA changes on branch `vanta-mc`; do not alter `main`.

## Build and test constraints

The current repository's documented build requires a Linux x86_64 host, Python 3.12, JDKs, LLVM/Clang, CMake, Ninja, .NET and PS4 SDK/toolchain inputs. A GitHub commit is not a compiled PKG. A package is not console-validated until installed and tested on physical hardware.

## Acceptance criteria for a first prototype

- Starts as a distinct VANTA application on supported PS4 firmware.
- Renders an original voxel test world.
- Controller can move the camera and place/remove a block.
- World can be saved, closed and loaded again.
- No Minecraft binaries, assets, accounts or authentication bypass are present.
- Build logs, package checksum and physical-console test results are recorded separately.
