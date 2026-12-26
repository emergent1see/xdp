# 01 - Architecture

## Logical diagram

```mermaid
flowchart LR
    NET[Lab traffic source / upstream] --> R[Normal forwarding path]
    R --> FW[Firewall / enforcement point]
    FW --> S[Protected UDP test service]

    R -. mirrored copy .-> MON[Monitoring interface]
    MON --> CAP[Packet acquisition]
    CAP --> PARSE[Packet and flow parser]
    PARSE --> FEAT[Rate and baseline features]
    FEAT --> DET[UDP flood detector]
    DET --> DEC{Attack confidence?}
    DEC -->|No| LOG[Record metrics]
    DEC -->|Yes| ALERT[Alert and evidence]
    ALERT --> CTRL[Mitigation controller]
    CTRL --> APPROVAL[Policy validation / approval]
    APPROVAL --> FW
    MGMT[Management interface] --- CAP
    MGMT --- CTRL
```

The dotted monitoring path carries a copy only. The detector must not sit in series with the protected traffic path.

## Components and responsibilities

| Component | Responsibility | Must not do |
|---|---|---|
| Forwarding path | Carry original packets | Depend on detector availability |
| Mirror/TAP source | Copy selected traffic to sensor | Replace normal forwarding |
| Acquisition | Receive packets efficiently | Enforce mitigation |
| Parser/flow tracker | Extract IP/UDP metadata and counters | Trust unvalidated packet fields |
| Feature engine | Compute rates and baselines | Make enforcement changes |
| Detector | Classify likely UDP flood behaviour | Drop original traffic |
| Mitigation controller | Validate, approve, install, expire, and log policy | Accept arbitrary detector strings as firewall commands |
| Firewall | Enforce approved rules | Apply broad, permanent blocks by default |
| Management | SSH/API/metrics and alerts | Carry mirrored high-volume traffic if avoidable |

## Decision flow

1. Collect traffic samples or mirrored packets.
2. Aggregate by time window and destination.
3. Compare current measurements with a learned or configured baseline.
4. Mark an event suspicious only when multiple indicators persist.
5. Produce an alert containing evidence: time window, destination, packet rate, bit rate, source count, and confidence.
6. The controller validates the proposed action against an allowlist and scope.
7. Start in alert-only mode. In a lab, require operator approval before enforcement.
8. Apply a temporary, narrow rule at the firewall and set an expiry.
9. Monitor whether service health improves; remove the rule when the event ends.

## Relationship to the three-NIC concept

For a physical dual-port NIC arrangement, each card has two physical ports. In a VM, a virtual NIC adapter normally appears as one network interface, not as a dual-port card. Therefore, reproducing three dual-port cards means presenting **six virtual network adapters** to the guest, if the hypervisor supports that many. You can also emulate the logical roles with fewer adapters for an initial prototype.

Do not assume that two ports on one physical card automatically appear as one Linux interface. Each port is normally a separate interface.
