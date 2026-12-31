# Architecture standards

Architecture must serve the system, not the engineer. Use the approved architecture and choose the lightest appropriate design.

| Quality | Practical rule |
|---|---|
| Separation of concerns / cohesion | Give each module a clear purpose; keep related behavior together. |
| Loose coupling / encapsulation | Expose stable interfaces; avoid leaking implementation details and shared mutable internals. |
| Modularity / evolvability | Place boundaries around independently changing responsibilities where useful. |
| Contract integrity | Define inputs, outputs, errors and compatibility expectations; coordinate producer and consumer changes. |
| Dependency management | Prefer clear dependency direction; avoid cycles and unjustified third-party packages. |
| Data integrity | Establish ownership, invariants, lifecycle and consistency semantics; avoid competing sources of truth. |
| Fault tolerance / recoverability | Define failure propagation and recovery proportional to the impact. |
| Observability | Make important failures and state transitions diagnosable without exposing sensitive data. |
| Scalability | Design for measured or specified load and resource limits, not speculative scale. |
| Architectural consistency | Preserve approved boundaries, conventions and decisions unless a change is authorized. |

## Contracts and data pipelines

For relevant interfaces, specify schema, types, units, timestamps/timezones, identifiers, versioning, nullability, validation and failure semantics as applicable. For streams/jobs, consider ordering, duplicates, retries, idempotency, backpressure, stale data and partial failures where they affect correctness. Define who writes and who reads each authoritative value. Verify real producer/consumer compatibility, not just isolated mocks. Do not invent domain rules to fill specification gaps.

## Evaluate significant choices

Compare necessity, fit, complexity cost, operating cost (CPU, memory, disk, network, support), long-term impact and reversibility. A direct call may be enough instead of a queue; memory may be enough instead of durable storage if loss is acceptable; a module may be enough instead of a service. Use durability, isolation and distribution only when requirements justify them. Do not impose microservices, design patterns, extra abstraction layers or new infrastructure by default.

When a genuine architectural issue falls outside scope, identify it and its impact, propose alternatives if useful, and obtain approval before material changes. Record significant authorized decisions and tradeoffs concisely in the existing project documentation when appropriate. Avoid broad rewrites or temporary fixes that knowingly accumulate avoidable structural debt.
