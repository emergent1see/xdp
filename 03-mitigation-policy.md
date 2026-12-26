# 03 - Mitigation Policy

## Staged response

| Stage | Action | Approval |
|---|---|---|
| 0 | Observe and record metrics | Automatic |
| 1 | Alert NOC/operator with evidence | Automatic |
| 2 | Validate target, service health, and false-positive risk | Operator or policy engine |
| 3 | Apply a narrow temporary rate limit or filter at the lab enforcement point | Explicit approval in prototype |
| 4 | Monitor impact and automatically expire the rule | Automatic with audit log |
| 5 | Escalate to upstream provider/scrubbing service if the access link is saturated | Provider coordination |

The detector is out-of-band. The firewall is the single enforcement point. The mitigation controller communicates a validated policy to the firewall; it does not forward packets itself.

## Rule-selection principles

1. Prefer destination/service-specific controls over broad source-IP blocks.
2. Do not block all UDP. That can break DNS, voice, gaming, VPN, QUIC, and other legitimate services.
3. Per-source rate limits are useful only when source identity is trustworthy enough; spoofing and botnets reduce their effectiveness.
4. Use a short expiry and refresh only while the event remains active.
5. Keep an allowlist for essential management and monitoring traffic.
6. Log the evidence, policy identifier, operator, start time, expiry, and rollback result.
7. Measure legitimate service health before and after enforcement.
8. If the incoming link itself is saturated, local firewall rules cannot recover bandwidth already consumed upstream. Request upstream filtering/scrubbing.

## Example nftables policy concept

This is a **lab-only example** for a dedicated test destination and port. It is not a universal production rule. Run it only on the lab firewall/target after verifying interface and address scope. Begin with alert-only mode and review the rule before applying it.

```nft
table inet ddos_lab {
    chain input {
        type filter hook input priority 0; policy accept;

        # Example: limit UDP packets to one lab service.
        # Replace the documentation address and port with your lab values.
        ip daddr 192.0.2.10 udp dport 9999 limit rate over 1000/second burst 2000 packets counter drop
    }
}
```

The example threshold is illustrative, not a recommended universal value. Tune it below the capacity of the lab service but above legitimate peak demand. A rate limit/drop rule can affect legitimate users sharing the same destination and port.

For a production design, use a controlled ruleset manager with:
- strict destination and port allowlists;
- input validation and typed policy objects;
- dry-run/check mode;
- atomic ruleset updates;
- timeout/expiry and rollback;
- audit logging;
- authentication and least-privilege permissions.

Never construct firewall commands by concatenating untrusted packet fields or detector output into shell strings.

## Rollback

Keep a known-good ruleset backup. Before testing, ensure console access to the VM so a bad firewall rule cannot lock you out. Confirm that the temporary rule expires or can be removed manually. Test rollback before testing enforcement.
