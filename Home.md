`a5vk` is a Vulkan driver for the Qualcomm Adreno 508 in the Sonim XP8, written in Rust for mainline Linux. The code is in the [repository](https://github.com/OpenHATOS/xp8-vulkan); prebuilt runtimes are on the [releases page](https://github.com/OpenHATOS/xp8-vulkan/releases).

**Status:** experimental. The driver runs an Iced shell and wgpu test programs on the phone. It does not pass the Vulkan conformance suite. A 3D game frame measures 366 ms (2.7 fps); the current work is to reach 30 fps.

These pages are copies of documents in the repository, taken at commit `c344e72`. The repository files are the source. Some documents were written in a private development repository; references to files that are not published appear as plain text.

## Design

- **[Design OpenBuild at 30 fps](Design-OpenBuild-at-30-fps)**: Goals, measurements and the ordered list of work to make a 3D game playable at 30 fps. Start here for current work.

## Research

- **[Survey of comparable drivers](Survey-of-comparable-drivers)**: What Mesa's Freedreno, Turnip, v3dv and PanVK do for performance, compatibility, stability and tracing, and what a5vk adopts.
- **[Adreno 508 Vulkan research](Adreno-508-Vulkan-research)**: The first research: why no existing Vulkan driver covers the Adreno 508, and the options.

## Plans

- **[Driver plan and milestone log](Driver-plan-and-milestone-log)**: The original plan for the Rust driver and a log of each milestone as it was reached.
- **[Plan baseline and GPU clears](Plan-baseline-and-GPU-clears)**: Finished plan: the measured baseline and moving attachment clears to the GPU.

## Guides

- **[Build install and rollback](Build-install-and-rollback)**: Cross-build, package, install on a running phone, and roll back.
- **[Debugging](Debugging)**: Driver selection, debug switches, the span profiler and how to read faults.

## Test results

- **[Conformance findings](Conformance-findings)**: Vulkan conformance suite results and the faults found through them.
- **[Iced shell qualification](Iced-shell-qualification)**: The tests that qualified the driver for the Iced shell.
- **[Evidence index](Evidence-index)**: Index of the recorded test runs kept in the repository.
- **[Evidence op profile 2026 12 21](Evidence-op-profile-2026-12-21)**: First span profile of the game frame (721 ms).
- **[Evidence baseline 2026 12 21](Evidence-baseline-2026-12-21)**: Three baseline runs, including the GPU governor test.
- **[Evidence GPU clears 2026 12 21](Evidence-GPU-clears-2026-12-21)**: Before and after moving clears to the GPU (366 ms).
