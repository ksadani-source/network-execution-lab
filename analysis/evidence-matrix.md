# Experimental Evidence Matrix

## Purpose

This matrix connects architectural claims
to experimental observations and limitations.

## Network Execution Fingerprint

| ID | Scenario | Transaction | Evidence |
| --- | --- | --- | --- |
| E1-A | Intra-Pod | 39004 | [PWRU trace](../evidence/A/pwru-correlation-39004.log) |
| E1-B | Intra-Node | 39105 | [PWRU trace](../evidence/B/pwru-correlation-39105.log) |
| E1-C | Inter-Node | 39211 | [TURKU](../evidence/C/pwru-hp-39211.log), [KUHMO](../evidence/C/pwru-dell-39211.log) |
| E1-C2 | Inter-Node | 39213 | [TURKU](../evidence/C/fingerprint-hp-39213.log), [KUHMO](../evidence/C/fingerprint-dell-39213.log) |

## Packet Representation Lifecycle

| ID | Scenario | Transaction | Evidence |
| --- | --- | --- | --- |
| E2-A | Intra-Pod | 39006 | [Memory trace](../evidence/A/memory-lifecycle-39006.log) |
| E2-B | Intra-Node | 39106 | [Memory trace](../evidence/B/memory-lifecycle-39106.log) |
| E2-C | Inter-Node | 39214 | [TURKU](../evidence/C/memory-lifecycle-hp-39214.log), [KUHMO](../evidence/C/memory-lifecycle-dell-39214.log) |

## Correlation Ladder

| ID | Scenario | Transaction | Evidence |
| --- | --- | --- | --- |
| E3-A | Intra-Pod | 39004 | [Socket trace](../evidence/A/socket-correlation-39004.log) |
| E3-B | Intra-Node | 39107 | [Socket trace](../evidence/B/socket-correlation-39107.log), [PWRU trace](../evidence/B/pwru-correlation-39107.log) |
| E3-C | Inter-Node | 39215 | [Application](../evidence/C/application-39215.log), [PCAP](../evidence/C/physical-correlation-39215-filtered.pcap) |

### E3-C Kernel Evidence

- [TURKU socket trace](../evidence/C/socket-correlation-hp-39215.log)
- [KUHMO socket trace](../evidence/C/socket-correlation-dell-39215.log)
- [TURKU PWRU trace](../evidence/C/pwru-correlation-hp-39215.log)
- [KUHMO PWRU trace](../evidence/C/pwru-correlation-dell-39215.log)

## Interpretation Boundaries

- Protocol continuity does not imply kernel object continuity.
- Shared HEAD values establish sharing at cloning time.
- Shared HEAD values do not establish end-to-end zero-copy.
- Trace event counts are not performance benchmarks.
- Process-filtered probes do not cover every execution context.
- Kernel addresses are not globally unique packet identifiers.
- Separate transactions must remain analytically distinct.
- Host interface capture is not an independent physical tap.
- VNI values alone do not prove endpoint identity mappings.

## Analytical Framework

WHERE - WHEN - WHAT - FUNCTIONAL ROLE

Status: evidence matrix with 29 indexed event references.
These references identify selected occurrences, not
complete transaction paths or persistent object identities.

## Observations and Supported Interpretations

| Evidence | Observed behaviour | Supported interpretation |
| --- | --- | --- |
| E1-A | Loopback execution | Communication within a single network namespace |
| E1-B | SKB processing across veth interfaces and Cilium hooks | Software packet transfer within a shared kernel |
| E1-C | Encapsulation, transmission path and remote kernel processing | Protocol communication across distinct kernels |
| E2-A | Allocation, cloning and shared HEAD | Multiple kernel representations of packet data |
| E2-B | Cloning and application-facing data copying | Representation changes within the intra-node datapath |
| E2-C | Independent kernel object observations | Local object lifecycles on distinct kernels |
| E3-A | Socket and packet tracing | Correlation between programming and execution models |
| E3-B | Socket, SKB and Cilium observations | Correlation across selected execution stages |
| E3-C | Socket traces, PWRU and VXLAN capture | Cross-kernel protocol correlation |

## Representative Execution Events

### Scenario A

- loopback_xmit
- eth_type_trans
- __netif_rx
- tcp_v4_do_rcv

### Scenario B

- ip_local_out
- __dev_queue_xmit
- cil_from_container
- __bpf_redirect
- ip_rcv
- tcp_v4_do_rcv

### Scenario C

- cil_from_container
- cil_to_overlay
- iptunnel_xmit
- cil_to_netdev
- dev_hard_start_xmit
- cil_from_overlay
- veth_xmit
- tcp_v4_do_rcv

These are selected observed events, not exhaustive
or universally applicable call sequences.

## Scenario C - Protocol Correlation

Transaction: TCP 39215 to port 80.

The original capture contains 113 frames.
The selected transaction contains 12 frames.

| Original frame | Public frame | TCP event | Payload bytes |
| --- | --- | --- | --- |
| 35 | 1 | SYN | 0 |
| 36 | 2 | SYN-ACK | 0 |
| 37 | 3 | ACK | 0 |
| 38 | 4 | PSH-ACK | 75 |
| 40 | 6 | PSH-ACK | 239 |
| 42 | 8 | PSH-ACK | 896 |
| 44 | 10 | FIN-ACK | 0 |
| 45 | 11 | FIN-ACK | 0 |
| 46 | 12 | ACK | 0 |

Application protocol: HTTP/1.1.

Request: GET /.

Response: HTTP 200 OK.

Request payload: 75 bytes.

Response payload: 1135 bytes.

Forward VXLAN VNI: 16546.
Reverse VXLAN VNI: 21161.

The public capture retains protocol fields and application
payload while replacing Ethernet MAC addresses.

## Scientific Limitations

The experiments do not establish:

- Universal datapath behaviour across Cilium deployments.
- End-to-end zero-copy.
- Exhaustive kernel execution coverage.
- Performance superiority over alternative datapaths.
- Policy enforcement effectiveness.
- Cross-host latency measurements.
- The complete absence of unrelated physical traffic.

The observations establish execution behaviour
within the investigated configurations.

## Direct Event References

See the [Kernel Execution Event Index](event-index.md)
for direct links to selected events in the published
experimental records.


## Architectural Claims

See [Architectural Claims and Supporting Evidence](claim-to-evidence.md)
for the relationship between observations,
architectural interpretations and their boundaries.
