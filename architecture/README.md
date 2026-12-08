# Network Execution Architecture

## Central Research Question

Does a packet really travel inside a Kubernetes node?

The question distinguishes protocol behaviour from
the implementation and execution of that behaviour.

## Four Complementary Perspectives

| Perspective | Primary concern |
| --- | --- |
| TCP/IP protocol semantics | Communication rules |
| Socket API | Application programming interface |
| Linux kernel execution | Functions and kernel representations |
| Physical transmission | Signals and network frames |

These perspectives describe different aspects
of the same communication.

They are not additional layers of the OSI model.

![Four complementary perspectives](figures/fig-01-four-perspectives.png)

*Figure 1 — Four complementary perspectives of networking.*

## Experimental Topologies

![Experimental topologies](figures/fig-02-experimental-topologies.png)

*Figure 2 — Experimental scenarios A, B and C.*

## Scenario A - Intra-Pod

- Host: TURKU.
- Endpoint: backend-pod.
- Communication: loopback.
- Address: 127.0.0.1.
- One Linux kernel and one network namespace.

## Scenario B - Inter-Pod, Intra-Node

- Host: TURKU.
- Client: fingerprint-client.
- Server: backend-pod.
- Client Pod IP: 10.0.0.232.
- Server Pod IP: 10.0.0.173.
- Distinct network namespaces.
- Shared Linux kernel.
- Observed software datapath through veth and Cilium.

## Scenario C - Inter-Node

- Client host: TURKU.
- Server host: KUHMO.
- Client Pod IP: 172.30.1.211.
- Server Pod IP: 172.30.0.60.
- Two distinct Linux kernels.
- VXLAN encapsulation over UDP 8472.
- Host interface packet capture.

KUHMO operates under WSL2 mirrored networking.

## Experimental Evidence

### Network Execution Fingerprint

![Network Execution Fingerprint](figures/fig-03-network-execution-fingerprint.png)

*Figure 3 — Network Execution Fingerprint.*

### Packet Representation Lifecycle

![Packet Representation Lifecycle](figures/fig-04-packet-representation-lifecycle.png)

*Figure 4 — Packet Representation Lifecycle.*

### Correlation Ladder

![Correlation Ladder](figures/fig-05-correlation-ladder.png)

*Figure 5 — Correlation Ladder.*

## Analytical Framework

WHERE - WHEN - WHAT

| Dimension | Question |
| --- | --- |
| WHERE | At which execution location? |
| WHEN | At which stage of communication? |
| WHAT | On which object or representation? |
| FUNCTIONAL ROLE | Which network function is performed? |

The functional role gives these three execution
dimensions architectural meaning.

## Key Distinctions

Protocol continuity does not imply continuity
of the kernel object.

Packet representation in memory does not imply
physical network transmission.

Programmable networking changes where, when and
how network functions can be executed and observed.

## Evidence

- [Experimental methodology](../experiments/README.md)
- [Evidence matrix](../analysis/evidence-matrix.md)
- [Configuration profiles](../environment/configuration-profiles.md)
- [Experimental records](../evidence/)
