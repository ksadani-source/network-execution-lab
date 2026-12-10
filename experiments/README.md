# Experimental Methodology

## Research Question

Does a packet really travel inside a Kubernetes node?

The experiments distinguish four perspectives:

1. TCP/IP protocol semantics.
2. Socket API programming model.
3. Linux kernel execution and packet representation.
4. Physical network transmission.

## Experimental Design

Three communication topologies are investigated:

- A: Intra-Pod.
- B: Inter-Pod within one node.
- C: Inter-node across two Linux kernels.

Each topology is examined through three analytical axes.

### Network Execution Fingerprint

Identify the observed kernel functions and execution
contexts involved in network communication.

### Packet Representation Lifecycle

Observe selected allocation, cloning, data sharing
and copying operations associated with kernel objects.

### Correlation Ladder

Correlate application activity, socket operations,
kernel packet representations, eBPF execution and,
where applicable, network interface observations.

## Analytical Framework

WHERE - WHEN - WHAT - FUNCTIONAL ROLE

- WHERE: execution location.
- WHEN: execution point in the observed path.
- WHAT: object or representation being processed.
- FUNCTIONAL ROLE: architectural role of the observed operation.

## Experimental Evidence

- [Scenario A](../evidence/A/)
- [Scenario B](../evidence/B/)
- [Scenario C](../evidence/C/)
- [Instrumentation scripts](../scripts/)
- [Evidence matrix](../analysis/evidence-matrix.md)
- [Experimental environment](../environment/README.md)

## Interpretation Rules

- Distinguish observation from inference.
- Preserve transaction boundaries.
- Preserve kernel address-space boundaries.
- Do not infer permanent object identity from pointer equality.
- Do not infer physical transmission from packet representation.
- Do not interpret trace counts as performance measurements.
- Document transformations applied to public evidence.

## Reproduction Status

The repository contains experimental scripts and selected
pseudonymized evidence.

Detailed setup and execution instructions remain
to be completed before the public release.
