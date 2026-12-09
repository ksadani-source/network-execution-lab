# Experimental Runbook

## Purpose and Validation Status

This runbook describes how to repeat the analytical
experiments in an equivalent, already provisioned
Kubernetes environment.

It combines recorded instrumentation commands with
reconstructed operational instructions.

The reconstructed instructions have not yet been
validated as a complete clean-room reproduction.

The seven original recovered instrumentation scripts
remain unchanged.

## 1. Prerequisites

- Dedicated laboratory infrastructure.
- Linux kernel tracing capabilities and BTF.
- Appropriate privileges for kernel instrumentation.
- Kubernetes and Cilium.
- PWRU and bpftrace.
- tcpdump and TShark for Scenario C.
- curl and nginx workloads.
- Access to both kernel hosts for Scenario C.

See:

- [Experimental environment](../environment/README.md)
- [Configuration profiles](../environment/configuration-profiles.md)
- [Instrumentation scripts](../scripts/README.md)

Do not run privileged tracing on production systems
without appropriate authorization.

## 2. Verify Existing Evidence Without a Cluster

From the repository root:

    sha256sum -c evidence/SHA256SUMS

Inspect the published Scenario C capture:

    tshark -n \
      -r evidence/C/physical-correlation-39215-filtered.pcap \
      -d udp.port==8472,vxlan \
      -T fields \
      -e frame.number \
      -e frame.len \
      -e vxlan.vni \
      -e tcp.flags \
      -e tcp.len

Expected:

- 27 successful SHA-256 integrity checks.
- 12 selected frames in the derived capture.
- Forward VNI 16546 and reverse VNI 21161.
- TCP payload lengths of 75, 239 and 896 bytes.
- HTTP request GET / and response HTTP 200.

Inspect the application protocol:

    tshark -n \
      -r evidence/C/physical-correlation-39215-filtered.pcap \
      -d udp.port==8472,vxlan \
      -Y http \
      -T fields \
      -e frame.number \
      -e http.request.method \
      -e http.response.code

Expected request: frame 4.
Expected HTTP response dissection: frame 8.

The response spans multiple TCP segments.

These checks validate published records.
They do not reproduce the original experiments.

## 3. Prepare a Private Output Directory

On each instrumentation host, create a new output
directory outside the Git repository:

    umask 077
    OUT=$(mktemp -d "$HOME/network-execution-run.XXXXXX")
    echo "$OUT"

Use the resulting directory for all raw logs from
the corresponding run.

Repeat the variable assignment in each terminal
as necessary.

Never overwrite historical experimental records.

## 4. Scenario A - Intra-Pod

### Topology

- Host: TURKU.
- Platform: KIND.
- Pod: backend-pod.
- Communication: 127.0.0.1:80.
- One network namespace and one Linux kernel.

### Preflight

On TURKU:

    kubectl --context kind-lab-cilium get nodes -o wide
    kubectl --context kind-lab-cilium get pods -o wide

Confirm that curl and nginx are available inside
the intended Pod and that nginx listens on port 80.

### A.1 - Execution Fingerprint

Transaction: 39004.

Terminal 1 - TURKU:

    sudo pwru \
      --filter-track-skb \
      --filter-trace-tc \
      --output-meta \
      --output-tuple \
      --output-tcp-flags \
      --timestamp absolute \
      'tcp and port 39004 and port 80' \
      2>&1 | tee "$OUT/pwru-A-39004.log"

Terminal 2 - Application traffic:

    kubectl --context kind-lab-cilium \
      exec backend-pod -- \
      curl -sS --max-time 10 \
      --local-port 39004 \
      -o /dev/null \
      -w 'HTTP=%{http_code}\n' \
      http://127.0.0.1/

Stop the tracing process with Ctrl-C after the run.

Expected qualitative observations:

- HTTP 200.
- loopback_xmit.
- eth_type_trans.
- Local receive-side processing.
- tcp_v4_do_rcv.

Historical evidence:

- [PWRU](../evidence/A/pwru-correlation-39004.log)
- [Application](../evidence/A/application-correlation-39004.log)

### A.2 - Packet Representation Lifecycle

Transaction: 39006.

