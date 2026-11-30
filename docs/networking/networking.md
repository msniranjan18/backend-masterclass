# Networking

# Complete Deep Dive: Networking Internals, Cloud Infrastructure & SRE Troubleshooting

## Table of Contents

1. **Part I: Core Network Protocols & How Packets Actually Travel**
   * **Chapter 1: OSI / TCP-IP Layers in Real Life (Frames, Packets, Segments & Encapsulation)**
   * **Chapter 2: Layer 2 Switching, ARP, VLANs (802.1Q) & MAC Learning**
   * **Chapter 3: Layer 3 IP Routing, Subnetting (CIDR), NAT & BGP (How the Internet Routes)**
   * **Chapter 4: Layer 4 Transport — TCP Handshakes, Congestion Control (CUBIC vs. BBR) & UDP / QUIC**
   * **Chapter 5: Layer 7 Application Protocols — DNS Internals, TLS 1.3 Handshakes & HTTP/2 vs. HTTP/3**

2. **Part II: Cloud, Datacenter & Container Networking Architecture**
   * **Chapter 6: Datacenter Leaf-Spine Clos Architecture & ECMP Load Balancing**
   * **Chapter 7: Overlay Networks (`VXLAN`, `Geneve`), `BGP EVPN` & MTU Fragmentation Traps**
   * **Chapter 8: Load Balancing Internals — Layer 4 (`DSR`, `IPVS`, `Maglev`) vs. Layer 7 (`Envoy`, `ALB`)**

3. **Part III: Linux Kernel Networking & High-Performance Data Planes**
   * **Chapter 9: Anatomy of a Packet Inside Linux (`NIC Ring Buffer` $\rightarrow$ `NAPI` $\rightarrow$ `Netfilter` $\rightarrow$ `Socket`)**
   * **Chapter 10: Linux Network Namespaces, `veth` Pairs, Bridges & `eBPF/XDP`**
   * **Chapter 11: Go Example — Building a Production Network Diagnostic & Socket Latency Prober**

4. **Part IV: Real-World SRE Network Incident Playbook**
   * **Chapter 12: Packet Capture Mastery (`tcpdump`, `Wireshark` Filters & `ss`)**
   * **Chapter 13: Production Outage Scenarios (MTU Blackholes, `SYN` Floods, `TIME_WAIT` Exhaustion & Asymmetric Routing)**

---

# Part I: Core Network Protocols & How Packets Actually Travel

## Chapter 1: OSI / TCP-IP Layers in Real Life (Encapsulation)

When your Go service sends `{"ok":true}` over HTTPS to another server, the operating system wraps that payload inside nested envelopes—like putting a letter inside an envelope, inside a shipping box, inside a cargo container:

```
+-----------------------------------------------------------------------------+
| Ethernet Header (L2) | IP Header (L3) | TCP Header (L4) | TLS + HTTP (L7)   |
| Src/Dst MAC Address  | Src/Dst IP     | Src/Dst Port    | {"ok":true}       |
+-----------------------------------------------------------------------------+
|<---------------------------- 1500 Bytes (Standard MTU) -------------------->|
```

* **Layer 2 (Data Link — Ethernet / Wi-Fi):** Moves frames between **two directly connected devices on the same local network** using hardware **MAC addresses** (e.g., `00:1a:2b:3c:4d:5e`).
* **Layer 3 (Network — IPv4 / IPv6):** Moves packets **across multiple networks/routers** from source to destination using logical **IP addresses** (e.g., `10.0.1.5` $\rightarrow$ `172.217.16.14`).
* **Layer 4 (Transport — TCP / UDP / QUIC):** Delivers data to a **specific application process** using **Port numbers** (e.g., `:443`), handling reliability, ordering, and congestion control.
* **Layer 7 (Application — HTTP, gRPC, DNS, TLS):** Defines the message format your application actually understands.

> **Crucial Mental Model:** As a packet hops from router to router across the internet, **Layer 3 IP addresses stay the same** (except through NAT), while **Layer 2 MAC addresses are rewritten at every single router hop**!

