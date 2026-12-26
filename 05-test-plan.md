# 05 - Safe Test Plan and Acceptance Criteria

## Test cases

| Test | Expected detector result | Expected service result |
|---|---|---|
| Normal low-rate UDP traffic | No attack alert | Service remains available |
| Short legitimate burst | Warning at most; no immediate block | Service remains available |
| Sustained controlled lab UDP load | Alert after persistence threshold | Service health measured |
| Multiple lab sources | Source-count feature changes; alert includes evidence | Service health measured |
| Traffic returns to baseline | Alert clears after configured recovery period | Service recovers |
| Mitigation rule enabled | Policy ID and expiry are logged | Only scoped lab service is affected |
| Rule expires/rollback | Rule removed and logged | Normal service restored |
| Sensor stopped | Forwarding path remains operational | Service remains reachable |

## Metrics to record

- UDP packets per second and bits per second.
- Per-destination and per-port rates.
- Approximate unique source count.
- Detector processing rate and CPU usage.
- Alert latency.
- Packet loss on the forwarding path.
- Protected service response/health.
- Mitigation start time, expiry, and rollback time.
- False positives during normal and bursty traffic.

## Acceptance criteria

The first prototype is successful when:
1. Original lab traffic reaches the service without passing through the sensor.
2. A copy of the traffic is visible on the monitoring interface.
3. The detector produces repeatable measurements.
4. A sustained controlled test produces an alert with supporting evidence.
5. Normal traffic does not trigger repeated false alerts after baseline tuning.
6. Mitigation is separately approved and limited to the intended lab destination/service.
7. The rule expires or can be rolled back reliably.
8. Stopping the sensor does not interrupt the original forwarding path.

## Next development steps

After the UDP prototype works:
- Add DNS query-rate and response-pattern detection.
- Add TCP SYN-rate and connection-state indicators.
- Add ICMP rate and destination concentration.
- Add flow export/IPFIX or sampled telemetry.
- Add a policy API and authenticated controller.
- Consider XDP/AF_XDP for higher packet rates after profiling.
- Add upstream-provider escalation for link saturation.

Do not treat one detector or one firewall rule as protection against every DDoS technique. Each attack family needs its own indicators and response policy, and volumetric attacks may need upstream mitigation.
