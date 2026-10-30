# Testing and profiling

## Test groups

| Configuration | Tests | Requirements |
| --- | --- | --- |
| `cpu` | `CoreTests`, `RenderGraphPlanningTests` | C++20 toolchain; no SDK or GPU |
| `windows-release-cpu` | Core/planning plus `ShaderTests` | Full backend build and SDK/Slang; no device creation |
| `windows-release-gpu` | 16 device-creating integration tests | Compatible GPU and driver |
| `windows-release` | All 19 tests | Compatible GPU and driver |

Use matching configure/build presets before test presets. `windows-debug` runs the full Debug suite; `windows-debug-cpu` selects its CPU tests.

```powershell
ctest --preset windows-release-cpu
ctest --preset windows-release-gpu
```

GPU tests carry `gpu;integration` labels, share a CTest resource lock, and have 120-second timeouts. Presets print failures, write JUnit XML under `out/test-results/`, and fail when their filter selects no tests. Some expected-error tests intentionally emit diagnostics; use the test exit status to judge success.

Planning tests cover hazards, deterministic scheduling, culling, stale handles, and initialization without creating a device. GPU integration covers rendering, queues/ownership, uploads, capabilities, texture and pipeline state, caching, profiling, pooling, and resource safety.

## Profiling APIs

Set `DeviceDesc::enableProfiling` for device statistics and GPU timing. Use `BeginGpuTiming`/`EndGpuTiming` for paired intervals, or `WriteTimestamp` for markers. Recordings allow up to 128 timestamp markers; unsupported or exhausted timing capacity skips measurement without skipping GPU work.

Poll completion tokens or wait before inspecting completed GPU intervals. Read command-list timestamp results before reset or a new recording discards them. `GetStatistics()` returns a snapshot.

Set graph `enableGpuTimings` for per-pass intervals including barriers. Statistics label them `RenderGraph: <pass name>`. `Execute` can separately fill `RenderGraphExecutionTimings` with CPU compile, allocation, and recording times; that does not require device profiling. Omitting the timings pointer avoids its clock reads.

## Resource-tracking benchmarks

Windows presets enable benchmark targets. To enable them explicitly and run:

```powershell
cmake --preset windows-release -DREALRHI_BUILD_BENCHMARKS=ON
cmake --build --preset windows-release --target ResourceTrackingBenchmarks ResourceTrackingPatternBenchmarks
./out/build/windows-release/ResourceTrackingBenchmarks.exe > resource-tracking.csv
./out/build/windows-release/ResourceTrackingPatternBenchmarks.exe > resource-tracking-patterns.csv
```

Both require a device and measure CPU tracking overhead in milliseconds, using one warmup and seven samples with median/minimum/maximum. Validation and profiling are disabled; native allocations and GPU execution are outside the timed sections. These results do not measure rendering performance.

## Scene resource benchmark

`SceneResourceBenchmarks` renders offscreen at 960x640 with shadows. It compares shared assets, unique assets, and unique assets with streaming. Running with no arguments executes a C++ suite at 64, 256, 768, and 1,024 objects, rotating workloads across three repeats. Defaults are 60 warmup and 300 measured frames, with streaming updating 16 asset sets each frame.

```powershell
cmake --build --preset windows-release --target SceneResourceBenchmarks
./out/build/windows-release/SceneResourceBenchmarks.exe --suite --objects 64 --frames 30 --warmup 5 --repeats 1
```

`--output <directory>` selects the suite report directory. Default suite output is `scene-resources/` under the working directory, containing per-frame CSVs, `summary.csv`, and `methodology.txt`. For one custom workload:

```powershell
./out/build/windows-release/SceneResourceBenchmarks.exe --objects 256 --frames 300 --warmup 60 --stream 16 --csv scene-resources.csv
```

Add `--shared` for shared assets or `--validation` for correctness checks. Run without competing GPU tests or benchmarks. The executable validates the final image outside measurement and returns failure on RHI/Vulkan errors, including cleanup errors.

CPU timing categories overlap: state validation and native submission are nested within queue submission, while streaming includes upload work. Do not sum all columns. Native VMA allocation totals exclude process RAM and some driver memory. Frames wait for completion before overwriting assets, so this benchmark does not establish presentation performance, frames-in-flight overlap, or FPS improvement.

Historical measurements in the repository README describe specific machines and revisions; rerun the suite for current comparisons.

Sources: [test registration](https://github.com/Andthehand/RealRHI/blob/main/CMakeLists.txt), [Profiling.h](https://github.com/Andthehand/RealRHI/blob/main/src/Profiling.h), [benchmarks](https://github.com/Andthehand/RealRHI/tree/main/benchmarks).
