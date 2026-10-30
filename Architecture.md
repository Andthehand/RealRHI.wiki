# Architecture

## Library layers

| Target | Responsibility | Vulkan SDK required? |
| --- | --- | --- |
| `RealRHICore` | Header-only resource/device interfaces, reference counting, queue and cleanup helpers | No |
| `RealRHIGraph` | Graph planning and transient resource pooling against the core interfaces | No |
| `RealRHI` | Vulkan implementation and Slang compiler; links the graph library transitively | Yes |

Public interfaces live under `src/`, graph implementation under `src/RenderGraph/`, shader compilation/reflection under `src/Slang/`, and the backend under `src/Vulkan/`.

## Ownership

The device owns its queues; `GetCommandQueue()` returns a non-owning pointer. Resource creation returns reference-counted `Ref<T>` objects. All objects passed to an operation must belong to its backend. Backend compatibility is a caller precondition, since backend downcasts use `static_cast`.

Keep the device alive until dependent resources, recordings, graphs, pools, and contexts are destroyed. GPU completion permits command-list reuse, but does not release references held by a recording. Reset or destroy the recording to release them.

Deferred deletion accepts submission dependencies and a destruction callback. Processing takes a snapshot and runs completion queries and callbacks outside the deletion queue's lock; callbacks can enqueue more cleanup for a later processing call.

## Command recording and submitted state

`VulkanCommandList` owns recording, binding state, and retained resources. `VulkanCommandTimestamps` owns timestamp queries/results. `VulkanCommandResourceTracker` owns local layouts and the ordered log of resource operations.

A queue batch replays command lists through one `VulkanResourceStateTransaction`. Predicted resource state is committed only after native submission succeeds. This separates recording-time validation from submitted resource state and allows validation of multiple command lists as one ordered batch.

Transfer validation prepares native copy descriptions before recording copies or retaining their resources. Uploads and command copies share overflow-safe byte calculations and range checks.

## Graph planning

Graph resource versions follow pass insertion order. Scheduling indexes users by resource, groups compatible readers by layout, and picks the earliest inserted ready pass for deterministic ordering. Explicit prerequisites can reorder independent work. Dense conflicting writes can still produce a quadratic number of dependency edges.

`Compile()` validates and plans without allocating GPU resources. `Execute()` records into one caller-owned command list. `Submit()` creates its own lists, batches work by actual native queue, and handles cross-queue dependencies.

## Concurrency contracts

Serialize recording, reset, and submission for each command list. Serialize graph construction/execution and calls to each upload context. Graph callbacks must not mutate the graph. Shader/pipeline reuse and sampler descriptor sharing are protected per device; that does not make all application operations concurrently callable.

Sources: [Device.h](https://github.com/Andthehand/RealRHI/blob/main/src/Device.h), [CommandList.h](https://github.com/Andthehand/RealRHI/blob/main/src/CommandList.h), [RenderGraph.h](https://github.com/Andthehand/RealRHI/blob/main/src/RenderGraph/RenderGraph.h), [backend sources](https://github.com/Andthehand/RealRHI/tree/main/src/Vulkan).
