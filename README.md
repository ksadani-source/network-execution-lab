# Network Execution Lab

## Understanding Programmable Networking

An experimental investigation into network execution
across Linux, Kubernetes, Cilium and eBPF.

### Research Objectives

- Network Execution Fingerprint
- Packet Representation Lifecycle
- Correlation Ladder

### Experimental Scenarios

- A — Intra-Pod
- B — Inter-Pod, Intra-Node
- C — Inter-Node

### Analytical Framework

WHERE — WHEN — WHAT — BEHAVIOUR

### Author

Kamel Sadani

### Project Status

Work in progress.

## Experimental Methodology

The investigation combines application-level validation,
kernel execution tracing, packet representation analysis
and network capture.

The objective is to distinguish protocol semantics,
kernel execution and physical transmission.

## Repository Navigation

| Section | Contents |
| --- | --- |
| [Architecture](architecture/README.md) | Execution model and experimental topologies |
| [Environment](environment/README.md) | Hosts, kernels and laboratory platforms |
| [Configuration profiles](environment/configuration-profiles.md) | Selected Cilium datapath parameters |
| [Experimental methodology](experiments/README.md) | Research design and interpretation rules |
| [Reproduction guide](experiments/reproduction.md) | Instrumentation and experimental workflow |
| [Scripts](scripts/README.md) | Kernel instrumentation |
| [Experimental evidence](evidence/README.md) | Pseudonymized records and integrity manifest |
| [Evidence matrix](analysis/evidence-matrix.md) | Observation traceability |

## Evidence Integrity

    sha256sum -c evidence/SHA256SUMS

The repository publishes derived, pseudonymized
experimental evidence.

Original acquisitions are retained privately.

## Architectural Contribution

This project investigates networking through four
complementary perspectives:

- TCP/IP protocol semantics.
- Socket API programming model.
- Linux kernel execution and packet representation.
- Physical network transmission.

It is intended to help network engineers connect
traditional networking knowledge with programmable
Linux and Kubernetes datapaths.

The research is organized around three analytical axes:

- Network Execution Fingerprint.
- Packet Representation Lifecycle.
- Correlation Ladder.

The objective is not to introduce a new networking
protocol, but to examine how existing network semantics
are implemented and observed.

See the [Architectural Findings](analysis/architectural-findings.md)
for the principal conclusions and their limitations.

## Project Status

Research and experimental acquisitions completed.

Selected pseudonymized evidence is available.

Documentation and publication preparation are in progress.

The repository does not yet provide a fully automated
reconstruction of the laboratory environment.

## Technical Resources

- [Kernel execution event index](analysis/event-index.md)
- [Architectural findings](analysis/architectural-findings.md)
- [Technical references](documentation/references.md)

The event index provides direct access to selected
kernel function occurrences in the experimental logs.