Terminal 1:

    sudo bpftrace scripts/A/memory-lifecycle-A-39006.bt \
      2>&1 | tee "$OUT/memory-A-39006.log"

Terminal 2:

    kubectl --context kind-lab-cilium \
      exec backend-pod -- \
      curl -sS --max-time 10 \
      --local-port 39006 \
      -o /dev/null \
      -w 'HTTP=%{http_code}\n' \
      http://127.0.0.1/

Expected qualitative observations:

- SKB allocation and cloning.
- Shared HEAD references at cloning time.
- Selected application-facing data copy operations.

Historical evidence:

- [Memory trace](../evidence/A/memory-lifecycle-39006.log)

### A.3 - Correlation Ladder

Historical transaction: 39004.

The original socket trace is available.

The exact original socket tracing script has not
been recovered into this repository.

Consequently, the complete original A.3
instrumentation cannot yet be reproduced verbatim.

Historical evidence:

- [Socket trace](../evidence/A/socket-correlation-39004.log)
- [PWRU trace](../evidence/A/pwru-correlation-39004.log)

## 5. Scenario B - Inter-Pod, Intra-Node

### Topology

- Host: TURKU.
- Platform: KIND.
- Client: fingerprint-client.
- Server: backend-pod.
- Distinct Pod network namespaces.
- Shared Linux kernel.

Historical Pod addresses:

- Client: 10.0.0.232.
- Server: 10.0.0.173.

Pod addresses may change during reconstruction.

### Preflight

    kubectl --context kind-lab-cilium get pods -o wide

Both Pods must be on the same Kubernetes node.

Determine the current server address:

    SERVER=$(kubectl --context kind-lab-cilium \
      get pod backend-pod \
      -o jsonpath='{.status.podIP}')

### B.1 - Execution Fingerprint

Transaction: 39105.

Terminal 1:

    sudo pwru \
      --filter-track-skb \
      --filter-trace-tc \
      --output-meta \
      --output-tuple \
      --output-tcp-flags \
      --timestamp absolute \
      'tcp and port 39105 and port 80' \
      2>&1 | tee "$OUT/pwru-B-39105.log"

Terminal 2:

    kubectl --context kind-lab-cilium \
      exec fingerprint-client -- \
      curl -sS --max-time 10 \
      --local-port 39105 \
      -o /dev/null \
      -w 'HTTP=%{http_code}\n' \
      "http://$SERVER/"

Expected qualitative observations:

- HTTP 200.
- ip_local_out.
- __dev_queue_xmit.
- Cilium endpoint processing.
- __bpf_redirect.
- Destination-side IP and TCP processing.

Historical evidence:

- [PWRU](../evidence/B/pwru-correlation-39105.log)
- [Application](../evidence/B/application-correlation-39105.log)

### B.2 - Packet Representation Lifecycle

Transaction: 39106.

Terminal 1:

    sudo bpftrace scripts/B/memory-lifecycle-B-39106.bt \
      2>&1 | tee "$OUT/memory-B-39106.log"

Terminal 2:

    kubectl --context kind-lab-cilium \
      exec fingerprint-client -- \
      curl -sS --max-time 10 \
      --local-port 39106 \
      -o /dev/null \
      -w 'HTTP=%{http_code}\n' \
      "http://$SERVER/"

Expected qualitative observations:

- Distinct original and cloned SKB references.
- Shared HEAD references at cloning time.
- Selected skb_copy_datagram_iter events.

Historical evidence:

- [Memory trace](../evidence/B/memory-lifecycle-39106.log)

### B.3 - Correlation Ladder

Transaction: 39107.

Terminal 1:

    sudo bpftrace scripts/B/socket-correlation-B-39107.bt \
      2>&1 | tee "$OUT/socket-B-39107.log"

Terminal 2:

    sudo pwru \
      --filter-track-skb \
      --filter-trace-tc \
      --output-meta \
      --output-tuple \
      --output-tcp-flags \
      --timestamp absolute \
      'tcp and port 39107 and port 80' \
      2>&1 | tee "$OUT/pwru-B-39107.log"

Terminal 3:

    kubectl --context kind-lab-cilium \
      exec fingerprint-client -- \
      curl -sS --max-time 10 \
      --local-port 39107 \
      -o /dev/null \
      -w 'HTTP=%{http_code}\n' \
      "http://$SERVER/"

