# Shaders and pipelines

## Slang modules

Set `DeviceDesc::shaderDirectory` to the directory containing shader modules. `ShaderDesc::moduleName` identifies the module; an empty `entryPoints` list discovers all entry points. For modules containing multiple programs, select entry-point names explicitly. Optional stage values assert the reflected stage; reflection determines the actual stage.

For a device whose shader directory contains the compute example's module:

```cpp
RealRHI::Ref<RealRHI::Shader> shader;
if (device->CreateShader({.moduleName = "compute"}, shader)
    != RealRHI::Result::Success) {
    return 1;
}

RealRHI::Ref<RealRHI::Pipeline> pipeline;
if (device->CreateComputePipeline({.shader = shader.Raw()}, pipeline)
    != RealRHI::Result::Success) {
    return 1;
}
```

The shader compiler can be tested without creating a Vulkan device, although it still requires the SDK and Slang runtime. See [Testing and profiling](Testing-and-Profiling).

## Bindless access

Examples pass resource descriptor indices through push constants. Before drawing or dispatching, call `UseResource` for shader-visible buffers, textures/views, and independent samplers. Passing an index does not by itself declare or retain a resource.

`RetainResource` keeps an object alive without declaring shader access or adding synchronization. `ClearResourceDeclarations` clears declarations for subsequent operations while preserving previously recorded operations and retained lifetimes. Graph callbacks must issue their own declarations because the graph clears declarations between passes.

## Shader and pipeline reuse

The device reuses successful shader/pipeline objects through thread-safe in-memory caches. `CreateShader` checks source dependencies; already created shaders and pipelines keep their compiled version. Debug names do not affect cache identity, and the first creation supplies the shared object's name.

`ClearShaderAndPipelineCaches()` drops cache-owned references and compiled programs. Existing references remain valid. Recreate shaders/pipelines to adopt source changes.

## Stencil

Enable `PipelineDesc::stencilState` with a stencil-capable format such as `D24_UNorm_S8_UInt` or `D32_Float_S8_UInt`. Configure front and back faces independently: fail/pass/depth-fail operations, comparison, masks, and reference value.

Depth and stencil attachments have separate load/store operations. For a read-only aspect, use `Load` or `DontCare` with a pipeline that cannot write the aspect. `readOnlyDepth` and `readOnlyStencil` default to false; stencil load/store defaults are Clear/Store.

## Multisampling and resolves

Textures and pipelines default to one sample. Query format attachment sample-count masks, validate the full texture description, and match the pipeline sample count to source attachments. Multisampled textures require one mip and depth 1; storage usage and buffer uploads/readback are unsupported.

Set `ColorAttachment::resolveTarget` to a compatible single-sampled view. Formats, selected-mip extents, view layer counts, and attachment usage must match the source requirements. Floating-point/normalized color resolves average samples; integer formats use sample zero. A swapchain image can be the resolve target.

Depth/stencil resolves use `DepthStencilAttachment::resolveTarget`, `depthResolveMode`, and `stencilResolveMode`. Check `GetCapabilities().depthStencilResolve` for mode masks and independent aspect support; modes default to `None`.

Declare source and resolve targets in graph pass resources. Color resolve targets use `ColorAttachment` layout with `ColorAttachmentOutput`/`ColorAttachmentWrite`. Depth/stencil resolve targets use **the same stage/access**, but `DepthStencilAttachment` layout, since Vulkan performs those resolve writes at color output. Include those writes in later barrier source states. Source depth/stencil attachments retain their early/late fragment-test and depth/stencil access states.

Sources: [ShaderDesc.h](https://github.com/Andthehand/RealRHI/blob/main/src/ShaderDesc.h), [PipelineDesc.h](https://github.com/Andthehand/RealRHI/blob/main/src/PipelineDesc.h), [RenderingInfo.h](https://github.com/Andthehand/RealRHI/blob/main/src/RenderingInfo.h), [shader examples](https://github.com/Andthehand/RealRHI/tree/main/examples).
