# UDP Flood Detection and Mitigation Lab

## Goal
Build a small, defensive DDoS-monitoring prototype for an isolated lab. The first scenario is a UDP flood against a test service. The system observes traffic, detects abnormal rates, raises an alert, and (in the mitigation phase) asks a separate enforcement component to apply a narrowly scoped firewall policy.

**Important:** Start in an isolated host-only/internal virtual network with test machines you own. Do not generate flood traffic against public systems, ISP networks, or third parties. Begin in alert-only mode. Do not connect experimental inline rules to a production network.

## Design principles
1. The original traffic path must not depend on the detector.
2. The detector receives a copy of traffic and does not forward or drop original packets.
3. Detection and enforcement are separate responsibilities.
4. Rules should be time-limited, logged, reversible, and scoped to the test destination.
5. Upstream mitigation is required if an attack saturates the ISP-facing link before traffic reaches the protected edge.

## Documents
- `01-architecture.md`: logical design and traffic paths.
- `02-udp-flood-detection.md`: what to measure and how to decide.
- `03-mitigation-policy.md`: staged response and example defensive policy.
- `04-ubuntu-vm-lab.md`: VM network layout and implementation steps.
- `05-test-plan.md`: safe validation and acceptance criteria.

## Suggested implementation sequence
1. Create an isolated virtual network and verify normal connectivity.
2. Capture packets on the monitoring interface.
3. Calculate UDP packet rate, bit rate, destination concentration, and source distribution.
4. Run detection in alert-only mode and establish a normal baseline.
5. Test with controlled, low-rate traffic from a lab traffic generator.
6. Enable a manually approved, temporary firewall rule on the test target or lab gateway.
7. Test expiry, rollback, false positives, and recovery.

This is a prototype plan, not a production-grade DDoS scrubbing system. High-rate line-rate acquisition, spoofed-source handling, distributed correlation, and upstream diversion require additional engineering.
