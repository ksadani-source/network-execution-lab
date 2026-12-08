# Experimental Evidence

This directory contains selected evidence from
the Network Execution Lab.

## Scenarios

- A: Intra-Pod communication
- B: Inter-Pod communication within one node
- C: Inter-Node communication

## Hostname Mapping

- Legacy filename suffix hp: TURKU
- Legacy filename suffix dell: KUHMO

Original log filenames are preserved for traceability.

## Evidence Inventory

- Scenario A: 5 pseudonymized logs
- Scenario B: 7 pseudonymized logs
- Scenario C: 14 pseudonymized logs
- Scenario C: 1 derived packet capture

## Packet Capture Provenance

Original capture:
physical-correlation-39215.pcap

Original SHA-256:
dc55a6d4b026ae1e365ed48f823949439fc6a0327b436cbecea49541e3f46e89

The original capture is retained in the laboratory.

The derived capture contains 12 frames selected
from the original 113-frame capture.

Original frame numbers: 35-46.
Derived frame numbers: 1-12.

VXLAN destination port: UDP 8472.
TCP experimental transaction: 39215 <-> 80.

Forward VNI: 16546.
Reverse VNI: 21161.

## Integrity Verification

From the repository root:

    sha256sum -c evidence/SHA256SUMS

Checksums establish file integrity relative to
the manifest, not independent proof of authenticity.

## Observation Boundaries

Kernel pointers are local to a kernel and an
observation period.

Different experimental transactions must not
be represented as simultaneous observations.

The packet capture represents traffic observed
at the selected host network interface.

Publication remains subject to confidentiality review.

## Publication Transformations

Public evidence consists of derived experimental records.

Original acquisitions are retained privately outside Git.

Long non-zero hexadecimal values matching the sanitization
pattern are replaced by scoped aliases.

Alias scope: scenario, kernel host and transaction.

Equality relationships are preserved within each scope.
Aliases do not establish persistent object identity.

The public PCAP preserves the 12 selected frames.
Outer and inner Ethernet MAC addresses are pseudonymized.
Non-zero outer UDP checksums are recalculated when required.
Zero IPv4 UDP checksums are preserved.

IP addresses, transport ports, VNI values, timestamps,
TCP sequence numbers and application payload are retained.

The public manifest identifies the transformed files,
not the original acquisitions.

The evidence is pseudonymized, not fully anonymized.
