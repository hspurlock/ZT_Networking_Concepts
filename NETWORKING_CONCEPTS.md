# Zero Trust Networking Concepts: Egress & Connection Tracking

---

## The Core Question

> **When an application behind a load balancer, reverse proxy, or CDN responds to a request, how does the response find its way back to the original client?**

**Answer**: This is fundamental to how TCP works. When a client initiates a connection, it selects a random **ephemeral port** (e.g., 54321) as its source port. The server responds to this exact port—it's the only way the OS knows which application should receive the response.

At each network hop (load balancer, proxy, NAT), **connection tracking (conntrack)** stores the mapping between the original 5-tuple and the translated one. When the response arrives, conntrack reverses the translation, ensuring packets flow back through the same path to the correct ephemeral port on the originating machine.



---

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
│  192.168.1.100   │      54321       │    10.0.0.50     │       443        │   TCP   │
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
│      │                          │  :49152 ─────────────────► :443       │
│      │                          │                             │         │
└─────────────────────────────────────────────────────────────────────────┘

    Nginx must track that port 54321 maps to 49152 to route the response correctly.
```

---

## 2. Traffic Flow Through Infrastructure

### Cloud Provider Load Balancers

Major cloud providers offer both L4 and L7 load balancers:

| Provider  | L4 (Network)                | L7 (Application) |
|-----------|-----------------------------|------------------|
| **AWS**   | NLB (Network Load Balancer) | ALB (Application Load Balancer) |
| **GCP**   | Network Load Balancer       | HTTP(S) Load Balancer |
| **Azure** | Azure Load Balancer         | Application Gateway |

---

#### L7 Load Balancers (AWS ALB, GCP HTTP LB, Azure App Gateway)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    L7 CLOUD LOAD BALANCER                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   Connection 1                      Connection 2                        │
│   (Client → LB)                     (LB → Target)                       │
│                                                                         │
│   Client:54321 ──► LB:443           LB:ephemeral ──► Backend:443        │
│         │                                  │                            │
│         ▼                                  ▼                            │
│   ┌────────────────────┐           ┌──────────────┐                     │
│   │ TLS Termination    │           │ New TCP      │                     │
│   │ HTTP Parsing       │           │ Connection   │                     │
│   │ Path/Host Routing  │           │ Pooling      │                     │
│   └────────────────────┘           └──────────────┘                     │
│                                                                         │
│   Headers added to backend request:                                     │
│   • X-Forwarded-For: <client-ip>                                        │
│   • X-Forwarded-Proto: https                                            │
│   • X-Forwarded-Port: 443                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

> **Key Point**: Backend never sees the client's IP directly—it's always in headers. Your app must parse `X-Forwarded-For` to log real client IPs.

---

#### L4 Load Balancers (AWS NLB, GCP Network LB, Azure LB)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    L4 CLOUD LOAD BALANCER                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   MODE 1: NAT (Default for most)                                        │
│   ───────────────────────────────                                       │
│   Client:54321 ──► LB:443 ──► LB:ephemeral ──► Backend:443              │
│   • Backend sees LB's IP as source                                      │
│   • Use Proxy Protocol for client IP                                    │
│                                                                         │
│   MODE 2: Client IP Preservation (AWS NLB with instance targets)        │
│   ────────────────────────────────────────────────────────────────      │
│   Client:54321 ──► LB:443 ──► (routes packet) ──► Backend:443           │
│   • Backend sees client's real IP                                       │
│   • Requires proper security group/firewall rules                       │
│                                                                         │
│   MODE 3: DSR / Direct Return                                           │
│   ───────────────────────────                                           │
│   Request:  Client ──► LB ──► Backend                                   │
│   Response: Client ◄──────── Backend (bypasses LB)                      │
│   • Lowest latency for responses                                        │
│   • Backend needs VIP on loopback                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

#### When to Use L4 vs L7

```
┌─────────────────────────────────────┬───────────────────────────────────────┐
│           USE L4 (NLB)              │           USE L7 (ALB)                │
├─────────────────────────────────────┼───────────────────────────────────────┤
│ • Non-HTTP protocols (TCP, UDP)     │ • HTTP/HTTPS routing                  │
│ • Extreme performance (millions RPS)│ • Path-based routing (/api, /static)  │
│ • Static IP requirements            │ • Host-based routing (multi-tenant)   │
│ • TLS passthrough needed            │ • WebSocket support                   │
│ • Preserve client IP at network     │ • WAF integration                     │
│   layer                             │ • Authentication (OIDC, Cognito)      │
├─────────────────────────────────────┼───────────────────────────────────────┤
│ Ephemeral port usage: LOW           │ Ephemeral port usage: HIGHER          │
│ (preserves or NATs once)            │ (new connection per request*)         │
└─────────────────────────────────────┴───────────────────────────────────────┘
                                      * mitigated by connection pooling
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