Start both tracing tools before generating traffic.

Expected qualitative observations:

- Selected socket connection events.
- Cgroup BPF dispatcher execution.
- TCP send and receive operations.
- Correlatable local SKB references.

Historical evidence:

- [Socket trace](../evidence/B/socket-correlation-39107.log)
- [PWRU trace](../evidence/B/pwru-correlation-39107.log)

Do not assume that separately recorded application
success logs establish simultaneous acquisition.

## 6. Scenario C - Inter-Node

### Topology

- TURKU: native Linux.
- KUHMO: WSL2 mirrored networking.
- Two distinct Linux kernels.
- kubeadm Kubernetes cluster.
- Client on TURKU.
- Server on KUHMO.
- Cilium VXLAN datapath.

Historical Pod addresses:

- Client: 172.30.1.211.
- Server: 172.30.0.60.

Historical underlay addresses:

- TURKU: 192.168.1.49.
- KUHMO: 192.168.1.23.

### Preflight

On TURKU, using the historical laboratory kubeconfig
location as an example:

    kubectl --kubeconfig "$HOME/.kube/lab-c.conf" \
      get nodes -o wide

    kubectl --kubeconfig "$HOME/.kube/lab-c.conf" \
      get pods -o wide

Confirm that both nodes are Ready and that the
client and server occupy different nodes.

Determine the current server Pod address:

    SERVER=$(kubectl \
      --kubeconfig "$HOME/.kube/lab-c.conf" \
      get pod backend-pod \
      -o jsonpath='{.status.podIP}')

The kubeconfig itself is not part of this repository.

### C.1 - Network Execution Fingerprint

#### PWRU run: 39211

On TURKU:

    sudo pwru \
      --filter-track-skb \
      --filter-trace-tc \
      --output-meta \
      --output-tuple \
      --output-tcp-flags \
      --timestamp absolute \
      'tcp and port 39211 and port 80' \
      2>&1 | tee "$OUT/pwru-TURKU-39211.log"

On KUHMO:

    sudo pwru \
      --backend=kprobe \
      --filter-track-skb \
      --filter-trace-tc \
      --output-meta \
      --output-tuple \
      --output-tcp-flags \
      --timestamp absolute \
      'tcp and port 39211 and port 80' \
      2>&1 | tee "$OUT/pwru-KUHMO-39211.log"

Application terminal on TURKU:

    kubectl --kubeconfig "$HOME/.kube/lab-c.conf" \
      exec fingerprint-client -- \
      curl -sS --max-time 10 \
      --local-port 39211 \
      -o /dev/null \
      -w 'HTTP=%{http_code}\n' \
      "http://$SERVER/"

Expected observations:

- Source-side Cilium endpoint and overlay processing.
- VXLAN encapsulation and transmission path.
- Destination-side overlay and receive processing.
- Independent kernel representations.

Historical evidence:

- [TURKU](../evidence/C/pwru-hp-39211.log)
- [KUHMO](../evidence/C/pwru-dell-39211.log)

#### bpftrace run: 39213

On TURKU:

    sudo bpftrace scripts/C/fingerprint-client.bt \
      2>&1 | tee "$OUT/fingerprint-TURKU-39213.log"

On KUHMO:

    sudo bpftrace scripts/C/fingerprint-server.bt \
      2>&1 | tee "$OUT/fingerprint-KUHMO-39213.log"

Application terminal:

    kubectl --kubeconfig "$HOME/.kube/lab-c.conf" \
      exec fingerprint-client -- \
      curl -sS --max-time 10 \
      --local-port 39213 \
      -o /dev/null \
      -w 'HTTP=%{http_code}\n' \
      "http://$SERVER/"

These scripts filter by process name rather than
transaction port.

Use an otherwise quiet laboratory to minimize
unrelated matching activity.

Historical evidence:

- [TURKU](../evidence/C/fingerprint-hp-39213.log)
- [KUHMO](../evidence/C/fingerprint-dell-39213.log)

### C.2 - Packet Representation Lifecycle

Transaction: 39214.

On each kernel host:

    sudo bpftrace scripts/C/memory-lifecycle-C-39214.bt \
      2>&1 | tee "$OUT/memory-C-39214.log"