---

## Chapter 2: Layer 2 Switching, ARP & VLANs (802.1Q)

### 2.1 How a Network Switch Works (MAC Address Table)
A Layer-2 switch maintains a **CAM (MAC Address) Table** mapping `MAC Address -> Physical Switch Port`:
1. When Server A sends a frame, the switch inspects the **Source MAC** and learns: *"Server A is plugged into Port 4."*
2. It looks up the **Destination MAC**:
   * If found (e.g., Port 9), it forwards the frame **only** to Port 9.
   * If unknown, it floods the frame out all ports except Port 4.

### 2.2 ARP (Address Resolution Protocol)
Your app knows the destination **IP** (`10.0.1.20`), but Ethernet cards only understand **MAC addresses**.
* Before sending an IP packet on a local subnet, the OS checks its **ARP Cache** (`ip neigh show`).
* If missing, it broadcasts an **ARP Request**: *"Who has `10.0.1.20`? Tell `10.0.1.10`."*
* Server B replies with its MAC address, which the OS caches for ~30–60 seconds.

### 2.3 VLANs (IEEE 802.1Q)
VLANs slice one physical switch into multiple isolated virtual switches by inserting a **4-byte VLAN Tag** (VLAN ID `1–4094`) into the Ethernet header:
* **Access Port:** Carries untagged traffic for a single VLAN (e.g., plugged into a bare-metal server).
* **Trunk Port:** Carries tagged traffic for dozens of VLANs simultaneously over a single uplink cable between switches or hypervisors.

---

## Chapter 3: Layer 3 IP Routing, CIDR, NAT & BGP

### 3.1 Longest Prefix Match (How Routers Pick a Path)
When a router receives a packet destined for `10.20.30.45`, it checks its **Routing Table** (`ip route show`) and always picks the **most specific subnet mask (Longest Prefix Match)**:
* `0.0.0.0/0` (Default gateway — matches 0 bits)
* `10.20.0.0/16` (Matches first 16 bits)
* `10.20.30.0/24` (Matches first 24 bits $\rightarrow$ **Winner!**)

