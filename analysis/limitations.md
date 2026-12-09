# Scientific and Experimental Limitations

## Scope of the Investigation

This project investigates selected network execution
mechanisms under documented laboratory conditions.

It is a qualitative experimental investigation,
not a performance benchmark or a universal model
of Kubernetes networking.

## Environmental Differences

Scenarios A and B use KIND on TURKU.

Scenario C uses kubeadm across TURKU and KUHMO.

TURKU runs native Linux.

KUHMO runs Linux under WSL2 mirrored networking.

Kernel versions and container runtime versions differ.

The experiments are not controlled comparisons
of otherwise identical systems.

No performance superiority or causal attribution
to a single environmental variable is claimed.

## Instrumentation Coverage

PWRU observes selected SKB-related execution events.

bpftrace probes observe selected kernel functions
and execution contexts.

Process filters, transaction filters, kernel symbols
and probe availability restrict observation coverage.

Missing observations do not prove that the
corresponding operation did not occur.

Trace counts are not performance measurements.

## Kernel Object Identity

SKB and socket references are valid within a
bounded kernel observation context.

Memory addresses may be reused.

Pointer equality does not establish permanent
object identity.

References from distinct kernels must not be
treated as a shared object namespace.

Shared HEAD values at cloning time do not prove
end-to-end zero-copy.

## Protocol Correlation

Protocol continuity and kernel object continuity
are distinct concepts.

Separate experimental runs are not simultaneous
observations of one transaction.

Correlation relies on protocol tuples, sequence
information where available, execution context,
object references and documented provenance.

No cross-host latency comparison is claimed.

## Packet Capture Boundaries

The Scenario C capture was acquired at a host
network interface.

It is not an independent physical network tap.

Capture lengths and checksum observations may
depend on the capture point and network offloads.

The intra-node observations do not establish the
absence of unrelated physical network traffic.

VNI values alone do not prove Cilium endpoint
identity mappings.

## Observation versus Enforcement

Observing a Cilium program or a BPF dispatcher
establishes execution at the observed point.

It does not independently establish a particular
policy verdict or enforcement decision.

Policy enforcement effectiveness was not evaluated
as part of the three experimental scenarios.

## Repeatability

The repository provides original recovered scripts
and pseudonymized experimental records.

The operational runbook includes reconstructed
instructions whose full clean-room reproduction
has not yet been validated.

The exact original Scenario A socket tracing script
is not currently available in the repository.

## Publication Transformations

Long hexadecimal references are replaced by scoped
aliases in the published logs.

Ethernet MAC addresses are pseudonymized in the
selected packet capture.

These transformations preserve the relationships
described in the evidence documentation.

The published records are derived evidence,
not untouched original acquisitions.

See [Evidence provenance](../evidence/README.md).

## Interpretation Policy

Distinguish:

- Direct experimental observation.
- Interpretation supported by observations.
- Architectural implication.
- Hypothesis requiring further investigation.

The article and repository must preserve these
distinctions.
