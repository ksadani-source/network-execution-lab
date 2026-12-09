# Network Execution Lab

### From Protocol Semantics to Programmable Execution

**An experimental investigation of Linux networking,
Kubernetes, Cilium and eBPF.**

By Kamel Sadani

## Research Question

Does a packet really travel inside a Kubernetes node?

Understanding modern networking requires distinguishing
protocol semantics, application programming interfaces,
kernel execution and physical transmission.

This project investigates these distinctions through
controlled experiments and observable kernel behaviour.

> Protocol continuity does not imply continuity
> of the kernel object.

## Four Complementary Perspectives

| Perspective | Focus |
| --- | --- |
| TCP/IP protocol semantics | Communication rules |
| Socket API | Application programming model |
| Linux kernel execution | Functions and packet representations |
| Physical transmission | Network frames and signals |

These perspectives are complementary, not additional
layers of the OSI model.

## Experimental Topologies

| Scenario | Communication | Linux kernels | Platform |
| --- | --- | --- | --- |
| A | Intra-Pod | 1 | KIND |
| B | Inter-Pod, intra-node | 1 | KIND |
| C | Inter-node | 2 | kubeadm |

The laboratory uses two physical hosts:

- TURKU: native Ubuntu Linux.
- KUHMO: Ubuntu under WSL2 mirrored networking.

## Three Analytical Axes

### 1. Network Execution Fingerprint

Identify selected kernel functions, execution contexts
and programmable networking events.

### 2. Packet Representation Lifecycle

Investigate allocation, cloning, shared data areas
and copying of kernel packet representations.

### 3. Correlation Ladder

Connect application activity, socket operations,
kernel objects, eBPF execution and network captures.

## Analytical Framework

**WHERE - WHEN - WHAT - FUNCTIONAL ROLE**

| Dimension | Architectural question |
| --- | --- |
| WHERE | Where does the network function execute? |
| WHEN | At which stage of communication does it intervene? |
| WHAT | What object or representation does it operate on? |
| FUNCTIONAL ROLE | What function does it perform? |

## Experimental Material

- Three experimental topologies.
- Seven bpftrace instrumentation scripts.
- Twenty-six pseudonymized experimental logs.
- One derived VXLAN packet capture.
- Twenty-nine indexed kernel and eBPF event references.
- SHA-256 integrity verification.
- Documented observations and scientific limitations.

## Explore the Repository

| Section | Contents |
| --- | --- |
| [Architecture](architecture/README.md) | Execution model and topologies |
| [Architectural findings](analysis/architectural-findings.md) | Principal conclusions |
| [Environment](environment/README.md) | Hosts, kernels and platforms |
| [Configuration profiles](environment/configuration-profiles.md) | Cilium datapath parameters |
| [Methodology](experiments/README.md) | Experimental research design |
| [Reproduction guide](experiments/reproduction.md) | Instrumentation workflow |
| [Scripts](scripts/README.md) | Kernel instrumentation |
| [Evidence matrix](analysis/evidence-matrix.md) | Experimental traceability |
| [Execution event index](analysis/event-index.md) | Direct links to observed events |
| [Experimental evidence](evidence/README.md) | Published experimental records |
| [Technical references](documentation/references.md) | Supporting documentation |

## Verify the Evidence

From the repository root:

    sha256sum -c evidence/SHA256SUMS

Published evidence is pseudonymized.

Original acquisitions are preserved privately.
Publication transformations and interpretation
boundaries are documented.

## Scientific Scope

The experiments investigate execution semantics,
not comparative networking performance.

They do not establish universal Cilium behaviour,
end-to-end zero-copy or exhaustive tracing coverage.

The reproduction guide describes the experimental
workflow but does not yet provide automated
laboratory reconstruction.

## Architectural Contribution

Network Execution Lab is an independent architectural
investigation intended for network engineers,
infrastructure architects and technology professionals.

Its purpose is to bridge traditional networking
knowledge with the execution realities of modern
programmable infrastructure.

PWRU, bpftrace and packet captures provide complementary
technical observations. The contribution of this project
lies in connecting those observations through a common
architectural reading framework:

**WHERE - WHEN - WHAT - FUNCTIONAL ROLE**

The objective is to understand where network functions
execute, when they intervene, what representations
they process and which functional roles they perform.

This repository accompanies a series of architectural
publications. It provides supporting evidence, technical
context and selected experimental procedures.

It is not a Kubernetes distribution, an automated
deployment framework or a comparative performance benchmark.

See [Architectural Claims and Supporting Evidence](analysis/claim-to-evidence.md).

## Architectural Perspective

IP has not disappeared.

What has changed is where, when and how
its semantics can be executed.

## About

Independent architectural and experimental investigation
by Kamel Sadani.

Connecting traditional network engineering with
Linux, Kubernetes and programmable networking.

This project is not affiliated with or endorsed
by the referenced technology vendors.

## Status

Experimental acquisitions completed.

Public release preparation in progress.

## Reproduction and Limitations

- [Experimental Runbook](experiments/runbook.md)
- [Scientific limitations](analysis/limitations.md)

## Copyright and Intellectual Property

Copyright © 2026 Kamel Sadani. All rights reserved
in original materials to the extent of the author's rights.

This repository supports public technical consultation
and professional architectural discussion.

Individual components may be released under separate
licenses in the future.

Professional collaboration and partnership inquiries
are welcome.

See [Copyright and Intellectual Property](COPYRIGHT.md)
for the complete policy.
