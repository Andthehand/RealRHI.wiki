# Render graph

`RenderGraph` describes resources, passes, dependencies, and state transitions. Include `RenderGraph/RenderGraph.h`.

## Build a graph

1. Create uninitialized resources with `CreateBuffer`/`CreateTexture`, or import existing resources with their actual entry state and texture layout.
2. Add passes with `RenderGraphPassDesc`. Declare every graph-managed resource the callback accesses, its state/layout, and `Read`, `Write`, or `ReadWrite` access.
3. Record the complete pass in its callback, including any `BeginRendering`/`EndRendering` scope.
4. Set final states for outputs that must survive the graph, then compile or execute/submit.

Graph-created resources cover the whole buffer/image. Initialize them in a write pass rather than using `BufferDesc::initialData`. Undefined imported textures also require a write before a read. Imported ranges must not overlap. A zero imported buffer size selects the remaining bytes.

Resource and pass handles belong to one graph generation; do not reuse them after `Reset()` or in a different graph. Resolve graph-created resources with `GetBuffer`/`GetTexture` inside callbacks or after execution. Returned pointers are borrowed; retain a `Ref` for external lifetime, and export with `SetFinalState` when contents must survive.

## Recording versus submission

| Method | Behavior |
| --- | --- |
| `Compile(error)` | Validate and create a plan without GPU allocation or command recording |
| `Execute(device, commands, pool, timings)` | Compile, allocate, and record into an active caller-owned list outside rendering |
| `Submit(device, submission, pool, waits)` | Record owned lists and submit batches using each pass's queue preference |

`Execute` uses its caller's queue; imported ownership must already have been acquired onto that queue. For `Submit`, the optional owner supplied to imports identifies the current queue role. If omitted, the resource must be unclaimed or already owned by its first-use queue family.

`UseResource()` declarations for shader-visible bindless resources still belong inside each callback. The graph clears declarations at pass boundaries and exit. Previously retained resource lifetimes remain attached to the command recording.

## Dependencies and culling

Resource hazards determine dependencies using insertion-order versions. Add explicit prerequisites with `dependsOn` or `AddDependency(pass, prerequisite)` when data declarations alone do not express the required order.

Unused-pass culling defaults to off. Enable `cullUnusedPasses` to retain exports, writes to imported resources, side-effect passes, and their prerequisites. Mark `hasSideEffects` when a callback performs externally visible work outside graph-managed resources.

## Present a frame

The following is a workflow fragment; add actual rendering passes at the indicated point:

```cpp
const auto frame = swapchain->BeginFrame();
if (frame.backBufferView) {
    RealRHI::RenderGraph graph;
    const auto output = graph.ImportBackBuffer(*swapchain, frame);
    // Add passes declaring output as a ColorAttachment write.
    RealRHI::RenderGraphSubmission completion;
    const auto result = graph.Submit(*device, completion);
    // Handle result and preserve completion tokens if submission partially failed.
}
```

`Submit` waits for image availability before first backbuffer use, transitions to `Present`, returns presentation-family ownership, and presents automatically. Its last completion token joins the entire graph, allowing safe frame-slot reuse.

Only one acquired frame is supported per graph. Backbuffer contents are discarded, so first use must write. Keep the automatically assigned final state. Acquisition IDs reject stale or repeated submissions, including after resize.

## Failure and inspection

Validation/allocation failures submit no work and consume no acquire semaphore. Correct the problem before retrying. After partial submission, `RenderGraphSubmission::completions` describes the successfully queued prefix; resources may need state/ownership recovery. A partially submitted acquired frame requires swapchain recreation before reuse.

Use `GetDiagnostics()`, `GetDebugDescription()`, `GetDependencyGraphDot()`, and `GetExecutionPlan()` to inspect dependencies, culling, barriers, native queues, submission batches, alias groups, and allocation bytes. Diagnostic barrier pointers are borrowed from the graph. Rebuild plans if external resource states change.

Sources: [RenderGraph.h](https://github.com/Andthehand/RealRHI/blob/main/src/RenderGraph/RenderGraph.h), [SceneRenderer.cpp](https://github.com/Andthehand/RealRHI/blob/main/examples/SceneExample/SceneRenderer.cpp).

Related: [Transient memory](Transient-Memory), [Queues and synchronization](Queues-and-Synchronization).
