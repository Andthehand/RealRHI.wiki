# Resources and uploads

## Buffers

`BufferDesc` selects size, usage flags, and memory placement:

| Memory usage | Typical purpose |
| --- | --- |
| `GPUOnly` | Device-local resources |
| `CPUToGPU` | Upload or directly written buffers |
| `GPUToCPU` | Readback buffers |

Combine usage flags for every intended operation: for example `Storage | TransferSrc` for compute output copied to readback. Direct `initialData` requires host-visible `CPUToGPU` or `GPUToCPU` memory. Initialize GPU-only buffers with an upload batch. `WriteData` and `ReadData` both return `Result`; handle failures.

## Textures, views, and samplers

`TextureDesc` sets dimensions, mip/layer counts, format, usage, and sample count. Query `GetTextureFormatSupport(format)` for format-specific support and `SupportsTexture(desc)` for a quiet check of the full description. A successful capability query does not guarantee allocation memory is available.

Use texture views to select the subresources visible to an operation. Sampled textures have an implicit default sampler; independent samplers can be created with `CreateSampler`.

Identical sampler settings share a descriptor slot while sampler objects remain independently owned. Filters, address modes, LOD, comparison, and border color participate in identity. Debug names do not split identity. The final owning sampler's destruction returns the slot; completed recordings can retain samplers until reset. The backend has 1,024 sampler slots, so too many distinct live settings can still exhaust it.

## Upload batches

Create an `UploadContext` with a queue preference and staging page size; defaults are transfer queue and 4 MiB. Serialize calls to a context and keep its device alive.

1. Call `BeginBatch()`.
2. Add `UploadBuffer` and/or `UploadTexture` operations, checking their `Result` values. Source bytes are copied before each call returns. Ranges in one batch must not overlap.
3. Call `Submit(uploadSubmission, waits)` and check success. Submission does not wait on the CPU.
4. Record returned `acquireBarriers` on the consumer queue before use, and include the upload completion token in the consumer submission's `waitFor`.

For multiple consumers, group acquire barriers by destination queue. The returned barriers contain non-owning resource pointers. If a resource was previously owned by another family, provide the matching source release and submission dependency; a CPU wait alone is insufficient.

Texture uploads cover a full mip and selected array layers using tightly packed color data. Describe the old layout, final layout/state, and destination queue accurately. For a source ownership release, the layout transition must match `oldLayout -> TransferDst` for the exact range.

`ProcessCompleted()` polls without waiting; `BeginBatch()` also polls. Failed submissions can be retried or cancelled with `CancelBatch()`.

## Copies and mip generation

Record copies outside rendering during an active command recording. Validate usage, mip/layer bounds, dimensions, byte capacity, and texel alignment. Buffer self-copies require disjoint byte ranges. Texture readback and texture-to-texture copies currently retain the `RGBA8_UNorm` restriction.

`GenerateMipmaps` selects a mip/layer range and final layout/state. Zero counts select remaining mips/layers; at least two mip levels are needed. Multisampled textures do not support buffer uploads/readback; resolve them to a single-sampled texture first.

Sources: [BufferDesc.h](https://github.com/Andthehand/RealRHI/blob/main/src/BufferDesc.h), [TextureDesc.h](https://github.com/Andthehand/RealRHI/blob/main/src/TextureDesc.h), [UploadContext.h](https://github.com/Andthehand/RealRHI/blob/main/src/UploadContext.h), [CommandList.h](https://github.com/Andthehand/RealRHI/blob/main/src/CommandList.h).
