# 04 - Ubuntu Server VM Setup

## Can the full arrangement be virtualized?

Yes, for functional testing. A VM can run the detector and firewall components, and additional VMs can act as a traffic source and protected service. It will not reproduce the throughput, driver behaviour, hardware timestamping, or physical port isolation of a real multi-port NIC appliance.

### Physical versus virtual ports

- A physical dual-port NIC usually exposes two Linux interfaces, one per port.
- A VM virtual network adapter usually exposes one guest interface.
- Three dual-port cards therefore correspond to six guest virtual adapters if you want to model every port separately.
- For a first lab, three or four virtual adapters are sufficient to model the roles. You do not need six immediately.

## Recommended isolated topology

```mermaid
flowchart LR
    SRC[Traffic generator VM] -->|Internal network A| GW[Lab gateway / firewall VM]
    GW -->|Internal network B| SVC[Protected service VM]
    GW -. mirror / virtual TAP equivalent .-> SENSOR[Ubuntu sensor VM: monitor NIC]
    SENSOR --- MGMT[Host-only management network]
```

A hypervisor does not necessarily provide switch-style port mirroring on every virtual network. For a first lab, use a virtual gateway/bridge that can duplicate packets to a sensor interface, or use a dedicated virtual switch with port mirroring if your hypervisor supports it. Do not assume that simply adding NICs creates mirrored traffic.

## Suggested sensor VM adapters

| Guest interface role | Network attachment | Purpose |
|---|---|---|
| `ens33` | Host-only management | SSH, logs, administration |
| `ens34` | Internal monitoring network | Receives mirrored copy |
| `ens35` | Optional internal test/control network | Lab telemetry or controller connection |

Interface names vary. Discover actual names with:

```bash
ip -br link
ip -br addr
```

For a six-port simulation, add six virtual adapters and map each to a separate isolated virtual network. Document the mapping carefully. The hypervisor's adapter labels do not guarantee Linux interface names.

## Ubuntu preparation

Update the VM:

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y iproute2 ethtool tcpdump nftables jq git python3 python3-venv python3-pip
```

Inspect interfaces and link properties:

```bash
ip -br link
ip -br addr
sudo ethtool ens34
```

Replace `ens34` with the monitoring interface name reported by your VM.

## Verify that mirrored packets arrive

On the sensor VM:

```bash
sudo tcpdump -ni ens34 'udp'
```

Generate only low-rate, controlled test traffic inside the isolated lab. If no packets appear, fix the virtual switching/mirroring arrangement before writing the detector.

## Important VM limitations

- Virtual NICs are not physical dual-port cards.
- Promiscuous-mode and forged-transmit settings depend on the hypervisor.
- Some virtual switches do not support port mirroring without extra configuration.
- VM packet rates are limited by host CPU scheduling and virtual networking.
- XDP native mode may not be available on the virtual NIC driver; generic XDP may work with different performance.
- DPDK passthrough generally requires compatible hardware/IOMMU configuration and is not the right first step for this lab.
- Do not bridge the attack-generator network to the public internet.

## Practical first milestone

Use three VMs:
1. Gateway/firewall VM with two data-side interfaces.
2. Sensor VM with a monitoring interface and management interface.
3. Service VM hosting a harmless UDP test listener.

A fourth VM can be used as the traffic generator. Keep all data networks internal/host-only. First prove ordinary packets reach the service while a copy reaches the sensor. Then implement detection. Only after that should you test a narrowly scoped mitigation rule on the lab gateway.
