# Troubleshooting

## Configuration cannot find the SDK or dependencies

Use an x64 developer shell and set `VULKAN_SDK` before configuring. Install SDK 1.4.363.0 with the SDL and VMA optional components. Verify that dependency overrides point to matching headers/libraries and that Slang/SDL runtime DLLs are available through `PATH`.

The configure-time Slang probe must execute successfully and support `spvDescriptorHeapEXT`. If you only need the interfaces or graph planning tests, use the `cpu` preset instead.

## Configuration needs a network connection

The Vulkan build fetches pinned Volk. Prepopulate it and set `FETCHCONTENT_SOURCE_DIR_VOLK` for offline configuration. The `cpu` preset performs no dependency fetch. See [Build and installation](Build-and-Installation).

## Device creation fails

Read the debug callback output for missing features/extensions. SDK installation does not prove driver/device support. The backend requires extensions including `VK_EXT_descriptor_heap`, `VK_KHR_shader_untyped_pointers`, and `VK_KHR_maintenance5`. CPU-only tests can pass even when the machine cannot run the backend.

## Shaders cannot be loaded

Verify `DeviceDesc::shaderDirectory` and module names. Run examples from their executable directory so copied `shaders/` assets resolve. On Windows, verify SDK runtime DLL availability. Check shader diagnostics and run `ShaderTests` to isolate compilation from device creation.

## An edited shader has not changed existing rendering

Existing shader and pipeline objects retain their compiled version. Recreate the shader/pipeline so `CreateShader` can check dependencies. `ClearShaderAndPipelineCaches` releases cache ownership without invalidating objects already held by the application.

## A graph fails validation or produces missing work

Check that handles belong to the current graph generation, all graph-managed resources are declared, imported ranges do not overlap, and first use initializes undefined textures/created resources. Imported entry states must describe reality. If culling is enabled, export outputs or mark externally visible callbacks with `hasSideEffects`.

Inspect `GetDebugDescription`, `GetDependencyGraphDot`, and `GetDiagnostics`. Check `UseResource` calls inside callbacks for shader-visible bindless resources. See [Render graph](Render-Graph).

## Queue ownership or resource-state errors

Check source/destination stages, access masks, layouts, ranges, matched ownership barriers, and release/acquire tokens. A CPU wait does not replace a GPU ownership dependency. Upload consumers must record returned acquire barriers and wait on upload completion.

After a partially submitted graph, preserve its completion tokens and recover resource ownership/state before reuse. Recreate the swapchain before reusing a partially submitted acquired frame.

## Memory remains above the pool budget

The budget is soft. Completed recordings, graphs, output references, or views can keep allocations alive. Release them, then call `Collect()`. `Trim()` releases idle entries only. A retained resource reference also does not preserve aliased contents; export resources whose contents must survive.

## Sampler descriptors are exhausted

Identical settings share slots, but the backend has 1,024 sampler slots for distinct live settings. Inspect live settings and retained recordings; completed command lists keep sampler references until reset. Texture defaults and independent samplers both participate in sharing.

## Copies or multisampling are rejected

Check operation usage flags, range capacity, mip/layer bounds, dimensions, and alignment. Record copies outside rendering. Texture readback/copy restrictions and multisample constraints are described in [Resources and uploads](Resources-and-Uploads) and [Shaders and pipelines](Shaders-and-Pipelines).

## Reporting a problem

Include the source revision, build preset, SDK version, GPU/driver, exact command or example, returned `Result`, and relevant diagnostics. For graph issues, add a debug description or dependency graph. For performance issues, include benchmark methodology and CSVs. Remove local paths or other private details before posting to [GitHub issues](https://github.com/Andthehand/RealRHI/issues).