### 3.2 NAT (Network Address Translation) & SNAT Port Limits
Because public IPv4 addresses are scarce, cloud VPCs use private RFC 1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`).
* **SNAT (Source NAT / NAT Gateway):** When 500 private EC2/Kubernetes pods connect to `api.stripe.com` through a single NAT Gateway IP (`54.12.34.56`), the NAT Gateway rewrites each connection's source IP to `54.12.34.56` and assigns a unique **Source Port (`1024–65535`)** in its state table.
* **Production Bottleneck (SNAT Port Exhaustion):** Because TCP has only **65,535 ports per destination IP**, a single NAT Gateway IP can open at most ~64,000 simultaneous connections to the *same* external IP (`api.stripe.com:443`). High-throughput microservices hit SNAT port exhaustion quickly unless they reuse HTTP Keep-Alive pools or attach multiple Elastic IPs to the NAT Gateway!

### 3.3 BGP (Border Gateway Protocol)
**BGP** is the routing protocol of the internet (and modern cloud datacenters). Each organization or cloud network is an **Autonomous System (AS)** identified by an **ASN** (e.g., AWS `AS16509`, Cloudflare `AS13335`). BGP routers exchange reachability announcements (*"To reach `203.0.113.0/24`, route through `AS65001`"*), choosing paths based on policy (`AS_PATH` length, `LOCAL_PREF`, `MED`).

---

## Chapter 4: Layer 4 Transport — TCP Internals, CUBIC vs. BBR & QUIC

### 4.1 The TCP 3-Way Handshake & Flow Control
1. **`SYN`:** Client sends initial sequence number (`Seq=100`).
2. **`SYN-ACK`:** Server acknowledges (`Ack=101`) and sends its own sequence number (`Seq=500`).
3. **`ACK`:** Client acknowledges (`Ack=501`). Total latency cost before any data moves: **1 full Round-Trip Time (RTT)**.

**Two Windows Governing TCP Speed:**
* **Receive Window (`rwnd`):** Advertised by the receiver—how much free space remains in its kernel socket receive buffer (prevents overwhelming a slow receiver).
* **Congestion Window (`cwnd`):** Calculated by the sender—how many unacknowledged bytes can be in-flight on the network without causing router queue congestion.
* **Effective Throughput Formula:**
  $$\text{Max Throughput} \le \frac{\min(\text{rwnd}, \text{cwnd})}{\text{RTT}}$$
  *(Notice why high RTT across continents slashes throughput unless TCP Window Scaling is enabled!)*

### 4.2 Congestion Control: CUBIC vs. BBR
* **CUBIC (Traditional Loss-Based):** Keeps increasing sending speed until a **packet drops**, then abruptly cuts its sending rate in half. Great on clean datacenter LANs, but terrible on Wi-Fi or cross-ocean links where a 0.1% random packet loss trick CUBIC into thinking the network is congested.
* **BBR (Bottleneck Bandwidth and RTT — Google):** Measures actual **delivery bandwidth** and **minimum RTT** continuously instead of waiting for packet drops. Switching Linux servers to BBR (`net.ipv4.tcp_congestion_control = bbr`) routinely improves cross-region API throughput by **2x–10x** with lower tail latency.

### 4.3 UDP & QUIC (HTTP/3)
* **UDP:** Connectionless, 8-byte header, zero handshakes, zero guaranteed delivery. Used for DNS, VoIP, video streaming, and VXLAN tunnels.
* **QUIC:** Built on top of UDP by Google/IETF. Combines TCP reliability + TLS 1.3 encryption into a **single 1-RTT handshake** (0-RTT for repeat connections), eliminates TCP Head-of-Line blocking across multiplexed streams, and survives Wi-Fi $\leftrightarrow$ 5G IP changes using **Connection IDs**.

---

## Chapter 5: Layer 7 Protocols — DNS & TLS 1.3

### 5.1 DNS Resolution Chain
When you resolve `api.payments.example.com`:
1. **Local OS Cache / `/etc/hosts` / `systemd-resolved`**
2. **Recursive Resolver** (e.g., CoreDNS in Kubernetes, `1.1.1.1`, or VPC Resolver `.2`)
3. **Root Nameservers (`.`)** $\rightarrow$ points to **TLD Nameservers (`.com`)** $\rightarrow$ points to **Authoritative Nameservers (`example.com`)** $\rightarrow$ returns `A` (IPv4) / `AAAA` (IPv6) record with a **TTL (Time-To-Live)**.

### 5.2 TLS 1.3 Handshake (Why Modern HTTPS Is Faster)
* **TLS 1.2** required **2 full RTTs** before sending HTTP data and allowed weak legacy ciphers.
* **TLS 1.3** completes key exchange (`ECDHE`) and certificate verification in **1 single RTT** (and supports **0-RTT session resumption**), encrypting almost the entire handshake including server certificates.

---

# Part II: Cloud, Datacenter & Container Networking Architecture

## Chapter 6: Datacenter Leaf-Spine Clos Architecture & ECMP

Legacy 3-tier datacenters (Core $\rightarrow$ Aggregation $\rightarrow$ Access) relied on Spanning Tree Protocol (STP), which blocked redundant cables and created severe bottlenecks for east-west microservice traffic.

Modern cloud datacenters use a **2-Tier Leaf-Spine (Clos) Topology**:
* **Leaf Switches (Top-of-Rack / ToR):** Connect directly to physical servers/hypervisors.
* **Spine Switches:** Connect to **every single Leaf switch** in a full mesh.
* **ECMP (Equal-Cost Multi-Path Routing):** Because every Leaf-to-Leaf path has the exact same hop count (2 hops), BGP routers hash each flow's **5-tuple** `(SrcIP, DstIP, SrcPort, DstPort, Protocol)` and spread traffic evenly across all Spine switches simultaneously! *(Using the 5-tuple hash ensures packets of the same TCP connection always take the same physical path and arrive in order.)*

---

## Chapter 7: Overlay Networks (`VXLAN`, `Geneve`) & MTU Fragmentation

In multi-tenant clouds (AWS VPC, Kubernetes CNI, OpenStack), thousands of tenants use overlapping `10.0.0.0/16` IP ranges on the same physical servers.

* **Underlay Network:** The physical datacenter switches and host NICs routing physical host IPs (`192.168.x.x`).
* **Overlay Network:** Virtual tunnels (`VXLAN` or `Geneve`) encapsulating tenant Layer-2 Ethernet frames inside outer UDP packets carrying a **24-bit Tenant ID (`VNI`)**.
* **BGP EVPN:** Replaces noisy Layer-2 broadcast flooding in VXLAN networks by distributing VM MAC-to-Host-IP mappings cleanly via BGP control-plane routes.

### The #1 Overlay Production Bug: MTU Blackholes
* Standard Ethernet **MTU (Maximum Transmission Unit)** is **1500 bytes**.
* VXLAN adds **50 bytes** of outer headers (`14B Eth + 20B IP + 8B UDP + 8B VXLAN`).
* If an inner VM/Pod sends a `1500-byte` packet with the **DF (Don't Fragment)** bit set, the encapsulated packet becomes `1550 bytes`. If physical switches only allow `1500 bytes` and ICMP *"Fragmentation Needed"* packets are blocked by a firewall, **small requests (`ping`, SSH handshake) work fine, while large HTTP POSTs or TLS certificates hang forever!**
* **Fix:** Either enable **Jumbo Frames (`MTU 9000`)** across all physical underlay switches/NICs, or lower inner Pod/VM interface MTUs to **`1450`** (or `1442` for Geneve).

---

## Chapter 8: Load Balancing Internals (Layer 4 vs. Layer 7)

### 8.1 Layer 4 Load Balancing (TCP/UDP Packet Forwarding)
* **NAT Mode:** LB rewrites `DstIP` to a backend server and `SrcIP` to the LB's IP. Return traffic must flow back through the LB.
* **DSR (Direct Server Return):** LB rewrites **only the Destination MAC address** (keeping the VIP as `DstIP`) and forwards the frame to a backend server. The backend server processes the request and sends the response **directly back to the client**, bypassing the LB completely! Used by ultra-high-bandwidth L4 load balancers (Google Maglev, Katran, IPVS) for video and large downloads.

### 8.2 Layer 7 Load Balancing (Reverse Proxy — Envoy, NGINX, AWS ALB)
* Terminates the client's TCP + TLS connection completely, inspects HTTP headers/paths/gRPC methods, and opens a **separate pooled backend connection** to an upstream microservice.
* Enables URL path routing, canary traffic splitting, JWT validation, rate limiting, and gRPC request-level load balancing.

---

# Part III: Linux Kernel Networking & High-Performance Data Planes

## Chapter 9: Anatomy of a Packet Inside Linux

When a packet arrives at a Linux server's physical NIC:
1. **DMA to RX Ring Buffer:** The NIC writes the packet straight into a pre-allocated ring buffer in kernel RAM via DMA (zero CPU involvement).
2. **Hard IRQ $\rightarrow$ `NET_RX_SOFTIRQ` (NAPI):** The NIC triggers an interrupt; Linux switches to NAPI polling mode to drain batches of packets cleanly.
3. **`sk_buff` Allocation:** The kernel wraps the packet metadata in an `sk_buff` structure.
4. **XDP (`eBPF`) Hook:** Runs *before* `sk_buff` allocation—can drop malicious DDoS packets at 20M+ packets/sec.
5. **Netfilter / `iptables` / `nftables` & `conntrack`:** Evaluates firewall rules and NAT translations.
6. **Routing Decision:** Local delivery (push into TCP/UDP socket receive buffer and wake up your Go goroutine via `epoll`) or forward out another NIC.

---

## Chapter 10: Linux Network Namespaces, `veth` Pairs & Bridges

Every container and Kubernetes Pod gets its own isolated network stack using two simple Linux primitives:
* **`netns` (Network Namespace):** An isolated copy of `/proc/net`, interfaces, routing tables, and `iptables` rules.
* **`veth` (Virtual Ethernet Pair):** A virtual patch cable with two ends (`veth0` inside the container namespace, `veth1` in the host namespace). Packets pushed into one end instantly pop out the other.
* **Linux Bridge (`br0`):** A virtual Layer-2 switch in the host kernel connecting dozens of `veth` cables together with the physical NIC (`eth0`).

---

## Chapter 11: Go Example — Socket Latency Breakdown & Multi-Layer Network Prober

In production SRE work, knowing *"the HTTP request took 450ms"* isn't enough—you need to know **which network layer caused the 450ms delay** (DNS lookup? TCP SYN handshake? TLS handshake? Or Server TTFB?).

Using Go's `net/http/httptrace`, you can measure every exact network phase in microseconds:

```go
package netprobe

