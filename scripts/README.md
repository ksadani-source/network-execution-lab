# Kernel Instrumentation

This directory contains the bpftrace scripts
associated with the Network Execution Lab.

## Network Execution Fingerprint

Scenario C:

- fingerprint-client.bt
- fingerprint-server.bt

These scripts observe selected kernel networking
functions in curl and nginx execution contexts.

## Packet Representation Lifecycle

- A: memory-lifecycle-A-39006.bt
- B: memory-lifecycle-B-39106.bt
- C: memory-lifecycle-C-39214.bt

The scripts investigate selected operations:

- SKB allocation
- SKB cloning
- Shared head references
- Buffer expansion
- Segmentation and coalescing
- Data copy operations
- TCP send and receive functions

## Correlation Ladder

- B: socket-correlation-B-39107.bt
- C: socket-correlation-C-39215.bt

These scripts correlate selected events involving:

- System calls
- Cgroup BPF execution
- TCP connections
- Socket references
- SKB references

## Instrumentation Principles

The scripts are preserved as recovered from
the experimental environment.

Their observation scope is selective and
depends on kernel symbols, execution contexts,
probe availability and filtering conditions.

An unobserved event does not establish
the absence of that operation.

Kernel pointer values are local to their
respective kernel and observation period.

## Reproducibility

Execution commands, kernel versions,
experimental conditions and associated evidence
are documented separately.
