# XDP on Ubuntu: Setup and Hands-On Tutorial

Written for **Ubuntu 24.04**. You need `sudo`, basic C and a little networking knowledge.

## 1. What XDP is

XDP (eXpress Data Path) lets you run a small program inside the Linux kernel on every **incoming** packet, at the network driver, before the normal network stack handles it.

You write it in restricted C, compile it to **eBPF bytecode**, and load it on an interface. The kernel's **verifier** checks it first and rejects anything unsafe.

```
NIC -> driver -> [ XDP program ] -> kernel network stack -> applications
```

Your program returns a verdict for each packet:

| Return value | Meaning |
|---|---|
| `XDP_PASS` | Continue to the normal network stack |
| `XDP_DROP` | Discard the packet |
| `XDP_TX` | Send it back out of the same interface |
| `XDP_REDIRECT` | Send it to another interface, CPU or AF_XDP socket |
| `XDP_ABORTED` | Error: drop and raise a trace event |

**XDP vs DPDK:** DPDK usually takes the NIC away from the kernel and polls it from user space. XDP stays inside the kernel, so `ssh`, `ip` and `tcpdump` keep working and you only handle the packets you care about.

**Attach modes**

- **Native** (`xdpdrv`): runs in the driver. Fast, but the driver must support it.
- **Generic** (`xdpgeneric`): runs later in the stack. Works almost everywhere, slower, good for learning.
- **Offload** (`xdpoffload`): runs on the NIC. Only certain SmartNICs.

## 2. Install the tools

```bash
sudo apt update
sudo apt install -y clang llvm libbpf-dev build-essential \
    linux-tools-common linux-tools-$(uname -r) \
    iproute2 iputils-ping tcpdump
```

If `linux-tools-$(uname -r)` isn't found (common on WSL and some cloud kernels), try `linux-tools-generic`.

Check your setup:

```bash
uname -r
clang --version
sudo bpftool version
```

## 3. Build a safe test network

**Do not test drop programs on your real interface**, especially over SSH: a mistake can cut you off. Use a virtual cable (`veth` pair) with one end in a separate network namespace.

```bash
sudo ip netns add xdptest
sudo ip link add veth0 type veth peer name veth1
sudo ip link set veth1 netns xdptest

sudo ip addr add 10.11.0.1/24 dev veth0
sudo ip link set veth0 up
sudo ip netns exec xdptest ip addr add 10.11.0.2/24 dev veth1
sudo ip netns exec xdptest ip link set veth1 up

sudo ip netns exec xdptest ping -c 3 10.11.0.1
```

```
 namespace "xdptest"              your host
 [ veth1 10.11.0.2 ] ----------- [ veth0 10.11.0.1 ] <- XDP attached here
```

Pings from the namespace arrive **into** `veth0`, so your XDP program sees them.

Make a working folder:

```bash
mkdir -p ~/xdp-lab && cd ~/xdp-lab
```

## 4. Program 1: pass everything

Save as `xdp_pass.c`:

```c
#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>

SEC("xdp")
int xdp_pass_prog(struct xdp_md *ctx)
{
    return XDP_PASS;
}

char LICENSE[] SEC("license") = "GPL";
```

| Line | What it does |
|---|---|
| `linux/bpf.h` | Defines `struct xdp_md` and the `XDP_*` verdicts |
| `bpf/bpf_helpers.h` | Defines `SEC()` and kernel helper functions |
| `SEC("xdp")` | Puts the function in a section that marks it as an XDP program |
| `struct xdp_md *ctx` | Describes the current packet |
| `LICENSE` | Some helpers only work with a GPL-compatible license |

There is no `main()`. The kernel calls your function once per packet.

Compile, attach, check, detach:

```bash
clang -O2 -g -target bpf -I/usr/include/$(uname -m)-linux-gnu \
      -c xdp_pass.c -o xdp_pass.o

sudo ip link set dev veth0 xdp obj xdp_pass.o sec xdp
ip link show veth0          # look for "xdp" and a program id
sudo ip link set dev veth0 xdp off
```

## 5. Program 2: drop ping (ICMP)

Save as `xdp_drop_icmp.c`:

