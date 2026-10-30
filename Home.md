# RealRHI

RealRHI is a C++20 rendering hardware interface with a Vulkan backend, Slang shaders, bindless resources, and a render graph. It supports graphics, compute, transfer work, and automatic graph submission across queues.

## Start here

1. [Build and installation](Build-and-Installation) — prerequisites, build presets, and application integration.
2. [Getting started](Getting-Started) — create a device and follow the examples.
3. [Render graph](Render-Graph) — declare passes, track dependencies, and present frames.

## Guides

| Guide | Covers |
| --- | --- |
| [Architecture](Architecture) | Library targets, backend responsibilities, and ownership |
| [Resources and uploads](Resources-and-Uploads) | Buffers, textures, views, samplers, copies, and staging |
| [Shaders and pipelines](Shaders-and-Pipelines) | Slang, reflection, bindless declarations, stencil, and MSAA |
| [Queues and synchronization](Queues-and-Synchronization) | Command recordings, completion tokens, barriers, and queue ownership |
| [Transient memory](Transient-Memory) | Pool budgets, allocation reuse, and graph aliasing |
| [Testing and profiling](Testing-and-Profiling) | CPU/GPU test groups, timestamps, and benchmarks |
| [Troubleshooting](Troubleshooting) | Build, shader, device, graph, and lifetime failures |

## Compatibility

The backend requires a compatible driver/device, including support for `VK_EXT_descriptor_heap`, `VK_KHR_shader_untyped_pointers`, and `VK_KHR_maintenance5`. Installing the SDK does not establish GPU compatibility. Core interfaces and graph planning can be built and tested without an SDK or GPU.

These guides describe source revision [`7b5302f`](https://github.com/Andthehand/RealRHI/commit/7b5302f161d51ea048ed63b65f3e50b7ed7a7c98). Public headers and executable examples are the reference for exact signatures and complete programs.

[Source repository](https://github.com/Andthehand/RealRHI) · [README](https://github.com/Andthehand/RealRHI/blob/main/README.md) · [Report an issue](https://github.com/Andthehand/RealRHI/issues)
