# Experimental Environment

## Topologies

| Scenario | Communication | Platform | Linux kernels |
| --- | --- | --- | --- |
| A | Intra-Pod | KIND on TURKU | 1 |
| B | Inter-Pod, intra-node | KIND on TURKU | 1 |
| C | Inter-node | kubeadm on TURKU and KUHMO | 2 |

## Physical Hosts

| Component | TURKU | KUHMO |
| --- | --- | --- |
| Architecture | x86_64 | x86_64 |
| Operating system | Ubuntu 24.04.5 LTS | Ubuntu 24.04.4 LTS |
| Execution environment | Native Linux | WSL2 mirrored networking |
| Linux kernel | 7.0.0-44-generic | 6.6.87.2-microsoft-standard-WSL2 |
| Containerd (Scenario C) | 2.4.2 | 2.2.1 |
| Kubernetes (Scenario C) | 1.35.11 | 1.35.11 |

## Networking

- Cilium version: 1.20.3.
- Scenario A: loopback communication.
- Scenario B: software datapath across network namespaces.
- Scenario C: inter-node VXLAN encapsulation over UDP 8472.
- Direct Pod IP communication in Scenarios B and C.

## Instrumentation

- PWRU: kernel packet execution tracing.
- bpftrace: function calls and kernel object correlation.
- tcpdump: host network interface capture.
- TShark: protocol analysis and capture validation.
- curl and nginx: controlled application traffic.

## Experimental Boundaries

KIND nodes share the physical host Linux kernel.

Scenario C involves two distinct Linux kernels,
with KUHMO operating under WSL2.

The environments are not identical and are not intended
for comparative performance benchmarking.

The experiments investigate execution semantics,
packet representation and protocol continuity.
