# Network Configuration Profiles

## Scenarios A and B

Platform: KIND on TURKU.

Observed Cilium configuration:

| Parameter | Value |
| --- | --- |
| Cilium version | 1.20.3 |
| Datapath mode | veth |
| Routing mode | tunnel |
| Tunnel protocol | VXLAN |
| Kube-proxy replacement | true |
| Socket load balancing | true |
| Host firewall | false |
| IPv4 | true |
| IPv6 | false |

## Scenario C

Platform: kubeadm on TURKU and KUHMO.

Recorded Cilium configuration:

| Parameter | Value |
| --- | --- |
| Cilium version | 1.20.3 |
| Datapath mode | veth |
| Routing mode | tunnel |
| Tunnel protocol | VXLAN |
| Kube-proxy replacement | true |
| Observed VXLAN UDP destination port | 8472 |

## Configuration versus Execution

A configured tunnel does not imply that every
communication traverses that tunnel.

The effective execution path depends on endpoint
placement and datapath decisions.

Scenario A observes loopback communication.

Scenario B observes software forwarding between
network namespaces within a shared Linux kernel.

Scenario C observes VXLAN encapsulation and
communication between distinct Linux kernels.

## Publication Policy

This document contains selected configuration
parameters rather than complete configuration dumps.

Credentials, kubeconfig files, certificates and
private infrastructure identifiers are excluded.

The profiles describe the investigated environments.
They are not complete deployment manifests.