import (
	"context"
	"crypto/tls"
	"fmt"
	"io"
	"net/http"
	"net/http/httptrace"
	"time"
)

// ProbeResult breaks down an HTTP request into exact network layer timings.
type ProbeResult struct {
	DNSLookup     time.Duration
	TCPConnect    time.Duration
	TLSHandshake  time.Duration
	ServerTTFB    time.Duration
	TotalDuration time.Duration
	StatusCode    int
	RemoteAddr    string
}

// ProbeEndpoint measures DNS, TCP SYN, TLS 1.3 handshake, and TTFB separately
// to pinpoint whether latency spikes are DNS, network path, or application bottlenecks.
func ProbeEndpoint(ctx context.Context, targetURL string) (ProbeResult, error) {
	var res ProbeResult
	var dnsStart, connectStart, tlsStart, gotConn time.Time
	reqStart := time.Now()

	trace := &httptrace.ClientTrace{
		DNSStart: func(_ httptrace.DNSStartInfo) {
			dnsStart = time.Now()
		},
		DNSDone: func(_ httptrace.DNSDoneInfo) {
			res.DNSLookup = time.Since(dnsStart)
		},
		ConnectStart: func(_, _ string) {
			connectStart = time.Now()
		},
		ConnectDone: func(_, addr string, err error) {
			if err == nil {
				res.TCPConnect = time.Since(connectStart)
				res.RemoteAddr = addr
			}
		},
		TLSHandshakeStart: func() {
			tlsStart = time.Now()
		},
		TLSHandshakeDone: func(_ tls.ConnectionState, err error) {
			if err == nil {
				res.TLSHandshake = time.Since(tlsStart)
			}
		},
		GotConn: func(_ httptrace.GotConnInfo) {
			gotConn = time.Now()
		},
		GotFirstResponseByte: func() {
			res.ServerTTFB = time.Since(gotConn)
		},
	}

	req, err := http.NewRequestWithContext(httptrace.WithClientTrace(ctx, trace), http.MethodGet, targetURL, nil)
	if err != nil {
		return res, fmt.Errorf("create request: %w", err)
	}

	// Disable keep-alive on this diagnostic transport so we measure fresh DNS + TCP + TLS
	transport := &http.Transport{
		DisableKeepAlives: true,
	}
	client := &http.Client{
		Transport: transport,
		Timeout:   15 * time.Second,
	}

	resp, err := client.Do(req)
	if err != nil {
		return res, fmt.Errorf("execute probe: %w", err)
	}
	defer func() {
		_, _ = io.Copy(io.Discard, resp.Body)
		_ = resp.Body.Close()
	}()

	res.StatusCode = resp.StatusCode
	res.TotalDuration = time.Since(reqStart)
	return res, nil
}
```

---

# Part IV: Real-World SRE Network Incident Playbook

## Chapter 12: Packet Capture & Socket Inspection Mastery

When logs say `connection reset by peer` or `i/o timeout`, packets on the wire never lie:

```bash
# 1. Inspect active sockets, send/receive queue backlogs, and TCP congestion state (cwnd, rtt)
ss -tin state established '( dport = :443 or sport = :443 )'