Application terminal:

    kubectl --kubeconfig "$HOME/.kube/lab-c.conf" \
      exec fingerprint-client -- \
      curl -sS --max-time 10 \
      --local-port 39214 \
      -o /dev/null \
      -w 'HTTP=%{http_code}\n' \
      "http://$SERVER/"

Expected observations:

- Local SKB allocation and cloning.
- Local sharing and copying operations.
- Distinct kernel address spaces.

Historical evidence:

- [TURKU](../evidence/C/memory-lifecycle-hp-39214.log)
- [KUHMO](../evidence/C/memory-lifecycle-dell-39214.log)

### C.3 - Correlation Ladder

Transaction: 39215.

Start socket tracing on both kernel hosts:

    sudo bpftrace scripts/C/socket-correlation-C-39215.bt \
      2>&1 | tee "$OUT/socket-C-39215.log"

Start PWRU on both hosts using the C.1 commands,
with transaction port 39215 instead of 39211.

Retain the KUHMO kprobe backend where required.

On TURKU, start the underlay capture in a separate
terminal.

Set INTERFACE, TURKU_IP and KUHMO_IP to the actual
laboratory interface and underlay addresses.

    sudo tcpdump -U -nni "$INTERFACE" \
      -w "$OUT/physical-C-39215.pcap" \
      "udp port 8472 and host $TURKU_IP and host $KUHMO_IP"

After all instruments are ready, generate traffic:

    kubectl --kubeconfig "$HOME/.kube/lab-c.conf" \
      exec fingerprint-client -- \
      curl -sS --max-time 10 \
      --local-port 39215 \
      -o /dev/null \
      -w 'HTTP=%{http_code}\n' \
      "http://$SERVER/"

Stop all instruments after the transaction.

Inspect the raw capture locally:

    tshark -n \
      -r "$OUT/physical-C-39215.pcap" \
      -d udp.port==8472,vxlan \
      -Y 'vxlan && tcp.port == 39215 && tcp.port == 80' \
      -T fields \
      -e frame.number \
      -e frame.len \
      -e vxlan.vni \
      -e tcp.flags \
      -e tcp.len

Historical evidence:

- [TURKU socket trace](../evidence/C/socket-correlation-hp-39215.log)
- [KUHMO socket trace](../evidence/C/socket-correlation-dell-39215.log)
- [TURKU PWRU](../evidence/C/pwru-correlation-hp-39215.log)
- [KUHMO PWRU](../evidence/C/pwru-correlation-dell-39215.log)
- [Derived PCAP](../evidence/C/physical-correlation-39215-filtered.pcap)

The original experiment recorded 113 frames,
of which 12 were selected for publication.

Frame counts, payload sizes, addresses, VNI values,
timestamps and kernel references may differ in a new run.

## 7. Cleanup

After each experiment:

1. Stop PWRU, bpftrace and tcpdump using Ctrl-C
   in their respective terminals.
2. Confirm that the tracing processes have exited.
3. Preserve raw output in private storage.
4. Record the actual versions and parameters.
5. Apply the publication confidentiality policy
   before sharing experimental data.

Do not delete an existing cluster or modify its
networking configuration as part of tracing cleanup.

Cluster teardown is a separate infrastructure
operation and depends on the deployment method.

## 8. Reproduction Acceptance Criteria

Successful reproduction means observing the
expected qualitative mechanisms under equivalent
conditions.

It does not require identical kernel pointers,
timestamps, PIDs, interface indices, event counts,
packet lengths or checksums.

See:

- [Evidence matrix](../analysis/evidence-matrix.md)
- [Execution event index](../analysis/event-index.md)
- [Scientific limitations](../analysis/limitations.md)

## 9. Remaining Reconstruction Work

The complete provisioning procedure, original
deployment manifests and historical tool versions
remain to be documented.

This runbook does not automate cluster installation.

The PWRU and curl invocation examples are operational
reconstructions where exact historical commands are
not independently preserved.

Check tool compatibility before execution.


## Publication Scope

This runbook is supplementary documentation for the
companion repository of Article 03.

It provides operational guidance but does not constitute
a supported installation or training product.

Complete automated reconstruction of the laboratory
is outside the scope of this publication.
