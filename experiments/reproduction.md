# Experimental Reproduction Guide

## Scope

This guide describes how to repeat the analytical
experiments using equivalent laboratory environments.

It is not yet a turnkey cluster installation procedure.

## Prerequisites

- Linux with appropriate tracing capabilities.
- Kubernetes and Cilium.
- PWRU.
- bpftrace.
- tcpdump and TShark.
- curl and nginx workloads.
- Privileges required by the instrumentation.

Kernel function availability and tracing compatibility
must be checked on the target environment.

## Experimental Transactions

| Scenario | Analytical axis | Source port |
| --- | --- | --- |
| A | Execution fingerprint and correlation | 39004 |
| A | Packet representation lifecycle | 39006 |
| B | Execution fingerprint | 39105 |
| B | Packet representation lifecycle | 39106 |
| B | Correlation ladder | 39107 |
| C | Execution fingerprint - PWRU | 39211 |
| C | Execution fingerprint - bpftrace | 39213 |
| C | Packet representation lifecycle | 39214 |
| C | Correlation ladder | 39215 |

Different source ports identify separate experimental runs.

They must not be interpreted as simultaneous observations.

## Instrumentation Workflow

1. Confirm endpoint placement and addresses.
2. Select the transaction and corresponding scripts.
3. Start the relevant instrumentation.
4. Generate controlled HTTP traffic.
5. Stop instrumentation after the transaction.
6. Correlate observations within their valid scope.
7. Preserve original experimental records privately.
8. Prepare publication-safe derived evidence.

## Available Scripts

### Scenario A

- [Memory lifecycle](../scripts/A/memory-lifecycle-A-39006.bt)

### Scenario B

- [Memory lifecycle](../scripts/B/memory-lifecycle-B-39106.bt)
- [Socket correlation](../scripts/B/socket-correlation-B-39107.bt)

### Scenario C

- [Client fingerprint](../scripts/C/fingerprint-client.bt)
- [Server fingerprint](../scripts/C/fingerprint-server.bt)
- [Memory lifecycle](../scripts/C/memory-lifecycle-C-39214.bt)
- [Socket correlation](../scripts/C/socket-correlation-C-39215.bt)

The exact original Scenario A socket tracing script
is not currently included.

## Execution Examples

Run the selected bpftrace script on the appropriate
kernel host before generating application traffic.

Example:

    sudo bpftrace scripts/B/memory-lifecycle-B-39106.bt

For Scenario C, run the relevant instrumentation on
both participating kernel hosts.

Script paths must be adapted to each local installation.

Some scripts contain fixed transaction ports.
These filters must match the generated traffic.

## PWRU Tracing

Representative command for Scenario C:

    sudo pwru \
      --filter-track-skb \
      --filter-trace-tc \
      --output-meta \
      --output-tuple \
      --output-tcp-flags \
      --timestamp absolute \
      'tcp and port 39215 and port 80'

The actual executable path depends on the installation.

The KUHMO acquisition used the kprobe backend.

## Network Capture

Representative capture command for Scenario C:

    sudo tcpdump -U -nni INTERFACE \
      -w PRIVATE_OUTPUT.pcap \
      'udp port 8472 and host 192.168.1.49 and host 192.168.1.23'

Replace INTERFACE with the selected host interface.

Keep raw output outside the public repository.

## Evidence Interpretation

Kernel pointers are local observations.

Pointer equality does not establish permanent identity.

Process-filtered probes do not cover every execution
context.

Shared HEAD values demonstrate sharing at the
observed cloning operation, not end-to-end zero-copy.

Packet capture at a host interface is not equivalent
to an independent physical network tap.

No cross-host latency comparison is claimed.

Application success and tracing records must not
be assumed simultaneous without supporting evidence.

## Verify Published Evidence

From the repository root:

    sha256sum -c evidence/SHA256SUMS

## Remaining Reproducibility Details

- Complete original deployment manifests.
- Exact instrumentation tool versions.
- Full environment reconstruction instructions.
- Original command provenance where available.

See the evidence matrix for the relationship between
observations and architectural interpretations.

## Operational Runbook

See the [Experimental Runbook](runbook.md) for transaction-specific instructions, expected observations and cleanup.