---

## 3. Connection Tracking & NAT

### How Conntrack Works

Linux connection tracking maintains a table of all connections:

```bash
# View connection table
conntrack -L

# Example entry:
# tcp ESTABLISHED src=192.168.1.100 dst=10.0.0.50 sport=54321 dport=443
#                 src=10.0.0.50 dst=192.168.1.100 sport=443 dport=54321
```

Each entry stores:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      CONNTRACK ENTRY STRUCTURE                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  ORIGINAL TUPLE (outgoing packet)                                 │  │
│  │  src=192.168.1.100  dst=10.0.0.50  sport=54321  dport=443         │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                 │                                       │
│                                 ▼                                       │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  REPLY TUPLE (expected response)                                  │  │
│  │  src=10.0.0.50  dst=192.168.1.100  sport=443  dport=54321         │  │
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
│          192.168.1.100:54321 ──────────────► 10.0.0.50:443              │
│                                                                         │
│  Step 2: Conntrack creates entry                                        │
│          ┌─────────────────────────────────────────────┐                │
│          │ 54321 ◄────────── mapping ──────────► 49152 │                │
│          └─────────────────────────────────────────────┘                │
│                                                                         │
│  Step 3: NAT rewrites source                                            │
│          203.0.113.1:49152 ───────────────► 10.0.0.50:443               │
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
│          10.0.0.50:443 ──────────────► 203.0.113.1:49152                │
│                                                                         │
│  Step 2: Conntrack looks up reply tuple                                 │
│          ┌─────────────────────────────────────────────┐                │
│          │ 49152 ◄────────── mapping ──────────► 54321 │                │
│          └─────────────────────────────────────────────┘                │
│                                                                         │
│  Step 3: Reverse NAT applied                                            │
│          10.0.0.50:443 ──────────────► 192.168.1.100:54321              │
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

---

## 5. Security Considerations
### Attack Vectors

#### Port Prediction & Hijacking

If a system uses predictable (sequential) ephemeral port allocation, attackers can guess the next port and inject malicious packets into a connection.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      PORT PREDICTION ATTACK                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. Attacker observes: Client uses port 54321                           │
│  2. Attacker predicts: Next connection will use 54322                   │
│  3. Attacker injects:  Spoofed packets to port 54322                    │
│  4. Result:            Hijacked connection or data injection            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

> **Mitigation**: Modern kernels randomize ephemeral port selection. Akamai's edge servers never expose your origin's port allocation patterns to external attackers.

---

#### Port Exhaustion (DoS)

Attackers flood your infrastructure with connections to exhaust the ephemeral port range, preventing legitimate outbound connections.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      PORT EXHAUSTION ATTACK                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Attacker ─────► Opens thousands of connections                         │
│                         │                                               │
│                         ▼                                               │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  Your Server's Ephemeral Port Pool                              │    │
│  │  ████████████████████████████████████████░░░░░░ (95% consumed)  │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                         │                                               │
│                         ▼                                               │
│  Legitimate requests get: EADDRNOTAVAIL                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

> **Mitigation**: Akamai absorbs volumetric attacks at the edge. Their global network handles millions of connections per second, so exhaustion attacks target Akamai's massive capacity—not your limited origin ports.

---

#### Conntrack Table Poisoning

Attackers inject crafted packets to corrupt connection tracking entries, causing traffic redirection or connection failures.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      CONNTRACK POISONING                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Legitimate entry:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ src=10.0.0.5 dst=203.0.113.1 sport=443 dport=54321 → ESTABLISHED│    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  Attacker sends spoofed RST ──────────────────────────────────────►     │
│                                                                         │
│  Corrupted/Deleted entry:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │ (entry removed or state changed to INVALID)                     │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  Result: Legitimate response packets dropped                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

> **Mitigation**: Akamai terminates connections at the edge—your origin's conntrack table only sees Akamai's known IP ranges, making spoofing infeasible.

---

#### TIME_WAIT Assassination

Attackers send RST packets to clear TIME_WAIT entries prematurely, enabling connection hijacking through port reuse.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      TIME_WAIT ASSASSINATION                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Normal: Connection closes, enters TIME_WAIT for 60s                    │
│          (prevents old packets from confusing new connections)          │
│                                                                         │
│  Attack:                                                                │
│  1. Attacker observes connection closing                                │
│  2. Sends spoofed RST to kill TIME_WAIT early                           │
│  3. Port becomes available immediately                                  │
│  4. Attacker opens new connection on same 5-tuple                       │
│  5. Late packets from original connection get delivered to attacker     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

> **Mitigation**: RFC 1337 protection (`net.ipv4.tcp_rfc1337=1`) ignores RST packets in TIME_WAIT. Akamai's edge handles connection lifecycle—your origin isn't directly exposed to these attacks.

