# Architectural Claims and Supporting Evidence

## Purpose

This document connects the principal architectural
interpretations of Article 03 to the corresponding
experimental observations.

It is intended for network engineers, infrastructure
architects and technology professionals.

## Claim 01 - IP Communication Without Physical Transmission

Scenario A - Transaction 39004.

Observation:
Loopback processing within a single Pod network namespace.

Evidence:

- [Loopback execution](../evidence/A/pwru-correlation-39004.log#L26)
- [TCP receive processing](../evidence/A/pwru-correlation-39004.log#L52)
- [Application result](../evidence/A/application-correlation-39004.log)

Interpretation:
IP communication does not necessarily require
physical network transmission.

Boundary:
This observation does not establish the absence
of unrelated traffic on physical interfaces.

## Claim 02 - Logical Boundaries Within a Shared Kernel

Scenario B - Transaction 39105.

Observation:
Packet representations are processed across Pod
and node network namespaces through the software datapath.

Evidence:

- [IP output](../evidence/B/pwru-correlation-39105.log#L6)
- [Cilium endpoint execution](../evidence/B/pwru-correlation-39105.log#L42)
- [BPF redirection](../evidence/B/pwru-correlation-39105.log#L50)
- [IP receive](../evidence/B/pwru-correlation-39105.log#L72)
- [TCP receive processing](../evidence/B/pwru-correlation-39105.log#L95)
- [Complete execution trace](../evidence/B/pwru-correlation-39105.log)

Interpretation:
A network namespace boundary is not necessarily
a kernel boundary or a physical transmission boundary.

Boundary:
Correlate the scoped SKB aliases, interface metadata
and protocol tuples in the complete trace.

Individual function occurrences alone do not prove
continuous object identity.

## Claim 03 - Packet Representation and Object Lifecycle

Scenarios A, B and C.

Observation:
Selected cloning operations produce distinct SKB
references associated with shared HEAD values.

Application-facing data copying is also observed.

Evidence:

- [Scenario A - 39006](../evidence/A/memory-lifecycle-39006.log)
- [Scenario B - 39106](../evidence/B/memory-lifecycle-39106.log)
- [Scenario C - TURKU](../evidence/C/memory-lifecycle-hp-39214.log)
- [Scenario C - KUHMO](../evidence/C/memory-lifecycle-dell-39214.log)

Instrumentation:

- [Scenario A script](../scripts/A/memory-lifecycle-A-39006.bt)
- [Scenario B script](../scripts/B/memory-lifecycle-B-39106.bt)
- [Scenario C script](../scripts/C/memory-lifecycle-C-39214.bt)

Reading the evidence:
Compare the original and cloned SKB references,
their HEAD references at cloning time and subsequent
data-copy events within the same observation scope.

Interpretation:
Protocol continuity does not imply continuity
of the kernel object.

Boundary:
Shared HEAD values at cloning time do not demonstrate
end-to-end zero-copy or permanent buffer sharing.

## Claim 04 - Programmable Network Execution

Scenarios B and C.

Observation:
Cilium eBPF programs execute at selected points
of the investigated software datapaths.

Evidence:

- [Endpoint execution - B](../evidence/B/pwru-correlation-39105.log#L42)
- [Endpoint execution - C](../evidence/C/pwru-hp-39211.log#L42)
- [Overlay preparation - C](../evidence/C/pwru-hp-39211.log#L49)
- [Network device processing - C](../evidence/C/pwru-hp-39211.log#L76)
- [Remote overlay processing - C](../evidence/C/pwru-dell-39211.log#L19)

Interpretation:
Network functions can execute at different locations
and stages of packet processing.

Boundary:
Observing a program establishes its execution,
not a particular policy decision or enforcement result.

## Claim 05 - Protocol Continuity Across Independent Kernels

Scenario C - Transaction 39215.

Observation:
Application activity, local socket operations,
kernel execution and VXLAN protocol observations
can be correlated across two Linux kernels.

Evidence:

- [Application result](../evidence/C/application-39215.log)
- [TURKU socket trace](../evidence/C/socket-correlation-hp-39215.log)
- [KUHMO socket trace](../evidence/C/socket-correlation-dell-39215.log)
- [TURKU execution trace](../evidence/C/pwru-correlation-hp-39215.log)
- [KUHMO execution trace](../evidence/C/pwru-correlation-dell-39215.log)
- [Derived packet capture](../evidence/C/physical-correlation-39215-filtered.pcap)
- [Socket correlation script](../scripts/C/socket-correlation-C-39215.bt)

The public capture contains twelve selected frames.

Frame 1: TCP SYN.
Frame 4: 75 bytes of request payload.
Frame 6: 239 bytes of response payload.
Frame 8: 896 bytes of response payload.
Frames 10-12: connection termination.

Interpretation:
Communication across independent kernels relies
on protocol continuity, not shared memory-object identity.

Boundary:
Kernel references remain local to each observation scope.
The capture was obtained at a host interface,
not from an independent physical network tap.

## Architectural Reading Framework

WHERE - WHEN - WHAT - FUNCTIONAL ROLE

- WHERE: execution domain and location.
- WHEN: stage of communication.
- WHAT: representation or object being processed.
- FUNCTIONAL ROLE: operation or network function performed.

The framework connects the observations provided by
different instruments into an architectural interpretation.

It does not replace TCP/IP, introduce a new networking
protocol or establish universal datapath behaviour.

## Additional Material

- [Architectural findings](architectural-findings.md)
- [Evidence matrix](evidence-matrix.md)
- [Execution event index](event-index.md)
- [Experimental limitations](limitations.md)
- [Evidence provenance](../evidence/README.md)
