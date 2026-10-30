# Transient memory

## Pool reuse

`TransientResourcePool` reuses compatible idle graph allocations between executions. Its default soft budget is **256 MiB**, measured using native allocation sizes. The pool belongs to one device, which must outlive it.

```cpp
RealRHI::TransientResourcePool pool(*device, 128ull * 1024 * 1024);
RealRHI::RenderGraph graph;
graph.SetOptions({.enableAliasing = true});
// Build the graph, then pass &pool to Execute or Submit.
```

Include `RenderGraph/TransientResourcePool.h` and `RenderGraph/RenderGraph.h`. Change the budget later with `SetBudget(bytes)`.

Acquisition and `Collect()` evict idle allocations in least-recently-acquired order. Active recordings, pending work, retained outputs, and retained texture views remain valid and can temporarily push usage above the budget.

Release completed recordings, graphs, and output references, then call `Collect()` to enforce the idle-allocation budget. `Trim()` releases all idle entries. A zero budget retains no idle allocations after collection. Reused allocations have discarded contents and must be initialized again.

## Within-graph aliasing

Aliasing is opt-in and works with or without a pool. Identical graph-created descriptions can share one physical buffer/image when logical lifetimes are disjoint on the same native queue.

These resources stay separate:

- Imports and outputs exported with `SetFinalState`.
- Host-visible buffers.
- Overlapping lifetimes.
- Resources used across native queues.
- Resources with different descriptions.

A retained `Ref` preserves the allocation's lifetime, **not its earlier contents** after the last declared use. Export a resource when its contents must remain available outside its transient lifetime.

## Measure memory

`pool.GetStatistics()` reports resident, idle, peak, and budget bytes plus eviction counts. `graph.GetDiagnostics()` reports physical alias groups, native transient bytes, and bytes saved by aliasing. Graph first/last-use indices describe CPU schedule positions; they do not by themselves establish GPU overlap or aliasing permission.

Sources: [TransientResourcePool.h](https://github.com/Andthehand/RealRHI/blob/main/src/RenderGraph/TransientResourcePool.h), [RenderGraph.h](https://github.com/Andthehand/RealRHI/blob/main/src/RenderGraph/RenderGraph.h).