---

#### Side-Channel Inference

Attackers probe which ephemeral ports are in use to infer information about active connections, aiding reconnaissance.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      PORT SCANNING INFERENCE                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Attacker probes:  "Is port 54321 in use?"                              │
│                          │                                              │
│                          ▼                                              │
│  Response analysis:                                                     │
│  • RST received     → Port not in use                                   │
│  • No response      → Port in use (filtered or connected)               │
│  • ICMP unreachable → Port not listening                                │
│                          │                                              │
│                          ▼                                              │
│  Attacker learns:  Active connections, traffic patterns, timing         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

> **Mitigation**: Akamai hides your origin entirely. Attackers only see Akamai's edge IPs—your server's port usage is invisible.

---

#### Connection Hijacking

An attacker attempts to inject packets into an existing TCP session by guessing the ephemeral port and TCP sequence numbers.

**What the attacker must guess:**

| Parameter | Difficulty | Notes |
|-----------|------------|-------|
| Ephemeral port | 1 in ~28,000 | Randomized on modern systems |
| TCP sequence number | 1 in ~4 billion | But receive window narrows this |
| Timing | Connection must be active | Sessions can be short-lived |
| Source IP | Must spoof correctly | Many networks filter spoofed packets |

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     CONNECTION HIJACKING ATTEMPT                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   Legitimate Session:                                                   │
│   Client:54321 ◄─────────────────────────────────────► Server:443       │
│        │                                                    │           │
│        │    seq=1000, ack=5000 (actual values)              │           │
│        │                                                    │           │
│        │                                                    │           │
│   Attacker (off-path):                                      │           │
│        │                                                    │           │
│        └──── Spoofed packet ────────────────────────────────┘           │
│              src=Client:54321, dst=Server:443                           │
│              seq=??? (must guess within window)                         │
│                                                                         │
│   Must correctly guess:                                                 │
│   • Port 54321 (1 in 28,000)                                            │
│   • Seq ~1000 within receive window (1 in millions)                     │
│   • That connection is still active                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Difficulty by attacker position:**

| Position | Difficulty | Can See Traffic? | Attack Feasibility |
|----------|------------|------------------|-------------------|
| Off-path (internet) | Very Hard | No | Must guess everything blind |
| Same network segment | Medium | Yes (sniffing) | Can observe ports and seq numbers |
| On-path (MITM) | Trivial | Yes | Full control, can modify in transit |

---

#### Why TLS Mitigates Injection Attacks

Even if an attacker successfully injects packets into a TCP stream, **TLS makes the attack useless**:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      TLS PROTECTION LAYERS                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   1. ENCRYPTION                                                         │
│      └─► Attacker can't read payload to understand context              │
│      └─► Injected data would be random garbage after decryption         │
│                                                                         │
│   2. MESSAGE AUTHENTICATION (MAC)                                       │
│      └─► Each record has cryptographic integrity check                  │
│      └─► Tampered packets fail MAC verification → connection reset      │
│                                                                         │
│   3. SEQUENCE NUMBERS (TLS layer)                                       │
│      └─► TLS has its own sequence tracking inside encryption            │
│      └─► Replay/injection detected even if TCP accepts the packet       │
│                                                                         │
│   4. HANDSHAKE VERIFICATION                                             │
│      └─► Both parties prove identity via certificates                   │
│      └─► Session keys derived from handshake → attacker doesn't have    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Bottom line**: Without the TLS session keys (negotiated during handshake), an attacker can inject TCP packets but **cannot**:
- Read any data
- Inject meaningful application data
- Modify existing data without detection

> **Mitigation**: Akamai terminates TLS at the edge and re-establishes it to your origin. This means attackers face TLS protection on both legs—and Akamai's edge is hardened against protocol-level attacks.

### Akamai CDN: Defense in Depth

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    AKAMAI PROTECTION LAYERS                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  INTERNET                                                               │
│     │                                                                   │
│     ▼                                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  AKAMAI EDGE                                                    │    │
│  │  • Absorbs volumetric attacks (DDoS)                            │    │
│  │  • WAF blocks malicious payloads                                │    │
│  │  • Bot Manager stops automation                                 │    │
│  │  • Hides origin IP/ports                                        │    │
│  │  • Terminates TLS (no direct client→origin)                     │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│     │                                                                   │
│     │  (Only clean, validated traffic)                                  │
│     ▼                                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  YOUR ORIGIN                                                    │    │
│  │  • Sees only Akamai IPs (whitelist them)                        │    │
│  │  • Conntrack tables stay small                                  │    │
│  │  • Port exhaustion nearly impossible                            │    │
│  │  • No direct attacker reconnaissance                            │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

