# Queues and synchronization

## Command-list lifecycle

Create an allocator for a queue type and a command list from that allocator. Begin recording, record commands, end recording, then submit the executable list. Public states are `Initial`, `Recording`, `Executable`, and `Pending`.

Serialize recording, reset, and submission of each list. Poll or wait for completion before resetting pending work. Completion retires lists for reuse; reset/destruction releases recording-owned resource references.

## Queue roles and native identity

`QueueType` selects Graphics, Compute, or Transfer. `QueueId` identifies the actual family and queue index. Multiple roles may map to the same native queue; a role preference does not guarantee parallel execution.

`GetCommandQueue()` returns a non-owning pointer. The device owns the queue.

## Submit and wait

Queue submission accepts one list, a span of list pointers, or `SubmitInfo`. The detailed form adds dependency tokens and optional swapchain endpoint synchronization. Command-list spans use `std::span<CommandList* const>`.

This fragment submits an already ended list:

```cpp
auto* queue = device->GetGraphicsCommandQueue();
const auto token = queue->Submit(*list);
if (!token.IsValid()) {
    return 1;
}
queue->Wait(token);
```

Use `IsComplete(token)` to poll or `Wait(token)` to block. Tokens carry queue identity and a timeline value; zero is invalid. Read back GPU-produced data only after the producing work completes.

## Resource barriers and ownership

Command order alone does not describe all memory visibility and image-layout requirements. Record barriers using accurate pipeline stages, access masks, texture layouts, and resource ranges.

For example, compute output copied to a buffer needs a source state of `ComputeShader`/`ShaderWrite` and destination state of `Transfer`/`TransferRead`. GPU-written indirect arguments need `DrawIndirect`/`IndirectCommandRead` before execution.

Moving exclusive resources between queue families requires a matched release/acquire pair and a GPU submission dependency. The acquire submission must include the release token, or a later token from that queue, in `waitFor`. A CPU `Wait` does not replace this dependency.

The [render graph](Render-Graph) handles graph-managed barriers and transfers through `Submit`. Direct recording and resources managed outside the graph remain the caller's responsibility.

## Swapchain synchronization

`SwapchainSubmitSync` describes acquire and present endpoints; it does not record image-layout or ownership barriers. Serialize frame endpoints with `BeginFrame`/`Present` and ensure final frame synchronization joins every queue contributing to the frame.

For direct frame rendering, `Device::Submit` accepts the command list, swapchain, acquired frame, an optional output token, and waits. Direct `Swapchain::Present` returns `Result`. For automatic graph presentation, use `ImportBackBuffer` and graph `Submit`.

Sources: [Queue.h](https://github.com/Andthehand/RealRHI/blob/main/src/Queue.h), [CommandList.h](https://github.com/Andthehand/RealRHI/blob/main/src/CommandList.h), [BarrierDesc.h](https://github.com/Andthehand/RealRHI/blob/main/src/BarrierDesc.h).
