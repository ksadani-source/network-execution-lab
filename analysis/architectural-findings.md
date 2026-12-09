# Architectural Findings

## Finding 1 - Protocol and Execution

TCP/IP describes communication semantics.

The Linux kernel implements those semantics through
functions, execution contexts and data structures.

The protocol model alone does not describe
the complete execution model.

## Finding 2 - Packet Representation

A packet can exist as a kernel memory representation
without being transmitted over a physical medium.

The intra-Pod and intra-node experiments illustrate
this distinction.

## Finding 3 - Object Lifecycle

Packet representation is not necessarily associated
with a single persistent kernel object.

Allocation, cloning, shared data areas and copying
are observed at selected execution stages.

Pointer equality is an observation within a bounded
kernel context, not a permanent object identifier.

## Finding 4 - Namespace and Kernel Boundaries

Distinct network namespaces can communicate through
a shared Linux kernel.

A namespace boundary is not necessarily a physical
transmission boundary or a kernel boundary.

## Finding 5 - Cross-Kernel Communication

Inter-node communication preserves protocol semantics
across distinct kernel address spaces.

The receiving kernel constructs and processes
its own local packet representations.

Protocol continuity does not imply continuity
of the kernel object.

## Finding 6 - Programmable Network Execution

Cilium and eBPF expose programmable execution
points within the network datapath.

Understanding their operation requires examining:

- WHERE the function executes.
- WHEN it intervenes.
- WHAT representation it processes.
- **FUNCTIONAL ROLE** — what function it performs.

## Architectural Implication

IP has not disappeared.

What has changed is where, when and how
its semantics can be executed.

## Supporting Material

- [Architecture](../architecture/README.md)
- [Experimental methodology](../experiments/README.md)
- [Evidence matrix](evidence-matrix.md)
- [Experimental evidence](../evidence/README.md)

These findings are bounded by the documented
experimental configurations.
