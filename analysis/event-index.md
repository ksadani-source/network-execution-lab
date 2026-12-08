# Kernel Execution Event Index

Direct links to representative events in the
published experimental records.

These links identify selected function occurrences.
They do not independently establish a continuous
packet path or persistent kernel object identity.

A transaction port may no longer be visible after
encapsulation or another representation change.

| Scenario | Host | Run | Event | Evidence |
| --- | --- | --- | --- | --- |
| A | TURKU | 39004 | `loopback_xmit` | [Line 26](../evidence/A/pwru-correlation-39004.log#L26) |
| A | TURKU | 39004 | `eth_type_trans` | [Line 29](../evidence/A/pwru-correlation-39004.log#L29) |
| A | TURKU | 39004 | `__netif_rx` | [Line 30](../evidence/A/pwru-correlation-39004.log#L30) |
| A | TURKU | 39004 | `tcp_v4_do_rcv` | [Line 52](../evidence/A/pwru-correlation-39004.log#L52) |
| B | TURKU | 39105 | `ip_local_out` | [Line 6](../evidence/B/pwru-correlation-39105.log#L6) |
| B | TURKU | 39105 | `__dev_queue_xmit` | [Line 20](../evidence/B/pwru-correlation-39105.log#L20) |
| B | TURKU | 39105 | `__bpf_redirect` | [Line 50](../evidence/B/pwru-correlation-39105.log#L50) |
| B | TURKU | 39105 | `ip_rcv` | [Line 72](../evidence/B/pwru-correlation-39105.log#L72) |
| B | TURKU | 39105 | `tcp_v4_do_rcv` | [Line 95](../evidence/B/pwru-correlation-39105.log#L95) |
| C | TURKU | 39211 | `iptunnel_xmit` | [Line 61](../evidence/C/pwru-hp-39211.log#L61) |
| C | TURKU | 39211 | `dev_hard_start_xmit` | [Line 30](../evidence/C/pwru-hp-39211.log#L30) |
| C | KUHMO | 39211 | `eth_type_trans` | [Line 11](../evidence/C/pwru-dell-39211.log#L11) |
| C | KUHMO | 39211 | `gro_cells_receive` | [Line 12](../evidence/C/pwru-dell-39211.log#L12) |
| C | KUHMO | 39211 | `__bpf_redirect` | [Line 26](../evidence/C/pwru-dell-39211.log#L26) |
| C | KUHMO | 39211 | `veth_xmit` | [Line 35](../evidence/C/pwru-dell-39211.log#L35) |
| C | KUHMO | 39211 | `ip_rcv` | [Line 46](../evidence/C/pwru-dell-39211.log#L46) |
| C | KUHMO | 39211 | `tcp_v4_do_rcv` | [Line 69](../evidence/C/pwru-dell-39211.log#L69) |
| C | TURKU | 39215 | `iptunnel_xmit` | [Line 61](../evidence/C/pwru-correlation-hp-39215.log#L61) |
| C | TURKU | 39215 | `dev_hard_start_xmit` | [Line 30](../evidence/C/pwru-correlation-hp-39215.log#L30) |
| C | KUHMO | 39215 | `veth_xmit` | [Line 30](../evidence/C/pwru-correlation-dell-39215.log#L30) |
| C | KUHMO | 39215 | `tcp_v4_do_rcv` | [Line 64](../evidence/C/pwru-correlation-dell-39215.log#L64) |

## Interpretation

Correlate these events with the scoped hexadecimal
aliases, protocol tuples and execution contexts
in the corresponding experimental records.

See the [Evidence Matrix](evidence-matrix.md).

## Cilium eBPF Execution Events

| Scenario | Host | Run | Event | Evidence |
| --- | --- | --- | --- | --- |
| B | TURKU | 39105 | `cil_from_container` | [Line 42](../evidence/B/pwru-correlation-39105.log#L42) |
| C | TURKU | 39211 | `cil_from_container` | [Line 42](../evidence/C/pwru-hp-39211.log#L42) |
| C | TURKU | 39211 | `cil_to_overlay` | [Line 49](../evidence/C/pwru-hp-39211.log#L49) |
| C | TURKU | 39211 | `cil_to_netdev` | [Line 76](../evidence/C/pwru-hp-39211.log#L76) |
| C | KUHMO | 39211 | `cil_from_overlay` | [Line 19](../evidence/C/pwru-dell-39211.log#L19) |
| C | TURKU | 39215 | `cil_from_container` | [Line 42](../evidence/C/pwru-correlation-hp-39215.log#L42) |
| C | TURKU | 39215 | `cil_to_overlay` | [Line 49](../evidence/C/pwru-correlation-hp-39215.log#L49) |
| C | KUHMO | 39215 | `cil_from_overlay` | [Line 14](../evidence/C/pwru-correlation-dell-39215.log#L14) |