# 2. Capture TCP SYN, FIN, and RST flags only on port 8080 (spot dropped connections immediately)
sudo tcpdump -i any -nn 'tcp port 8080 and (tcp[tcpflags] & (tcp-syn|tcp-fin|tcp-rst) != 0)'

# 3. Capture DNS queries and responses in real time
sudo tcpdump -i any -nn 'udp port 53'

# 4. Trace exact packet path across network hops (detects asymmetric routing & packet loss per hop)
mtr -rwzbc 50 api.example.com
```

---

## Chapter 13: Production Outage Scenarios & Fixes

### Scenario 1: `Connection Refused` vs. `Connection Timed Out` vs. `Connection Reset`
Knowing the exact TCP response instantly tells you where the fault lives:
1. **`Connection Refused` (Immediate TCP `RST` packet):** The packet reached the destination server cleanly, and the firewall allowed it—**but no process is listening on that port** (app crashed or bound to `127.0.0.1` instead of `0.0.0.0`).
2. **`Connection Timed Out` (No reply after 3–30s):** Your `SYN` packets were **silently dropped** along the way—almost always a **Security Group, Firewall (`DROP` rule), or missing route table entry**.
3. **`Connection Reset by Peer` (Mid-stream TCP `RST`):** An established connection was abruptly killed—caused by an **application crash**, a **Load Balancer / NAT Gateway idle timeout** (e.g., AWS NLB silently drops idle flows after 350s without sending `RST` until the client tries to reuse the dead socket!), or an **MTU blackhole**.

### Scenario 2: TCP `SYN` Backlog Overflow (Silent Drops Under Traffic Bursts)
* **Symptom:** Clients experience random 1-second or 3-second connection delays during flash sales, even though CPU is at 30%.
* **Root Cause:** Linux maintains two queues for incoming connections: the **SYN Queue** (`tcp_max_syn_backlog`) and the **Accept Queue** (`somaxconn`). In Go, `net.Listen` uses `somaxconn` (historically `128` on older Linux kernels!). If 500 clients connect simultaneously before Go calls `Accept()`, the kernel silently drops `SYN` packets, forcing clients to wait for TCP's 1-second retransmission timer.
* **Fix:** Tune `/etc/sysctl.d/99-network.conf`:
  ```ini
  net.core.somaxconn = 8192
  net.ipv4.tcp_max_syn_backlog = 8192
  net.ipv4.tcp_syncookies = 1
  ```

### Scenario 3: Asymmetric Routing Dropping Packets (`rp_filter`)
* **Symptom:** A multi-homed server (2 NICs: `eth0` and `eth1`) receives packets on `eth1`, sends replies out `eth0`, and Linux silently drops all incoming traffic on `eth1`.
* **Root Cause:** Linux **Reverse Path Filtering (`rp_filter = 1` strict mode)** checks if the reply to an incoming packet on `eth1` would route back out `eth1`. If the default gateway points to `eth0`, the kernel assumes the packet is spoofed and drops it!
* **Fix:** Switch to loose mode (`net.ipv4.conf.all.rp_filter = 2`) on multi-NIC routers, load balancers, and cloud VMs.

### Scenario 4: Ephemeral Port Exhaustion (`TIME_WAIT`)
* **Symptom:** Outbound calls fail with `connect: cannot assign requested address`.
* **Root Cause:** Short-lived HTTP/1.1 connections without Keep-Alive consume all ~28,000 local ephemeral ports (`32768–60999`), leaving sockets stuck in `TIME_WAIT` for 60 seconds.
* **Fix:**
  1. Reuse persistent HTTP/gRPC connection pools in Go (`MaxIdleConnsPerHost = 100+`).
  2. Expand local port range and enable safe `TIME_WAIT` reuse for outbound connections:
     ```ini
     net.ipv4.ip_local_port_range = 10240 65535
     net.ipv4.tcp_tw_reuse = 1
     ```