```c
#include <linux/bpf.h>
#include <linux/if_ether.h>
#include <linux/ip.h>
#include <linux/in.h>
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_endian.h>

SEC("xdp")
int xdp_drop_icmp(struct xdp_md *ctx)
{
    /* 1. Where the packet starts and ends */
    void *data     = (void *)(long)ctx->data;
    void *data_end = (void *)(long)ctx->data_end;

    /* 2. Ethernet header */
    struct ethhdr *eth = data;
    if ((void *)(eth + 1) > data_end)
        return XDP_PASS;

    if (eth->h_proto != bpf_htons(ETH_P_IP))
        return XDP_PASS;            /* ARP, IPv6, etc. */

    /* 3. IPv4 header */
    struct iphdr *ip = (void *)(eth + 1);
    if ((void *)(ip + 1) > data_end)
        return XDP_PASS;

    /* 4. Decide */
    if (ip->protocol == IPPROTO_ICMP) {
        bpf_printk("dropping ICMP packet");
        return XDP_DROP;
    }

    return XDP_PASS;
}

char LICENSE[] SEC("license") = "GPL";
```

### How it works

**Packet boundaries.** `data` points to the first byte and `data_end` to one past the last byte.

**Bounds checks.** `eth + 1` means "just after the Ethernet header". If that is beyond `data_end`, the header isn't fully there. The verifier **refuses to load** a program that reads packet data without this check. This is the most important rule in XDP.

**Byte order.** Network data is big-endian, so compare with `bpf_htons(ETH_P_IP)`. `protocol` is a single byte and needs no conversion.

**Logging.** `bpf_printk` is for debugging only. It slows packet processing badly under load.

### Run it

```bash
clang -O2 -g -target bpf -I/usr/include/$(uname -m)-linux-gnu \
      -c xdp_drop_icmp.c -o xdp_drop_icmp.o
sudo ip link set dev veth0 xdp obj xdp_drop_icmp.o sec xdp

sudo ip netns exec xdptest ping -c 3 10.11.0.1     # 100% packet loss
```

To see the log, run this in a second terminal, then ping again:

```bash
sudo cat /sys/kernel/debug/tracing/trace_pipe
```

Detach, and ping works again:

```bash
sudo ip link set dev veth0 xdp off
```

## 6. Program 3: count packets with a map

A **map** is a key/value store shared between your kernel program and user space. This program counts IPv4 packets by protocol and still drops ping.

### Kernel side: `xdp_stats.bpf.c`

```c
#include <linux/bpf.h>
#include <linux/if_ether.h>
#include <linux/ip.h>
#include <linux/in.h>
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_endian.h>

struct {
    __uint(type, BPF_MAP_TYPE_PERCPU_ARRAY);
    __uint(max_entries, 256);          /* one slot per IP protocol */
    __type(key, __u32);
    __type(value, __u64);
} proto_count SEC(".maps");

SEC("xdp")
int xdp_stats(struct xdp_md *ctx)
{
    void *data     = (void *)(long)ctx->data;
    void *data_end = (void *)(long)ctx->data_end;

    struct ethhdr *eth = data;
    if ((void *)(eth + 1) > data_end)
        return XDP_PASS;
    if (eth->h_proto != bpf_htons(ETH_P_IP))
        return XDP_PASS;

    struct iphdr *ip = (void *)(eth + 1);
    if ((void *)(ip + 1) > data_end)
        return XDP_PASS;

    __u32 key = ip->protocol;
    __u64 *count = bpf_map_lookup_elem(&proto_count, &key);
    if (count)                         /* verifier requires this check */
        (*count)++;

    return key == IPPROTO_ICMP ? XDP_DROP : XDP_PASS;
}

char LICENSE[] SEC("license") = "GPL";
```

Each CPU has its own copy of each counter (`PERCPU`), so no locks or atomics are needed. User space adds the copies together.

### User side: `xdp_loader.c`

This ordinary C program loads the object file, attaches it, prints counters every second and detaches on Ctrl+C.

