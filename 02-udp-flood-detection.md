# 02 - UDP Flood Identification

## What is being detected?

A UDP flood is a high volume of UDP packets directed at a host, service, or network. It may consume link capacity, packet-processing capacity, connection-tracking resources, or application resources. Source addresses can be distributed or spoofed, so source IP alone is not a reliable identity.

## Measurements

Calculate these per short time window (for example, one second) and maintain longer rolling baselines.

| Feature | Meaning | Why it matters |
|---|---|---|
| UDP packets per second (PPS) | Number of UDP packets observed per second | Packet-processing pressure |
| UDP bits per second (bps) | UDP bytes multiplied by eight per second | Bandwidth pressure |
| Destination concentration | Share of UDP traffic aimed at one destination IP | Identifies a potential target |
| Destination-port concentration | Share aimed at one UDP service port | Helps identify service-specific pressure |
| Unique source count | Approximate number of source IPs in the window | Helps distinguish concentrated and distributed traffic |
| Per-source PPS | Rate attributed to each observed source | Useful for concentrated floods, but spoofable |
| Packet-size distribution | Distribution of UDP packet sizes | Adds context; not decisive alone |
| Baseline deviation | Current rate compared with normal traffic for that destination and time | Reduces false positives |
| Persistence | Number of consecutive windows above threshold | Avoids reacting to brief bursts |

## Initial decision logic

Use measured baselines, not universal magic numbers. A reasonable lab starting policy is:

- Warning: destination UDP PPS exceeds both a configured floor and 3 times its normal baseline for 5 consecutive windows.
- High confidence: warning condition plus either a large increase in bit rate, unusual source-count growth, or strong concentration on one destination/port.
- Critical: high-confidence condition persists and the protected service's health checks degrade.

These are example starting conditions. Calibrate them against the actual service and lab traffic. A legitimate video, DNS, gaming, or telemetry workload can naturally produce high UDP rates.

## Example pseudocode

```text
for each one-second window:
    features = aggregate_udp_traffic(window)

    rate_high = (
        features.destination_pps > configured_floor
        AND features.destination_pps > 3 * baseline.destination_pps
    )

    corroboration = (
        features.destination_bps > configured_bps_floor
        OR features.unique_sources > baseline.unique_sources * source_growth_factor
        OR features.destination_port_share > configured_concentration
    )

    if rate_high for 5 consecutive windows AND corroboration:
        emit_alert(
            destination,
            destination_port,
            pps,
            bps,
            unique_sources,
            baseline_comparison,
            evidence_window
        )
    else:
        continue_monitoring()
```

## Alert record

An alert should contain structured evidence, not a shell command:

```json
{
  "event_type": "udp_flood_suspected",
  "destination_ip": "192.0.2.10",
  "destination_port": 9999,
  "window_seconds": 1,
  "udp_packets_per_second": 0,
  "udp_bits_per_second": 0,
  "unique_source_count": 0,
  "baseline_multiplier": 0,
  "consecutive_windows": 0,
  "confidence": "medium",
  "mode": "alert_only"
}
```

The example IP is from a documentation-only address range. Replace it only with an address assigned to your isolated lab.

## Where XDP fits

XDP is an optional high-performance packet acquisition and early-processing mechanism attached to a Linux network interface. For this first prototype, ordinary packet capture and userspace aggregation are easier to validate. Add XDP after the logic works.

If you later use XDP:
- Attach it to the monitoring interface that receives the mirrored copy.
- Keep the production forwarding interface outside the experimental detector path.
- In a passive sensor, the XDP program should collect metadata/pass samples, not implement an unreviewed drop policy.
- Remember that XDP runs per interface, not once for an entire NIC card.
- Driver support and native/generic XDP mode affect performance and capabilities.
