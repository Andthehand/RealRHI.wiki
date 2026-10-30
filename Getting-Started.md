# Getting started

First complete [Build and installation](Build-and-Installation). Run a CPU-only test pass before diagnosing device-specific issues.

## Create a device

The following is a device-creation fragment for a C++ application:

```cpp
#include "Device.h"
#include <filesystem>
#include <memory>

RealRHI::DeviceDesc desc{};
desc.applicationName = "My RealRHI application";
desc.shaderDirectory = std::filesystem::current_path() / "shaders";
desc.enableDebug = true;
desc.enableValidationLayers = true;

std::unique_ptr<RealRHI::Device> device;
if (RealRHI::Device::Create(desc, device) != RealRHI::Result::Success) {
    return 1;
}
```

Device creation reports missing GPU/driver requirements through the debug callback. Debug output, validation layers, and profiling are separately controlled options. Provide a custom `DeviceDesc::debugCallback` to collect diagnostics.

Creation APIs generally return a `Result` and write an output object. Check for `Result::Success` before using that object. Queue submissions instead return a `SubmissionToken`; check `IsValid()`.

## Choose an example

| Example | What to learn |
| --- | --- |
| [TriangleExample](https://github.com/Andthehand/RealRHI/tree/main/examples/TriangleExample) | Basic graphics pipeline and draw setup |
| [TextureExample](https://github.com/Andthehand/RealRHI/tree/main/examples/TextureExample) | Texture use in a graphics application |
| [ComputeExample](https://github.com/Andthehand/RealRHI/tree/main/examples/ComputeExample) | Compute dispatch, barriers, and readback verification |
| [CullingExample](https://github.com/Andthehand/RealRHI/tree/main/examples/CullingExample) | GPU culling and indirect drawing |
| [SceneExample](https://github.com/Andthehand/RealRHI/tree/main/examples/SceneExample) | Scene rendering, shadows, postprocessing, and graph presentation |

The build copies shader files next to example executables. Run an example from its executable directory:

```powershell
Push-Location out/build/windows-release/examples/SceneExample
./SceneExample.exe --frames 6
Pop-Location
```

For a compact offscreen walkthrough, inspect `ComputeExample.cpp`. It creates a Slang compute shader, pipeline, storage buffer, and readback buffer; dispatches work; inserts a compute-write to transfer-read barrier; copies results; submits and waits; then verifies `2 * i + 1` on the CPU.

## Frame workflow

For an interactive renderer, create a window and swapchain, acquire a frame with `BeginFrame()`, and render when `frame.backBufferView` is available. Import the acquired image into a [render graph](Render-Graph) to let graph submission handle acquire synchronization and presentation.

For direct command recording, create an allocator and command list for a queue, `Begin()` the list, record commands, `End()` it, and submit. Use completion tokens before resetting recordings or reading GPU results. See [Queues and synchronization](Queues-and-Synchronization).

## Shutdown and ownership

The device must outlive all resources, command recordings, graphs, pools, and upload contexts that depend on it. Wait for outstanding work, release those objects, and then destroy the device. Completed command recordings still retain resources until reset or destruction.

Sources: [Device.h](https://github.com/Andthehand/RealRHI/blob/main/src/Device.h), [DeviceDesc.h](https://github.com/Andthehand/RealRHI/blob/main/src/DeviceDesc.h), [ComputeExample.cpp](https://github.com/Andthehand/RealRHI/blob/main/examples/ComputeExample/ComputeExample.cpp).