```c
#include <stdio.h>
#include <signal.h>
#include <unistd.h>
#include <net/if.h>
#include <linux/if_link.h>
#include <bpf/bpf.h>
#include <bpf/libbpf.h>

static volatile sig_atomic_t running = 1;

static void stop(int sig) { running = 0; }

int main(int argc, char **argv)
{
    if (argc != 2) {
        fprintf(stderr, "usage: %s <interface>\n", argv[0]);
        return 1;
    }

    int ifindex = if_nametoindex(argv[1]);
    if (!ifindex) {
        perror("if_nametoindex");
        return 1;
    }

    /* Open the object file, then load it (the verifier runs here) */
    struct bpf_object *obj = bpf_object__open_file("xdp_stats.bpf.o", NULL);
    if (!obj || bpf_object__load(obj)) {
        fprintf(stderr, "failed to open or load BPF object\n");
        return 1;
    }

    struct bpf_program *prog =
        bpf_object__find_program_by_name(obj, "xdp_stats");
    int map_fd = bpf_object__find_map_fd_by_name(obj, "proto_count");
    int ncpus = libbpf_num_possible_cpus();
    if (!prog || map_fd < 0 || ncpus < 0) {
        fprintf(stderr, "program, map or CPU count not found\n");
        bpf_object__close(obj);
        return 1;
    }

    signal(SIGINT, stop);
    signal(SIGTERM, stop);

    /* Attach, but don't replace a program that is already there */
    if (bpf_xdp_attach(ifindex, bpf_program__fd(prog),
                       XDP_FLAGS_UPDATE_IF_NOEXIST, NULL)) {
        perror("bpf_xdp_attach");
        bpf_object__close(obj);
        return 1;
    }

    while (running) {
        sleep(1);
        for (__u32 key = 0; key < 256; key++) {
            __u64 values[ncpus], total = 0;

            if (bpf_map_lookup_elem(map_fd, &key, values))
                continue;
            for (int i = 0; i < ncpus; i++)
                total += values[i];
            if (total)
                printf("protocol %u: %llu packets\n",
                       key, (unsigned long long)total);
        }
        printf("---\n");
    }

    bpf_xdp_detach(ifindex, 0, NULL);
    bpf_object__close(obj);
    return 0;
}
```

### Build and run

```bash
clang -O2 -g -target bpf -I/usr/include/$(uname -m)-linux-gnu \
      -c xdp_stats.bpf.c -o xdp_stats.bpf.o
gcc -O2 -Wall xdp_loader.c -o xdp_loader -lbpf

sudo ./xdp_loader veth0
```

In another terminal:

```bash
sudo ip netns exec xdptest ping -c 5 10.11.0.1
echo hello | sudo ip netns exec xdptest timeout 2 bash -c 'cat > /dev/udp/10.11.0.1/9999'
```

Protocol 1 is ICMP, 6 is TCP and 17 is UDP.

## 7. Inspecting and debugging

```bash
sudo bpftool net show                  # what is attached where
sudo bpftool prog show                 # loaded programs
sudo bpftool map show                  # maps
sudo bpftool map dump name proto_count # map contents
llvm-objdump -S xdp_stats.bpf.o        # bytecode with source
```

| Problem | Likely cause and fix |
|---|---|
| `asm/types.h` not found | Add the `-I/usr/include/$(uname -m)-linux-gnu` flag |
| `invalid access to packet` | A bounds check is missing before a read |
| `invalid mem access 'map_value_or_null'` | Check the map lookup result for `NULL` |
| `Operation not permitted` | Use `sudo` |
| Attach says busy or exists | `sudo ip link set dev veth0 xdp off` |
| `tcpdump` doesn't show dropped packets | Expected: XDP drops them before tcpdump's capture point |
| Native attach fails on a real NIC | Use `xdpgeneric` (detach with `xdpgeneric off`), or check the driver and MTU |

## 8. Clean up

```bash
sudo ip link set dev veth0 xdp off
sudo ip netns del xdptest
sudo ip link del veth0 2>/dev/null
```

## 9. Practice exercises

1. Drop only UDP packets to port 9999. Parse the UDP header, using `ip->ihl * 4` for the IP header length, and add a bounds check.
2. Store a blocked source IP in a hash map and set it from user space.
3. Count bytes as well as packets.
4. Handle VLAN-tagged frames.
5. Explore `XDP_REDIRECT` and AF_XDP.

## Further reading

- XDP tutorial: https://github.com/xdp-project/xdp-tutorial
- libbpf: https://github.com/libbpf/libbpf
- Kernel BPF documentation: https://docs.kernel.org/bpf/
