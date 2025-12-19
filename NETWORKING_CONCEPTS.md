# Zero Trust Networking Concepts: Egress & Connection Tracking

───────────────────────────────────────────────────────────────────────────────

## The Core Question

> **When an application behind a load balancer, reverse proxy, or CDN responds to a request, how does the response find its way back to the original client?**

**Answer**: Connection tracking (conntrack) at each hop stores the mapping between source and destination ports, then reverses it on return traffic.

───────────────────────────────────────────────────────────────────────────────

## Table of Contents

1. [TCP Connection Fundamentals](#1-tcp-connection-fundamentals)
2. [Traffic Flow Through Infrastructure](#2-traffic-flow-through-infrastructure)
3. [Connection Tracking & NAT](#3-connection-tracking--nat)
4. [Failure Modes](#4-failure-modes)
5. [Debugging Quick Reference](#5-debugging-quick-reference)

───────────────────────────────────────────────────────────────────────────────

## 1. TCP Connection Fundamentals

### The 5-Tuple

Every TCP connection is uniquely identified by:

```
┌─────────────────────────────────────────────────────────────────┐
│  ( src_ip,  src_port,  dst_ip,  dst_port,  protocol )           │
└─────────────────────────────────────────────────────────────────┘
```

**Example:**
```
┌──────────────────┬──────────────────┬──────────────────┬──────────────────┬─────────┐
│     src_ip       │    src_port      │     dst_ip       │    dst_port      │ proto   │
├──────────────────┼──────────────────┼──────────────────┼──────────────────┼─────────┤
│  192.168.1.100   │      54321       │    10.0.0.50     │       8080       │   TCP   │
│     (client)     │   (ephemeral)    │    (server)      │   (well-known)   │         │
└──────────────────┴──────────────────┴──────────────────┴──────────────────┴─────────┘
```

### Ephemeral vs Non-Ephemeral Ports

| Type              | Range (Linux)  | Who Uses It        | Purpose                                  |
|-------------------|----------------|--------------------|------------------------------------------|
| **Ephemeral**     | 32768-60999    | Client (outbound)  | Temporary source port for return traffic |
| **Non-Ephemeral** | 0-32767        | Server (listening) | Well-known service ports                 |

Check your system's range:
```bash
cat /proc/sys/net/ipv4/ip_local_port_range
# Output: 32768   60999
```

### Why Ephemeral Ports Matter

> **Key Insight**: The ephemeral source port is **how return traffic finds its way back to you**. Behind a proxy or load balancer, there are **multiple ephemeral ports** in play—one per connection leg.

```
                        CONNECTION LEGS
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│   CLIENT                    NGINX PROXY                    BACKEND      │
│      │                          │                             │         │
│      │   Leg 1: Client→Proxy    │                             │         │
│      ├──────────────────────────►                             │         │
│      │  :54321 ──────────────► :80                            │         │
│      │                          │                             │         │
│      │                          │   Leg 2: Proxy→Backend      │         │
│      │                          ├─────────────────────────────►         │
│      │                          │  :49152 ─────────────────► :8080      │
│      │                          │                             │         │
└─────────────────────────────────────────────────────────────────────────┘

    Nginx must track that port 54321 maps to 49152 to route the response correctly.
```

───────────────────────────────────────────────────────────────────────────────

## 2. Traffic Flow Through Infrastructure

### Load Balancer Modes

| Mode           | How Response Returns    | LB Tracks State? | Backend Sees Client IP? |
|----------------|-------------------------|------------------|-------------------------|
| **L4 SNAT**    | Through LB (reverse NAT)| Yes              | No - sees LB IP         |
| **L4 DSR**     | Direct to client        | No               | Yes - original IP       |
| **L7 Proxy**   | Through LB              | Yes              | Via X-Forwarded-For     |

───────────────────────────────────────

#### L4 SNAT (Most Common)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           L4 SNAT FLOW                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  REQUEST:                                                               │
│  ─────────────────────────────────────────────────────────────────►     │
│  Client:54321 ──► LB:80    ──►    LB:49152 ──► Backend:8080             │
│                                                                         │
│  RESPONSE:                                                              │
│  ◄─────────────────────────────────────────────────────────────────     │
│  Client:54321 ◄── LB:80    ◄──    LB:49152 ◄── Backend:8080             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

The LB performs Source NAT—it uses its own ephemeral port (49152) when
connecting to the backend, then maps responses back.
```

───────────────────────────────────────

#### L4 DSR (Direct Server Return)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           L4 DSR FLOW                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  REQUEST:                                                               │
│  ─────────────────────────────────────────────────────────────────►     │
│  Client:54321 ──► LB:80  ──► (MAC rewrite) ──► Backend:8080             │
│                                                                         │
│  RESPONSE:                                                              │
│  ◄──────────────────────────────────────────── (bypasses LB!)           │
│  Client:54321 ◄─────────────────────────────── Backend:8080             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

Response goes directly from backend to client. Backend must have the VIP
configured on its loopback interface.
```

───────────────────────────────────────

#### L7 Proxy (Application Layer)

> Full HTTP termination. **Two completely separate TCP connections:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          L7 PROXY FLOW                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   Connection 1              Connection 2                                │
│  ┌────────────┐            ┌────────────┐                               │
│  │ Client ◄─► │            │ LB ◄────► │                                │
│  │     LB     │            │   Backend  │                               │
│  └────────────┘            └────────────┘                               │
│                                                                         │
│  • TLS terminated here     • Plain HTTP                                 │
│                            • X-Forwarded-For header added               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### CDN Edge Behavior

```
┌──────────────────────────────────────────────────────────────────────┐
│                        CDN TRAFFIC FLOW                              │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│      Client ─────────► CDN Edge ─────────► Origin Server             │
│                            │                                         │
│                            ▼                                         │
│              ┌─────────────────────────────┐                         │
│              │  • Cache HIT:               │                         │
│              │    Edge serves directly     │                         │
│              │    (no origin connection)   │                         │
│              │                             │                         │
│              │  • Cache MISS:              │                         │
│              │    New connection to origin │                         │
│              │    (new ephemeral port)     │                         │
│              │                             │                         │
│              │  • Client IP:               │                         │
│              │    Passed via               │                         │
│              │    X-Forwarded-For header   │                         │
│              └─────────────────────────────┘                         │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

### Reverse Proxy (nginx/HAProxy)

Two separate connections with **connection pooling**:

```nginx
upstream backend {
    server 10.0.0.50:8080;
    keepalive 32;  # Connection pool size
}
```

> **Performance Tip**: With `keepalive`, the proxy reuses backend connections across multiple client requests, significantly reducing ephemeral port consumption.

───────────────────────────────────────────────────────────────────────────────

## 3. Connection Tracking & NAT

### How Conntrack Works

Linux connection tracking maintains a table of all connections:

```bash
# View connection table
conntrack -L

# Example entry:
# tcp ESTABLISHED src=192.168.1.100 dst=10.0.0.50 sport=54321 dport=8080
#                 src=10.0.0.50 dst=192.168.1.100 sport=8080 dport=54321
```

Each entry stores:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      CONNTRACK ENTRY STRUCTURE                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  ORIGINAL TUPLE (outgoing packet)                                 │  │
│  │  src=192.168.1.100  dst=10.0.0.50  sport=54321  dport=8080        │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                 │                                       │
│                                 ▼                                       │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  REPLY TUPLE (expected response)                                  │  │
│  │  src=10.0.0.50  dst=192.168.1.100  sport=8080  dport=54321        │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### NAT Translation Flow

**Outbound (SNAT):**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        SNAT OUTBOUND FLOW                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Step 1: Original packet                                                │
│          192.168.1.100:54321 ──────────────► 10.0.0.50:8080             │
│                                                                         │
│  Step 2: Conntrack creates entry                                        │
│          ┌─────────────────────────────────────────────┐                │
│          │ 54321 ◄────────── mapping ──────────► 49152 │                │
│          └─────────────────────────────────────────────┘                │
│                                                                         │
│  Step 3: NAT rewrites source                                            │
│          203.0.113.1:49152 ───────────────► 10.0.0.50:8080              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Return:**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        SNAT RETURN FLOW                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Step 1: Response arrives                                               │
│          10.0.0.50:8080 ──────────────► 203.0.113.1:49152               │
│                                                                         │
│  Step 2: Conntrack looks up reply tuple                                 │
│          ┌─────────────────────────────────────────────┐                │
│          │ 49152 ◄────────── mapping ──────────► 54321 │                │
│          └─────────────────────────────────────────────┘                │
│                                                                         │
│  Step 3: Reverse NAT applied                                            │
│          10.0.0.50:8080 ──────────────► 192.168.1.100:54321             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

> **Critical**: Without conntrack, return traffic would be undeliverable.

### Key Conntrack Parameters

```bash
# Check table size and current usage
cat /proc/sys/net/netfilter/nf_conntrack_max    # Default: 65536
cat /proc/sys/net/netfilter/nf_conntrack_count  # Current usage

# Tune for high load
echo 1000000 > /proc/sys/net/netfilter/nf_conntrack_max
```

───────────────────────────────────────────────────────────────────────────────

## 4. Failure Modes

### Port Exhaustion

> **Warning**: More outbound connections than available ephemeral ports (default: ~28,000)

**Symptoms:**
- `EADDRNOTAVAIL` - "Cannot assign requested address"
- Works at low load, fails under stress
- High TIME_WAIT count

```bash
# Check TIME_WAIT accumulation
ss -tan state time-wait | wc -l

# If > 80% of port range, you're in trouble
```

**Solutions (in order of preference):**

```
┌────┬─────────────────────────────────────────────────────────────────────┐
│ 1  │ CONNECTION POOLING (best)                                           │
│    │ Reuse existing connections instead of creating new ones             │
├────┼─────────────────────────────────────────────────────────────────────┤
│ 2  │ EXPAND PORT RANGE                                                   │
│    │ echo "1024 65535" > /proc/sys/net/ipv4/ip_local_port_range          │
├────┼─────────────────────────────────────────────────────────────────────┤
│ 3  │ ENABLE TCP_TW_REUSE                                                 │
│    │ echo 1 > /proc/sys/net/ipv4/tcp_tw_reuse                            │
└────┴─────────────────────────────────────────────────────────────────────┘
```

───────────────────────────────────────

### Conntrack Table Overflow

> **Warning**: Kernel log shows `nf_conntrack: table full, dropping packet`

**Symptoms:**
- Random connection failures
- NAT stops working for new connections
- `dmesg | grep conntrack` shows errors

**Solutions:**

```bash
# Increase table size
echo 1000000 > /proc/sys/net/netfilter/nf_conntrack_max

# Reduce timeouts (default established: 432000 = 5 days!)
echo 3600 > /proc/sys/net/netfilter/nf_conntrack_tcp_timeout_established
```

───────────────────────────────────────

### Asymmetric Routing

> **Warning**: Request and response take different network paths

**Symptoms:**
- Packets dropped at firewall
- One-way traffic visible in tcpdump
- Stateful devices see responses without matching requests

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     ASYMMETRIC ROUTING PROBLEM                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  REQUEST:   Client ──────► Router A ──────► Server                      │
│                               │                                         │
│                               ▼                                         │
│                      (sees SYN packet)                                  │
│                                                                         │
│  RESPONSE:  Client ◄────── Router B ◄────── Server                      │
│                               │                                         │
│                               ▼                                         │
│                      (sees SYN-ACK without SYN!)                        │
│                      (DROPS PACKET!)                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Solutions:**
- Source-based routing (force responses out same interface)
- Ensure symmetric network paths
- For DSR: configure firewalls to understand the pattern

───────────────────────────────────────────────────────────────────────────────

## 5. Debugging Quick Reference

### ss (Socket Statistics)

```bash
# Connection state summary
ss -tan | awk '{print $1}' | sort | uniq -c | sort -rn

# TIME_WAIT count
ss -tan state time-wait | wc -l

# Connections to specific port
ss -tan '( dport = :8080 )'

# Connections with process info
ss -tanp | grep ESTAB

# Find port-hungry processes
ss -tanp state established | awk '{print $6}' | sort | uniq -c | sort -rn
```

### tcpdump

```bash
# All traffic to a host
tcpdump -i any -nn host 10.0.0.50

# Specific port
tcpdump -i any -nn port 8080

# Only SYN packets (new connections)
tcpdump -i any -nn 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0'

# Only RST packets (connection problems)
tcpdump -i any -nn 'tcp[tcpflags] & tcp-rst != 0'

# Save to file for Wireshark
tcpdump -i any -nn -w capture.pcap port 8080
```

### conntrack

```bash
# List all entries
conntrack -L

# Count entries
conntrack -C

# Watch new connections in real-time
conntrack -E

# Filter by IP
conntrack -L -s 192.168.1.100

# Delete entries for an IP (useful for debugging)
conntrack -D -s 192.168.1.100
```

### Quick Diagnostic Checklist

```
┌─────────────────────────────────────┬───────────────────────────────────────┐
│            SYMPTOM                  │            CHECK THIS                 │
├─────────────────────────────────────┼───────────────────────────────────────┤
│ "Cannot assign requested address"   │ ss -tan state time-wait | wc -l       │
├─────────────────────────────────────┼───────────────────────────────────────┤
│ "Connection refused" under load     │ ss -tln (is service listening?)       │
├─────────────────────────────────────┼───────────────────────────────────────┤
│ Random packet drops                 │ dmesg | grep conntrack                │
├─────────────────────────────────────┼───────────────────────────────────────┤
│ Slow connections                    │ ss -tan state syn-sent (stuck?)       │
├─────────────────────────────────────┼───────────────────────────────────────┤
│ Response not reaching client        │ tcpdump on both client & server paths │
└─────────────────────────────────────┴───────────────────────────────────────┘
```

───────────────────────────────────────────────────────────────────────────────

## Summary

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          KEY TAKEAWAYS                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. Every hop assigns a new ephemeral source port                       │
│     └─► The chain must be tracked                                       │
│                                                                         │
│  2. Conntrack stores the mapping                                        │
│     └─► Enables NAT reversal on responses                               │
│                                                                         │
│  3. Port exhaustion                                                     │
│     └─► Caused by too many short-lived connections                      │
│     └─► Solution: connection pooling                                    │
│                                                                         │
│  4. Conntrack overflow                                                  │
│     └─► Caused by too many concurrent connections                       │
│     └─► Solution: increase table size                                   │
│                                                                         │
│  5. Asymmetric routing                                                  │
│     └─► Breaks stateful devices                                         │
│     └─► Solution: ensure symmetric paths                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```
