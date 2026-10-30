# Build and installation

## Requirements

- C++20 compiler, CMake 3.25 or newer, Ninja, and Git.
- For Windows Vulkan builds: Visual Studio 2022 or newer with **Desktop development with C++**, using an **x64 Developer PowerShell** or **x64 Native Tools Command Prompt**.
- Vulkan SDK **1.4.363.0**, including the optional **SDL** and **Vulkan Memory Allocator (VMA)** components. The SDL installer component is named `com.lunarg.vulkan.sdl2`, but this bundle provides the SDL3 files used by RealRHI.

The SDK supplies Vulkan/SPIR-V headers, Slang, SDL3, and VMA. Configuration validates dependencies and runs a CPU-only Slang probe for `spvDescriptorHeapEXT` before fetching Volk. Normal configuration does not download the SDK.

## Windows backend build

From an x64 developer shell:

```powershell
git clone https://github.com/Andthehand/RealRHI.git
Set-Location RealRHI
$env:VULKAN_SDK = 'C:\VulkanSDK\1.4.363.0'
cmake --preset windows-release
cmake --build --preset windows-release
ctest --preset windows-release-cpu
```

`windows-release` selects `RelWithDebInfo`. Use the matching `windows-debug` configure, build, and test presets for Debug. Build directories are separate under `out/build/`. Windows presets add the SDK's `Bin` directory to `PATH`.

To run the complete Release suite on a compatible device:

```powershell
ctest --preset windows-release
```

## SDK-independent build

These commands build the core interfaces and graph library and run their two test executables. They need no Vulkan SDK, Slang, SDL, VMA, GPU, or dependency fetch:

```sh
cmake --preset cpu
cmake --build --preset cpu
ctest --preset cpu
```

Use an x64 developer shell on Windows or a C++20 compiler on Linux. This configuration excludes the Vulkan library and examples; it does not demonstrate Linux support for the full backend.

## Configuration options

| Option | Default in CMake | Purpose |
| --- | --- | --- |
| `REALRHI_BUILD_VULKAN` | `ON` | Build the Vulkan backend |
| `BUILD_EXAMPLES` | Same as backend option | Build examples; requires Vulkan |
| `REALRHI_BUILD_TESTS` | `ON` | Build and register tests |
| `REALRHI_BUILD_GPU_TESTS` | `ON` when backend and tests are enabled | Build device-creating tests |
| `REALRHI_BUILD_BENCHMARKS` | `OFF` | Build device-dependent benchmarks |

Presets override defaults: both Windows presets enable benchmarks, examples, and GPU tests. For a library-only Windows build:

```powershell
cmake --preset windows-release -DBUILD_EXAMPLES=OFF -DREALRHI_BUILD_TESTS=OFF -DREALRHI_BUILD_GPU_TESTS=OFF
cmake --build --preset windows-release
```

## Link from an application

RealRHI currently exposes build-tree CMake targets. Add its checkout as a subdirectory and select the target appropriate to the application:

```cmake
add_subdirectory(path/to/RealRHI)
target_link_libraries(MyApp PRIVATE RealRHI)
```

`RealRHI` provides the Vulkan backend and transitively links `RealRHIGraph` and `RealRHICore`. `RealRHIGraph` can be used without Vulkan; `RealRHICore` is header-only. Configure backend and example options before `add_subdirectory` if using only core/graph targets. Public include paths expose headers such as `Device.h` and `RenderGraph/RenderGraph.h`.

## Dependency overrides and offline builds

Separately installed dependencies can be selected with `Slang_INCLUDE_DIR`, `Slang_LIBRARY`, `SDL_INCLUDE_DIR`, `SDL_LIBRARY`, `VMA_INCLUDE_DIR`, and `SPIRV_INCLUDE_DIR`. Include paths must be the parent directories of `slang/`, `SDL3/`, `vma/`, and `spirv/`. Match headers, libraries, and runtime DLLs. Without the Windows presets, make the DLLs available through `PATH` during configuration as well as execution.

Volk is pinned to `0dc3ce00bf98b9f0b6fe708ca0f7eb74e2830173`. For offline Vulkan configuration, prepopulate that checkout and pass `-DFETCHCONTENT_SOURCE_DIR_VOLK=<absolute-checkout-path>`. The Slang configure-time probe must run on the build machine; the current Vulkan configuration supports native builds.

Put local overrides in ignored `CMakeUserPresets.json`. Existing CMake caches retain explicit option values; prefer separate build directories when changing configuration.

Sources: [CMakeLists.txt](https://github.com/Andthehand/RealRHI/blob/main/CMakeLists.txt), [presets](https://github.com/Andthehand/RealRHI/blob/main/CMakePresets.json), [dependency checks](https://github.com/Andthehand/RealRHI/blob/main/cmake/Dependencies.cmake).

Next: [Getting started](Getting-Started).
