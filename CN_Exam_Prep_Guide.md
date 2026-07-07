# 📡 Computer Networks — Exam Preparation Guide
### B.Tech VI Semester | CSE / IT / Data Science / AI & ML | Kakatiya University
**Subject Code:** PC3202CS | **Max Marks:** 70 | **Time:** 3 Hours

---

> **How to use this guide:**
> - Questions from Paper **5038/5** are marked 🔵
> - Questions from Paper **5038/4** are marked 🟢
> - Short-answer questions (2 marks / 1 mark) are under **Quick Answers**
> - Long-answer questions (12 marks) are under **Detailed Answers**

---

## 📚 Table of Contents

1. [Unit I — Introduction & Physical Layer](#unit-i--introduction--physical-layer)
2. [Unit II — Data Link Layer](#unit-ii--data-link-layer)
3. [Unit III — Network Layer](#unit-iii--network-layer)
4. [Unit IV — Transport Layer](#unit-iv--transport-layer)
5. [Unit V — Application Layer & Network Security](#unit-v--application-layer--network-security)

---

# UNIT I — Introduction & Physical Layer

> **Syllabus Coverage:** Introduction to Computer Networks, OSI & TCP/IP Reference Models, Network Hardware & Software, Physical Layer: Guided & Wireless Transmission, Circuit/Datagram/Virtual-Circuit Networks, Satellites, Mobile Telephone System.

---

## ✍️ Quick Answers (Short Questions)

---

### 🟢 Q1. What is a protocol?

A **protocol** is a set of rules and conventions that govern communication between two or more entities in a network.

**Key elements of a protocol:**

| Element | Meaning |
|---------|---------|
| **Syntax** | Format/structure of the data |
| **Semantics** | Meaning of each field in the data |
| **Timing** | When data should be sent and at what speed |

**Example:** HTTP defines how web browsers and servers exchange web pages. TCP defines how data is reliably transmitted end-to-end.

---

### 🟢 Q2. List the applications of computer networks.

1. **Business Applications** — file sharing, resource sharing, client-server communication
2. **Communication** — Email, VoIP, video conferencing, instant messaging
3. **World Wide Web** — browsing, e-commerce, online banking
4. **Entertainment** — online gaming, video streaming (YouTube, Netflix)
5. **Education** — e-learning platforms, digital libraries, virtual classrooms
6. **Healthcare** — telemedicine, patient data sharing, remote monitoring
7. **Government** — e-governance, military communication, national databases
8. **Home Networks** — IoT devices, smart home systems, home automation

---

### 🔵 Q3. List different un-guided (wireless) transmission media.

**Un-guided media** transmit signals through free space (no physical conductor):

| Medium | Frequency Range | Use |
|--------|----------------|-----|
| **Radio Waves** | 3 Hz – 1 GHz | AM/FM radio, WiFi |
| **Microwaves** | 1 GHz – 300 GHz | Satellite links, cellular networks |
| **Infrared** | 300 GHz – 400 THz | TV remotes, short-range links |
| **Visible Light / Laser** | ~400–700 THz | Free-space optical links |

- **Radio waves** are omni-directional and can penetrate walls.
- **Microwaves** are directional, used for long-distance point-to-point links.
- **Infrared** is line-of-sight, limited to short distances.

---

## 📝 Detailed Answers (Long Questions — 12 Marks)

---

### 🔵 Q4. Discuss the TCP/IP Reference Model with a neat diagram.

The **TCP/IP Reference Model** (also called the Internet Model) was developed by the U.S. Department of Defense (DARPA). It is a 4-layer model that forms the foundation of the modern Internet.

#### Layers of TCP/IP Model:

```
+--------------------------------------+
|        APPLICATION LAYER            |  <- HTTP, FTP, DNS, SMTP, POP3
+--------------------------------------+
|        TRANSPORT LAYER              |  <- TCP, UDP
+--------------------------------------+
|        INTERNET LAYER               |  <- IP, ICMP, ARP
+--------------------------------------+
|     NETWORK ACCESS (LINK) LAYER     |  <- Ethernet, WiFi, PPP
+--------------------------------------+
```

#### Layer-by-Layer Explanation:

**1. Network Access Layer (Host-to-Network Layer)**
- Deals with how data is physically transmitted over the network medium.
- Handles MAC addresses, framing, and error detection at the hardware level.
- Protocols: Ethernet, Wi-Fi (802.11), ARP.

**2. Internet Layer**
- Responsible for logical addressing and routing of packets across networks.
- Uses IP addresses (IPv4/IPv6) to identify hosts.
- Key Protocols: **IP** (Internet Protocol), **ICMP** (error reporting), **ARP** (address resolution).
- IP is connectionless — each packet is routed independently.

**3. Transport Layer**
- Provides end-to-end communication between processes on different hosts.
- Two protocols:
  - **TCP** (Transmission Control Protocol) — reliable, connection-oriented.
  - **UDP** (User Datagram Protocol) — unreliable, connectionless, faster.
- Uses **port numbers** to identify processes.

**4. Application Layer**
- Provides services directly to user applications.
- Protocols: HTTP/HTTPS, FTP, SMTP, POP3, DNS, Telnet, SSH.

#### Comparison: OSI vs TCP/IP

| Feature | OSI Model | TCP/IP Model |
|---------|-----------|-------------|
| Layers | 7 | 4 |
| Developed by | ISO | DoD / DARPA |
| Approach | Theory-first | Practice-first |
| Usage | Reference model | Practical Internet standard |

---

### 🔵 Q5. What are Switched and Virtual Circuit Networks? Compare them.

#### 1. Datagram (Connectionless) Networks:
- Each packet is routed **independently**.
- Different packets of the same message may take **different paths**.
- No connection setup required. The network layer is **connectionless**.
- Example: The Internet (IP-based).

**Advantages:** Flexible (can route around failures), no setup delay.
**Disadvantages:** Packets may arrive out of order; no delivery guarantee.

---

#### 2. Virtual Circuit Networks (Connection-Oriented):
- A **logical path (virtual circuit)** is established before data transfer begins.
- All packets follow the **same path**.
- Three phases: **Setup → Data Transfer → Teardown**.
- Each packet carries a **VCI (Virtual Circuit Identifier)** instead of a full address.
- Example: ATM, X.25, Frame Relay.

**Advantages:** Packets arrive in order; QoS can be guaranteed.
**Disadvantages:** Requires setup time; if a node fails, all VCs through it break.

---

#### Comparison Table:

| Feature | Datagram Networks | Virtual Circuit Networks |
|---------|------------------|------------------------|
| Connection | Connectionless | Connection-oriented |
| Path | Different per packet | Fixed path (VC) |
| Packet header | Full destination address | VCI (short identifier) |
| Order of packets | May be out of order | Always in order |
| Fault tolerance | High (rerouting possible) | Low (VC breaks on failure) |
| Setup delay | None | Required |
| QoS | Not guaranteed | Can be guaranteed |
| Example | Internet (IP) | ATM, X.25 |

---

### 🟢 Q6. Explain how Networks are classified based on scale.

Networks are classified by their **geographic coverage**:

| Type | Full Name | Scale | Example |
|------|-----------|-------|---------|
| **PAN** | Personal Area Network | ~1–10 meters | Bluetooth headset, USB |
| **LAN** | Local Area Network | ~100 m – 1 km | Office building, campus |
| **MAN** | Metropolitan Area Network | ~10 – 100 km | Cable TV network, city Wi-Fi |
| **WAN** | Wide Area Network | Worldwide | The Internet, ATM networks |

**PAN:** Connects devices owned by a single person. Technologies: Bluetooth, ZigBee.

**LAN:** Connects computers in a limited area (home, school, office). High speed (1–10 Gbps). Technologies: Ethernet (IEEE 802.3), Wi-Fi (IEEE 802.11).

**MAN:** Covers a city or large campus. Used by ISPs to connect LANs. Example: WiMAX (IEEE 802.16).

**WAN:** Spans countries or continents. Uses leased lines, satellite links, fiber optic cables. Owned by telecom companies. Example: The Internet.

---

### 🟢 Q7. Discuss various types of Transmission Media.

#### A. Guided (Wired) Media:

**1. Twisted Pair Cable:**
- Two insulated copper wires twisted together. Twisting reduces EMI.
- **UTP** (Unshielded) — common in LANs (Cat 5, Cat 6).
- **STP** (Shielded) — extra shielding for noisy environments.
- Speed: Up to 10 Gbps (Cat 6a). Cost: Low.

**2. Coaxial Cable:**
- Central copper conductor surrounded by insulation, metallic shield, and outer jacket.
- Better shielding than twisted pair. Used in cable TV, older Ethernet (10Base2, 10Base5).
- Bandwidth: Up to 500 MHz.

**3. Optical Fiber:**
- Transmits data as **light pulses** through a glass/plastic core.
- Extremely high bandwidth (Tbps range). Immune to EMI and eavesdropping.
- **Single-mode fiber** — one light path, long distance (up to 100 km).
- **Multi-mode fiber** — multiple paths, shorter distance.
- Used in backbone networks, undersea cables.

#### B. Unguided (Wireless) Media:

**1. Radio Waves:** Omnidirectional, penetrate buildings. Used in AM/FM radio, WiFi.

**2. Microwaves:** Line-of-sight. Used in cellular networks, satellite communication.

**3. Infrared:** Short range, line-of-sight. Used in TV remotes and indoor links.

---

### 🟢 Q8. Discuss Packet Switching Networks.

**Packet switching** breaks data into small units called **packets**, each routed independently.

#### How it Works:
1. Sender breaks the message into **packets** with headers (source, destination, sequence number).
2. Packets are routed independently through the network.
3. At the destination, packets are **reassembled** in order.

#### Store-and-Forward Mechanism:
Each router receives the entire packet, **stores** it temporarily, then **forwards** it.

#### Types:

| Type | Description |
|------|-------------|
| **Datagram** | Each packet routed independently (connectionless) |
| **Virtual Circuit** | Fixed path established before transmission (connection-oriented) |

#### Advantages:
- Efficient use of bandwidth (bandwidth is shared).
- Robust — packets can be rerouted around failures.
- Multiple users can share the same link simultaneously.

#### Disadvantages:
- Variable delay (jitter) — unsuitable for real-time applications.
- Header overhead on each packet. Packets may arrive out of order.

#### vs. Circuit Switching:

| Feature | Packet Switching | Circuit Switching |
|---------|-----------------|------------------|
| Resource allocation | On-demand | Reserved in advance |
| Bandwidth efficiency | High | Low (idle time wasted) |
| Delay | Variable | Constant |
| Example | Internet | Telephone network (PSTN) |

---

# UNIT II — Data Link Layer

> **Syllabus Coverage:** DLL Design Issues, Framing, Error Control, Flow Control, MAC Sublayer, Channel Allocation Problem, CSMA Protocols, Collision-Free Protocols, IEEE Ethernet, Wireless LANs, Bluetooth, DLL Switching.

---

## ✍️ Quick Answers (Short Questions)

---

### 🟢 Q9. What are the functions of the Data Link Layer?

The **Data Link Layer (DLL)** is Layer 2 of the OSI model. Its functions are:

1. **Framing** — Divides the stream of bits into manageable frames.
2. **Physical Addressing** — Adds MAC addresses to identify source and destination.
3. **Error Control** — Detects and corrects errors in frames (CRC, parity).
4. **Flow Control** — Prevents fast sender from overwhelming a slow receiver.
5. **Access Control** — Determines which device has control of the shared channel.
6. **Link Management** — Establishes and terminates logical links.

---

### 🟢 Q10. What is the purpose of the Medium Access Control (MAC) sublayer?

The **MAC sublayer** is the lower part of the Data Link Layer. Its purpose is to:

- **Control access to the shared transmission medium** in broadcast networks (like Ethernet, Wi-Fi).
- Determine **which device transmits at what time** to avoid collisions.
- Assign **MAC addresses** (48-bit hardware addresses) to uniquely identify devices on a LAN.
- Implement protocols like **CSMA/CD** (Ethernet) and **CSMA/CA** (Wi-Fi).

Without MAC, multiple devices transmitting simultaneously would cause **collisions** and data corruption.

---

### 🔵 Q11. What is the Channel Allocation Problem?

The **channel allocation problem** refers to the challenge of distributing a single shared broadcast channel among multiple competing users efficiently and fairly.

**Two approaches:**

| Approach | Description | Example |
|----------|-------------|---------|
| **Static** | Channel divided into fixed slots (FDMA, TDMA, CDMA) | FM radio stations |
| **Dynamic** | Channel allocated on-demand | CSMA, ALOHA, Ethernet |

**Problem with static allocation:** If a user has nothing to send, their slot is wasted.
**Dynamic allocation** solves this but introduces the risk of **collisions**.

---

## 📝 Detailed Answers (Long Questions — 12 Marks)

---

### 🔵🟢 Q12. What is Framing? Explain different Framing Techniques employed by the Data Link Layer.

#### What is Framing?
The Physical Layer transmits a raw stream of bits. The Data Link Layer must **divide this bit stream into discrete frames** so that each frame can be processed independently (error-checked, acknowledged). This process is called **framing**.

**Why framing is needed:**
- To identify start and end of each packet.
- To enable per-frame error detection.
- To provide a unit of retransmission.

---

#### Framing Techniques:

**1. Character Count Method:**
- The first field in the frame header contains the **total number of characters** in the frame.
- The receiver reads this count and knows where the frame ends.

```
| 5 | A | B | C | D |   <- Frame with 5 characters including the count field
```

**Problem:** If the count field is corrupted, the receiver loses **synchronization** completely. Very fragile, not used in practice.

---

**2. Flag Bytes with Byte Stuffing (Character-Oriented Framing):**
- Special **flag byte** (e.g., `0x7E`) marks the start and end of each frame.
- Problem: What if the flag byte appears inside the data?
- Solution: **Byte stuffing** — the sender inserts an **escape byte (ESC = 0x7D)** before any flag or ESC byte in the data. The receiver removes escape bytes.

```
FLAG | ... DATA (with ESC stuffing) ... | FLAG
```

**Used in:** PPP (Point-to-Point Protocol).

---

**3. Flag Bits with Bit Stuffing (Bit-Oriented Framing):**
- A special **flag bit pattern** (e.g., `01111110`) marks frame boundaries.
- Problem: The flag pattern may appear in data.
- Solution: **Bit stuffing** — after every 5 consecutive `1`s in the data, the sender inserts a `0`. The receiver removes it.

```
Data: 0111110  =>  Transmitted: 01111100  (0 stuffed after five consecutive 1s)
```

**Used in:** HDLC (High-Level Data Link Control), SDLC.

---

**4. Physical Layer Coding Violations:**
- Uses **invalid signals** in the physical layer encoding as frame delimiters.
- In Manchester encoding, a high-high or low-low transition (invalid in normal data) is used as a delimiter.
- No overhead needed in the data itself.
- **Used in:** IEEE 802.4, Token Ring.

---

#### Summary Table:

| Technique | Method | Problem | Solution |
|-----------|--------|---------|----------|
| Character Count | Count in header | Count corruption | Not used in practice |
| Byte Stuffing | Flag + ESC | Flag in data | Insert ESC byte |
| Bit Stuffing | Flag bits | Flag pattern in data | Insert extra 0 after five 1s |
| Coding Violations | Invalid signals | None (no overhead) | Use layer-1 signal codes |

---

### 🟢 Q13. Explain Sliding Window Protocol.

#### Need for Sliding Window:
**Stop-and-Wait** protocol sends one frame and waits for ACK — very inefficient. **Sliding Window** allows multiple frames to be in transit simultaneously.

#### Concept:
- Both sender and receiver maintain a **window** (buffer of allowed frames).
- **Sender Window Size (SWS):** Number of frames that can be sent without receiving an ACK.
- **Receiver Window Size (RWS):** Number of out-of-order frames the receiver can buffer.

```
Sender:  [ W1 | W2 | W3 | W4 ]  -> sent, waiting for ACKs
                              ^ window slides right as ACKs arrive
```

#### Two Variants:

**1. Go-Back-N (GBN):**
- Receiver Window Size = 1 (no buffering out-of-order frames).
- If frame `N` is lost or erroneous, the receiver discards all subsequent frames.
- Sender must **retransmit frame N and all frames after it**.
- Sequence numbers needed: `2^n` (for window size `2^n - 1`).
- Simple receiver, wastes bandwidth on retransmission.

**2. Selective Repeat (SR):**
- Receiver buffers out-of-order frames.
- Only the **specific erroneous frame is retransmitted**.
- More efficient but receiver needs larger buffer.
- Window size <= `2^(n-1)`.

#### Efficiency:
```
Efficiency = W / (1 + 2a)
  where:
    W = window size
    a = propagation delay / transmission time
```

---

### 🔵 Q14. Write about IEEE Ethernet Protocol.

#### What is Ethernet?
**Ethernet** is the dominant LAN technology defined by IEEE standard **802.3**. Originally developed at Xerox PARC by Metcalfe and Boggs (1973).

#### Ethernet Frame Format:

```
| Preamble (7B) | SFD (1B) | Dest MAC (6B) | Src MAC (6B) | Type (2B) | Data (46-1500B) | CRC (4B) |
```

| Field | Size | Purpose |
|-------|------|---------|
| Preamble | 7 bytes | Synchronization (alternating 1s and 0s) |
| SFD | 1 byte | `10101011` — marks start of frame |
| Destination MAC | 6 bytes | Hardware address of receiver |
| Source MAC | 6 bytes | Hardware address of sender |
| Type/Length | 2 bytes | Protocol type (IPv4=0x0800) or data length |
| Data + Padding | 46–1500 bytes | Payload (minimum 46 bytes enforced) |
| CRC | 4 bytes | Error detection (CRC-32) |

#### CSMA/CD — Ethernet's MAC Protocol:

Ethernet uses **Carrier Sense Multiple Access with Collision Detection (CSMA/CD)**:

1. **Carrier Sense:** Before transmitting, a node listens to check if the channel is idle.
2. **Multiple Access:** All nodes share the same medium.
3. **Collision Detection:** If two nodes transmit simultaneously, both detect the collision.
4. After collision: both nodes send a **jam signal** (48 bits), then wait a random time (**binary exponential backoff**) before retrying.

#### Binary Exponential Backoff:
- After `k`th collision, wait a random number of slot times from `{0, 1, ..., 2^k - 1}`.
- After 16 failures, the transmission is aborted and an error is reported.

#### Ethernet Standards Evolution:

| Standard | Speed | Medium |
|----------|-------|--------|
| 10Base2 | 10 Mbps | Thin coaxial cable |
| 10BaseT | 10 Mbps | UTP (Cat 3) |
| 100BaseTX (Fast Ethernet) | 100 Mbps | UTP (Cat 5) |
| 1000BaseT (Gigabit Ethernet) | 1 Gbps | UTP (Cat 5e) |
| 10GBaseT | 10 Gbps | UTP (Cat 6a) |

**Key Features:**
- **Connectionless** and **Unreliable** at the Ethernet level (no ACKs).
- Modern Ethernet uses **switches** (not hubs) — full-duplex, no collisions.

---

### 🟢 Q15. What are the different Random Access Protocols? Discuss any one technique.

**Random Access Protocols** allow nodes to transmit whenever they have data, without a centralized controller. Collisions may occur and must be handled.

#### Types:
1. **ALOHA** (Pure ALOHA, Slotted ALOHA)
2. **CSMA** (1-persistent, non-persistent, p-persistent)
3. **CSMA/CD** — used in wired Ethernet
4. **CSMA/CA** — used in wireless IEEE 802.11

---

#### Detailed: CSMA/CD

**Steps:**
1. Station wants to transmit → senses the channel.
2. If channel is **idle** → transmit immediately.
3. If channel is **busy** → wait until idle, then transmit.
4. While transmitting, **monitor the channel** for collisions.
5. If **collision detected** → stop transmitting, send **jam signal** (48 bits).
6. After jam signal → wait a random **backoff time** (binary exponential backoff).
7. **Retry** after backoff.

**Minimum frame size requirement:**
- Frame must be large enough so that the sender is still transmitting when the collision signal arrives.
- Minimum frame size in Ethernet = **64 bytes**.

---

# UNIT III — Network Layer

> **Syllabus Coverage:** Network Layer Design Issues, Datagram & Virtual Circuit Subnets, Routing Algorithms (Dijkstra's Link State, Distance Vector), Congestion Control, QoS, Internetworking, IPv4, IPv6, IP Addressing.

---

## ✍️ Quick Answers (Short Questions)

---

### 🔵 Q16. What are Datagrams?

A **datagram** is a self-contained, independent packet of data that carries all the information needed for routing from source to destination.

- Each datagram is routed **independently** through the network.
- Different datagrams of the same message may travel via **different paths**.
- No prior connection setup is needed.
- Routers use the **destination IP address** in each datagram's header to make forwarding decisions.
- Example: IP packets on the Internet are datagrams.

**Key properties:** No guaranteed delivery; packets may arrive out of order; no resource reservation.

---

### 🟢 Q17. What are the design issues of the Network Layer?

1. **Store-and-Forward Packet Switching** — Routers receive complete packets before forwarding.
2. **Services Provided to Transport Layer** — Connection-oriented (VC) vs. connectionless (datagram).
3. **Routing Algorithms** — Algorithms to decide the best path for packets.
4. **Congestion Control** — Prevent network overload.
5. **Quality of Service (QoS)** — Ensure delay and bandwidth guarantees.
6. **Internetworking** — Connecting heterogeneous networks together.
7. **Addressing** — Logical (IP) addressing scheme.
8. **Fragmentation** — Breaking large packets to fit smaller MTU links.

---

### 🟢 Q18. What is the difference between IPv4 and IPv6?

| Feature | IPv4 | IPv6 |
|---------|------|------|
| Address Size | 32 bits | 128 bits |
| Address Format | Dotted decimal (e.g., 192.168.1.1) | Hexadecimal groups (e.g., 2001:0db8::1) |
| Total Addresses | ~4.3 billion | ~3.4 x 10^38 |
| Header Size | 20–60 bytes (variable) | 40 bytes (fixed) |
| Fragmentation | At routers and sender | Only at sender |
| Checksum | Present | Removed |
| NAT required? | Yes (due to address shortage) | No |
| Security (IPSec) | Optional | Built-in |
| Broadcast | Supported | Replaced by Multicast & Anycast |
| Configuration | Manual or DHCP | Auto-configuration (SLAAC) |

---

## 📝 Detailed Answers (Long Questions — 12 Marks)

---

### 🔵 Q19. Explain any two Dynamic Routing Protocols employed by the Network Layer.

**Dynamic routing** protocols allow routers to automatically discover and update routes. Two major types:

---

#### 1. Link State Routing (OSPF — Open Shortest Path First)

**Algorithm:** Dijkstra's Shortest Path Algorithm.

**How it works:**
1. Each router **discovers its neighbors** and the cost (delay/bandwidth) to each.
2. Each router broadcasts a **Link State Packet (LSP)** to **all** routers in the network (flooding).
3. Every router builds a **complete topology map** of the entire network.
4. Each router independently runs **Dijkstra's algorithm** to compute the shortest path to every destination.
5. Routes are updated when topology changes.

**LSP contents:** Router's identity, list of neighbors and link costs, sequence number, TTL.

**Advantages:** Converges quickly, no routing loops, each router has complete view of network.

**Disadvantages:** High memory and CPU usage; flooding causes high bandwidth usage.

**Example Protocol:** OSPF — used within an Autonomous System (AS).

---

#### 2. Distance Vector Routing (RIP — Routing Information Protocol)

**Algorithm:** Bellman-Ford Algorithm.

**How it works:**
1. Each router maintains a **distance table** showing cost to every destination via each neighbor.
2. Routers periodically share their **distance vector** (routing table) with **immediate neighbors only**.
3. Each router updates its table using:
   ```
   D(x, y) = min over all neighbors v { cost(x, v) + D(v, y) }
   ```
4. This continues until tables **converge** (stabilize).

**Problems:**
- **Count-to-infinity problem** — when a link fails, incorrect routing info circulates slowly.
- **Solutions:** Split horizon, Poison reverse, hold-down timers.

**Advantages:** Simple to implement, low computation overhead per router.

**Disadvantages:** Slow convergence; count-to-infinity problem.

**Example Protocol:** RIP — uses hop count as metric, max 15 hops.

---

#### Comparison:

| Feature | Link State (OSPF) | Distance Vector (RIP) |
|---------|------------------|----------------------|
| Algorithm | Dijkstra | Bellman-Ford |
| Information Shared | LSPs flooded to all | Distance vector to neighbors |
| Network View | Complete | Local (neighbor info only) |
| Convergence | Fast | Slow |
| Loop Risk | None | Count-to-infinity problem |

---

### 🔵 Q20. Discuss IPv4 Address Classification with Examples.

**IPv4** uses **32-bit** addresses written in dotted-decimal notation (e.g., `192.168.1.1`).

#### Classful Addressing:

| Class | First Bits | Range | Network Bits | Host Bits | Default Subnet Mask | Use |
|-------|-----------|-------|-------------|----------|-------------------|-----|
| **A** | 0xxx | 0.0.0.0 – 127.255.255.255 | 8 | 24 | 255.0.0.0 | Large organizations (~16M hosts) |
| **B** | 10xx | 128.0.0.0 – 191.255.255.255 | 16 | 16 | 255.255.0.0 | Medium organizations (~65K hosts) |
| **C** | 110x | 192.0.0.0 – 223.255.255.255 | 24 | 8 | 255.255.255.0 | Small organizations (254 hosts) |
| **D** | 1110 | 224.0.0.0 – 239.255.255.255 | N/A | N/A | N/A | Multicast |
| **E** | 1111 | 240.0.0.0 – 255.255.255.255 | N/A | N/A | N/A | Reserved/Experimental |

#### Examples:
- `10.0.0.1` — **Class A** (first octet: 10, starts with 0)
- `172.16.5.4` — **Class B** (first octet: 172, in range 128–191)
- `192.168.1.100` — **Class C** (first octet: 192, in range 192–223)
- `224.0.0.1` — **Class D** (Multicast — all hosts on a subnet)

#### Special Addresses:

| Address | Meaning |
|---------|---------|
| `127.0.0.1` | Loopback (localhost) |
| `0.0.0.0` | This host (used at boot) |
| `255.255.255.255` | Limited broadcast |
| `192.168.x.x`, `10.x.x.x`, `172.16-31.x.x` | Private addresses (RFC 1918) |

#### CIDR (Classless Inter-Domain Routing):
Modern networks use **CIDR** (e.g., `192.168.1.0/24`) which allows flexible subnet sizes.

- `/24` means 24 network bits → 8 host bits → 256 addresses (254 usable).

#### Subnetting Example:
Network: `192.168.1.0/24` split into 4 subnets (/26):
- `192.168.1.0/26` — 62 hosts
- `192.168.1.64/26` — 62 hosts
- `192.168.1.128/26` — 62 hosts
- `192.168.1.192/26` — 62 hosts

---

### 🟢 Q21. What is Routing? Write a brief note on Link State Routing Algorithm.

#### What is Routing?
**Routing** is the process of selecting the **optimal path** for data packets to travel from a source to a destination across a network.

**Functions:** Maintain routing tables; exchange routing information; select best path based on metrics (hop count, delay, bandwidth).

#### Link State Routing Algorithm (Dijkstra's):

**Concept:** Each router builds a complete map of the network and finds the shortest path to every node.

**Steps:**
1. Discover neighbors using **HELLO packets**.
2. Measure link costs (delay, via echo packets).
3. Build an **LSP (Link State Packet)** and flood it to all routers.
4. Each router now has the complete network graph.
5. Run **Dijkstra's algorithm** on the graph.

**Dijkstra's Algorithm:**
```
Initialize: D(source) = 0, D(all others) = infinity
Repeat:
  Select unvisited node u with smallest D(u)
  For each neighbor v of u:
    if D(u) + cost(u,v) < D(v):
      D(v) = D(u) + cost(u,v)
      update path
Until all nodes visited
```

**Example:**
```
    A ---2--- B
    |         |
    4         1
    |         |
    C ---3--- D
```
From A: D(B)=2, D(C)=4, D(D)=3 (via B: 2+1=3)

**Advantages:** Fast convergence, loop-free, accurate.

**Disadvantages:** High memory usage, flooding overhead, complex implementation.

---

### 🟢 Q22. Define Fragmentation. What is the role of Fragmentation in Internetworking?

#### What is Fragmentation?
**Fragmentation** is the process of breaking a large IP datagram into smaller pieces (**fragments**) so that each fragment fits within the **MTU (Maximum Transmission Unit)** of the underlying network.

| Network | MTU |
|---------|-----|
| Ethernet | 1500 bytes |
| Wi-Fi | 2304 bytes |
| FDDI | 4500 bytes |

#### Why is Fragmentation Needed?
When a packet travels from one network to another with a smaller MTU, it must be fragmented.

#### IPv4 Fragmentation Fields:

| Field | Purpose |
|-------|---------|
| **Identification** | All fragments share same ID |
| **Fragment Offset** | Position in original datagram (in 8-byte units) |
| **MF (More Fragments) flag** | 1 = more fragments; 0 = last fragment |
| **DF (Don't Fragment) flag** | If set, router drops packet and sends ICMP error |

#### Example:
A 4000-byte datagram through Ethernet (MTU=1500):
- Fragment 1: bytes 0–1479, MF=1, offset=0
- Fragment 2: bytes 1480–2959, MF=1, offset=185 (1480/8)
- Fragment 3: bytes 2960–3999, MF=0, offset=370

#### Reassembly:
- Performed **only at the destination host** in IPv4.
- In **IPv6**, fragmentation is done only at the source; routers do not fragment.

#### Role in Internetworking:
- Enables packets to traverse networks with different MTU sizes.
- Makes IP protocol **network-independent**.
- Ensures seamless internetworking across heterogeneous networks (Ethernet, Wi-Fi, ATM).

---

### 🟢 Q23. Explain Traffic Shaping Methods.

**Traffic shaping** regulates the rate and volume of data injected into the network to prevent **congestion**.

#### Method 1: Leaky Bucket Algorithm

**Analogy:** Water poured into a leaky bucket at any rate, but drips out at a constant rate.

```
Bursty input --> [ Leaky Bucket / Queue ] --> Constant output rate
```

**How it works:**
- Packets enter a fixed-size **queue (bucket)**.
- Packets are released from the queue at a **fixed rate** (one per clock tick).
- If the bucket is full, excess packets are **discarded**.

**Properties:** Output is always at constant rate regardless of input burstiness. Simple.

**Limitation:** Even if network is idle, output cannot exceed fixed rate — wastes available capacity.

---

#### Method 2: Token Bucket Algorithm

**Improvement over leaky bucket** — allows **controlled burstiness**.

**How it works:**
- Tokens are added to a bucket at a fixed rate `r`.
- Bucket has a maximum capacity of `b` tokens.
- To send a packet of size `n` bits, the sender must first obtain `n` tokens.
- If enough tokens are available: send the packet and consume tokens.
- If not enough tokens: wait (or discard).

**Properties:**
- Can send a **burst** of up to `b` bytes if tokens have accumulated.
- Long-term rate is capped at `r` tokens/second.
- More flexible than leaky bucket.

---

#### Comparison:

| Feature | Leaky Bucket | Token Bucket |
|---------|-------------|-------------|
| Output rate | Always constant | Allows bursts |
| Burst allowed? | No | Yes (up to b bytes) |
| Flexibility | Low | High |
| Use case | CBR services | VBR services |

---

# UNIT IV — Transport Layer

> **Syllabus Coverage:** Transport Service, Elements of Transport Protocols, TCP Connection Establishment (3-Way Handshake), UDP, TCP Protocols, Sockets, Buffering, Flow Control, Error Control.

---

## ✍️ Quick Answers (Short Questions)

---

### 🔵 Q24. What is a Service Access Point (SAP) in the Transport Layer?

A **Service Access Point (SAP)** in the Transport Layer is the **port number** — an address that identifies a specific process or service on a host.

- The combination of **IP address + Port Number** is called a **socket**.
- **Well-known port numbers:**

| Port | Service |
|------|---------|
| 80 | HTTP |
| 443 | HTTPS |
| 25 | SMTP |
| 110 | POP3 |
| 53 | DNS |
| 21 | FTP |
| 22 | SSH |

Port number ranges:
- **0–1023:** Well-known ports (system/standard services)
- **1024–49151:** Registered ports (application-specific)
- **49152–65535:** Ephemeral/dynamic ports (assigned at runtime)

---

### 🟢 Q25. Define Socket.

A **socket** is the combination of an **IP address and a port number**, representing one endpoint of a network communication.

```
Socket = IP Address : Port Number
Example: 192.168.1.10:8080
```

- A socket uniquely identifies a communication endpoint.
- A **connection** requires TWO sockets: one at each end.
- Sockets are the **API** through which applications access network services.
- Types: **Stream socket** (TCP — reliable), **Datagram socket** (UDP — unreliable).

---

### 🟢 Q26. What is Buffering?

**Buffering** is the temporary storage of data in memory (a **buffer**) while it is being transferred between two processes with different speeds.

**Why buffering is needed:**
- The sender may produce data faster than the receiver can consume it.
- Network transmission speeds vary. Prevents data loss during bursts.

**Types of buffers in TCP:**

| Buffer | Purpose |
|--------|---------|
| Send Buffer | Holds data sent but not yet acknowledged |
| Receive Buffer | Holds data received but not yet read by the application |

In **UDP**, if the receive buffer overflows, packets are **silently discarded**.

---

## 📝 Detailed Answers (Long Questions — 12 Marks)

---

### 🔵 Q27. Write about Different Elements of Transport Layer Protocols.

The transport layer provides end-to-end communication services. Key **elements** include:

#### 1. Addressing (TSAPs / Ports)
- Transport Service Access Points (TSAPs) = **port numbers**.
- Identify which application process to deliver data to.
- **NSAP** = IP address (network layer address). Full addressing: `IP:Port` = socket.

#### 2. Connection Establishment
- Setting up a reliable connection before data transfer.
- Uses **3-way handshake** in TCP.
- Sequence numbers ensure each connection is uniquely identified.

#### 3. Connection Release
- **Asymmetric release** — one side closes; abrupt, data may be lost.
- **Symmetric release** — each direction independently closed (TCP FIN/FIN-ACK).

#### 4. Error Control & Acknowledgments
- Transport layer adds **sequence numbers** to each segment.
- Receiver sends **ACKs** (acknowledgments).
- Sender retransmits if ACK is not received within **timeout**.
- **Checksum** detects corrupted segments (both TCP and UDP have checksums).

#### 5. Flow Control
- Prevents the sender from overwhelming the receiver.
- **TCP uses a sliding window** based on receiver's advertised window size.
- Receiver adjusts window size dynamically based on available buffer.

#### 6. Multiplexing / Demultiplexing
- **Multiplexing (upward):** Multiple apps share one network connection.
- **Demultiplexing (downward):** Incoming segments are routed to the correct process using port numbers.

#### 7. Congestion Control
- TCP mechanisms: **Slow Start, Congestion Avoidance, Fast Retransmit, Fast Recovery**.
- UDP has no congestion control.

#### 8. Buffering
- Both sender and receiver maintain buffers to handle bursts and rate mismatches.

---

### 🔵🟢 Q28. Discuss how TCP Connection Establishment is done (3-Way Handshake).

TCP is a **connection-oriented** protocol. Before data is exchanged, a connection must be established using the **Three-Way Handshake**.

#### TCP 3-Way Handshake:

```
Client                                   Server
  |                                         |
  |-------- SYN (seq=x) ------------------>|   Step 1: Client sends SYN
  |                                         |
  |<------- SYN-ACK (seq=y, ack=x+1) ------|   Step 2: Server responds SYN-ACK
  |                                         |
  |-------- ACK (ack=y+1) ---------------->|   Step 3: Client acknowledges
  |                                         |
  |========= DATA TRANSFER ================|   Connection established
```

#### Detailed Steps:

**Step 1 — SYN (Client to Server):**
- Client chooses a random **Initial Sequence Number (ISN)**: `x`.
- Sends a **SYN segment** with `SYN=1`, `seq=x`.
- Client enters `SYN_SENT` state.

**Step 2 — SYN-ACK (Server to Client):**
- Server receives SYN, chooses its own ISN: `y`.
- Sends **SYN-ACK** with `SYN=1`, `ACK=1`, `seq=y`, `ack=x+1`.
- Server enters `SYN_RCVD` state.
- `ack=x+1` means "I received up to x, expecting x+1 next".

**Step 3 — ACK (Client to Server):**
- Client sends **ACK** with `ACK=1`, `seq=x+1`, `ack=y+1`.
- Both sides enter **ESTABLISHED** state. Data transfer begins.

#### Why 3-Way (not 2-Way)?
- 2-way handshake cannot prevent **delayed duplicate connections** (old SYN arriving late).
- 3-way handshake ensures both sides agree on **both** ISNs, preventing confusion.

#### TCP Connection Termination (4-Way Handshake):
```
Client         Server
  |-- FIN --->|    Client closes its send side
  |<-- ACK ---|    Server ACKs
  |<-- FIN ---|    Server closes its send side
  |-- ACK --->|    Client ACKs, waits TIME_WAIT (2 x MSL)
```

#### TCP Segment Header:
```
+--------------------+--------------------+
|   Source Port (16) |   Dest Port (16)   |
+--------------------------------------------+
|           Sequence Number (32)             |
+--------------------------------------------+
|        Acknowledgment Number (32)          |
+----------+--------+------------------------+
| Data Offset | Flags (URG ACK PSH RST SYN FIN) | Window Size |
+--------------------+--------------------+
|   Checksum (16)    | Urgent Pointer (16)|
+--------------------------------------------+
|           Options + Data (variable)        |
+--------------------------------------------+
```

---

### 🟢 Q29. What are the different Transport Service Primitives? Discuss.

**Transport Service Primitives** are the operations (system calls) that define the interface between the transport layer and the application layer.

#### UNIX/Berkeley Socket Primitives:

| Primitive | Meaning |
|-----------|---------|
| `SOCKET` | Create a new communication endpoint |
| `BIND` | Attach a local address (IP:Port) to a socket |
| `LISTEN` | Announce willingness to accept connections; set queue size |
| `ACCEPT` | Block until a connection request arrives; accept it |
| `CONNECT` | Actively attempt to establish a connection to a server |
| `SEND` | Send data over the connection |
| `RECEIVE` | Receive data from the connection |
| `CLOSE` | Release the connection |

#### Client-Server Interaction:
```
Server:                            Client:
SOCKET()                           SOCKET()
BIND()                             CONNECT() -------> (3-way handshake)
LISTEN()                           SEND(data)
ACCEPT() <--------------------------
RECEIVE(data)
SEND(response)                     RECEIVE(response)
CLOSE()                            CLOSE()
```

#### OSI Transport Service Primitives (formal model):

| Primitive | Type | Meaning |
|-----------|------|---------|
| T-CONNECT.request | --> | Establish connection |
| T-CONNECT.indication | <-- | Incoming connection |
| T-CONNECT.response | --> | Accept connection |
| T-CONNECT.confirm | <-- | Connection confirmed |
| T-DATA.request | --> | Send data |
| T-DATA.indication | <-- | Data received |
| T-DISCONNECT.request | --> | Close connection |
| T-DISCONNECT.indication | <-- | Connection closed |

---

### 🟢 Q30. Write a brief note on UDP (User Datagram Protocol).

**UDP** is a **connectionless, unreliable** transport layer protocol defined in RFC 768.

#### UDP Header Format:
```
+--------------------+--------------------+
|   Source Port (16) |  Dest Port (16)    |
+--------------------+--------------------+
|    Length (16)     |   Checksum (16)    |
+--------------------------------------------+
|           Data (variable)                  |
+--------------------------------------------+
```
Total header size: only **8 bytes** (vs. 20 bytes for TCP).

#### Characteristics:

| Feature | UDP |
|---------|-----|
| Connection | Connectionless (no handshake) |
| Reliability | Unreliable (no ACK, no retransmission) |
| Order | No guarantee of order |
| Flow Control | None |
| Congestion Control | None |
| Speed | Very fast (low overhead) |
| Header Size | 8 bytes |

#### When to Use UDP:
Real-time applications where speed matters more than reliability:
- Video streaming (YouTube, Netflix)
- VoIP (Skype, Zoom)
- Online gaming
- DNS queries
- DHCP, SNMP

#### Advantages:
- Low latency (no connection setup). Low overhead (tiny 8-byte header).
- Supports broadcast and multicast.

#### Disadvantages:
- No reliability, no flow control, no congestion control.
- No guarantee of delivery or order.

---

# UNIT V — Application Layer & Network Security

> **Syllabus Coverage:** DNS, Electronic Mail (SMTP, MIME, POP3, IMAP), World Wide Web, URLs, HTML, Multimedia. Network Security: Cryptography, Symmetric-Key Algorithms (DES, AES), Public-Key Algorithms (RSA).

---

## ✍️ Quick Answers (Short Questions)

---

### 🔵🟢 Q31. What are URI and URL? / What are the uses of URL?

#### URI (Uniform Resource Identifier):
A **URI** is a string that uniquely identifies a resource on the Internet. It is the general concept.

#### URL (Uniform Resource Locator):
A **URL** is a specific type of URI that specifies the **location** of a resource and how to access it.

**URL Format:**
```
scheme://host:port/path?query#fragment
https://www.example.com:443/page?id=1#section
```

| Part | Example | Meaning |
|------|---------|---------|
| Scheme | `https` | Protocol to use |
| Host | `www.example.com` | Domain name or IP |
| Port | `443` | Server port (optional) |
| Path | `/page` | Resource location on server |
| Query | `?id=1` | Parameters |
| Fragment | `#section` | Section within page |

**Uses of URL:**
1. Locate web pages (`https://google.com`).
2. Access files via FTP (`ftp://files.example.com/doc.pdf`).
3. Send email (`mailto:user@example.com`).
4. Reference images, videos, scripts in HTML.
5. REST API endpoints in web applications.

---

### 🟢 Q32. Define Encryption.

**Encryption** is the process of transforming readable data (**plaintext**) into an unreadable format (**ciphertext**) using a mathematical algorithm and a **key**, so that only authorized parties can read it.

```
Plaintext + Key --> [Encryption Algorithm] --> Ciphertext
Ciphertext + Key --> [Decryption Algorithm] --> Plaintext
```

**Types:**
- **Symmetric encryption** — same key for encryption and decryption (AES, DES).
- **Asymmetric encryption** — public key encrypts, private key decrypts (RSA).

**Purpose:** Confidentiality, Data integrity, Authentication, Non-repudiation.

---

## 📝 Detailed Answers (Long Questions — 12 Marks)

---

### 🟢 Q33. Write a short note on Domain Name System (DNS).

#### What is DNS?
The **Domain Name System (DNS)** is a distributed, hierarchical naming system that translates **human-readable domain names** (like `www.google.com`) into **IP addresses** (like `142.250.195.68`).

Without DNS, users would have to remember IP addresses for every website.

#### DNS Hierarchy:

```
                    . (Root)
                   /    \
         .com        .org       .edu
        /    \         |
    google  amazon  wikipedia
      |
     www
```

**Levels:**
1. **Root DNS Servers** — Top of hierarchy (13 root server clusters globally).
2. **Top-Level Domain (TLD) Servers** — `.com`, `.org`, `.in`, `.edu`, country codes.
3. **Authoritative DNS Servers** — Store actual `name -> IP` mappings for a domain.
4. **Local DNS Resolver** — Your ISP's or local DNS server that handles queries.

#### DNS Resolution Process (Recursive):

```
Client -> Local DNS Resolver -> Root Server -> TLD Server -> Authoritative Server -> IP
```

1. User types `www.google.com` in browser.
2. Browser checks **local cache** (recent lookups stored here).
3. If not cached -> query **Local DNS Resolver** (ISP's server).
4. Resolver queries **Root Server** -> gets address of `.com` TLD server.
5. Resolver queries **TLD Server** -> gets address of Google's authoritative server.
6. Resolver queries **Google's Authoritative Server** -> gets IP.
7. IP returned to browser -> browser connects.

#### DNS Record Types:

| Type | Meaning | Example |
|------|---------|---------|
| **A** | IPv4 address | `google.com -> 142.250.195.68` |
| **AAAA** | IPv6 address | `google.com -> 2607:f8b0::200e` |
| **MX** | Mail server | `google.com -> gmail-smtp-in.google.com` |
| **CNAME** | Alias | `www -> google.com` |
| **NS** | Name server | `google.com -> ns1.google.com` |
| **PTR** | Reverse lookup | `68.195.250.142 -> google.com` |

#### DNS Caching:
DNS responses are cached for a **TTL (Time-To-Live)** period, reducing query load and speeding up browsing.

---

### 🔵 Q34. Explain POP3 Protocol in Detail.

#### What is POP3?
**POP3 (Post Office Protocol Version 3)** is an application-layer protocol used by email clients to **retrieve emails from a mail server**. Defined in RFC 1939.

**Position in email system:**
```
Sender --> [SMTP] --> Mail Server --> [POP3 / IMAP] --> Recipient's Email Client
```

#### POP3 Operates in 3 Phases:

**Phase 1 — Authorization:**
- Client connects to server on port **110** (or 995 for SSL/TLS).
- Client authenticates with username and password.
```
Client: USER alice
Server: +OK
Client: PASS secret123
Server: +OK alice's mailbox has 3 messages
```

**Phase 2 — Transaction:**

| Command | Function |
|---------|----------|
| `LIST` | List messages and their sizes |
| `STAT` | Number of messages and total size |
| `RETR n` | Retrieve message number n |
| `DELE n` | Mark message n for deletion |
| `NOOP` | No operation (keep alive) |
| `RSET` | Unmark all deletions |
| `TOP n k` | Retrieve headers + first k lines of message n |
| `UIDL n` | Unique ID of message n |

**Phase 3 — Update:**
- Client sends `QUIT`. Server deletes all messages marked with `DELE`. Connection closed.

#### POP3 Characteristics:

| Feature | POP3 |
|---------|------|
| Port | 110 (plain), 995 (SSL) |
| Download model | Downloads and optionally deletes from server |
| Offline support | Yes (emails stored locally) |
| Multiple device sync | Poor (emails deleted from server after download) |
| Suitable for | Single-device email clients |

#### POP3 vs. IMAP:

| Feature | POP3 | IMAP |
|---------|------|------|
| Port | 110/995 | 143/993 |
| Messages stored | Locally | On server |
| Multi-device sync | No | Yes |
| Folder support | No | Yes |

---

### 🔵 Q35. Write a brief note on Symmetric Key Algorithms.

#### What is Symmetric Key Cryptography?
In **symmetric-key cryptography**, the **same key** is used for both **encryption and decryption**.

```
Plaintext + Secret Key --> [Encrypt] --> Ciphertext
Ciphertext + Secret Key --> [Decrypt] --> Plaintext
```

Both sender and receiver must **share the secret key** securely beforehand.

#### Types of Symmetric Ciphers:

**1. Block Ciphers:** Encrypt data in fixed-size **blocks** (e.g., 64 or 128 bits). Examples: DES, 3DES, AES.

**2. Stream Ciphers:** Encrypt data one bit/byte at a time. Suitable for continuous streams. Example: RC4.

---

#### Key Algorithms:

**1. DES (Data Encryption Standard):**
- Block size: **64 bits**. Key size: **56 bits** (effective).
- Uses **16 rounds** of Feistel network structure.
- Standardized by NIST in 1977. **Now considered insecure** — brute-forceable.

**2. Triple DES (3DES):**
- Applies DES **three times** with different keys. Effective key size: 112 or 168 bits.
- Slow (3x DES overhead), being phased out.

**3. AES (Advanced Encryption Standard):**
- Block size: **128 bits**. Key sizes: **128, 192, or 256 bits**.
- Uses **SubBytes, ShiftRows, MixColumns, AddRoundKey** operations.
- Rounds: 10 (128-bit key), 12 (192-bit), 14 (256-bit).
- **Current global standard** — used in HTTPS, WPA2/WPA3, disk encryption.

#### Comparison:

| Algorithm | Block Size | Key Size | Rounds | Status |
|-----------|------------|----------|--------|--------|
| DES | 64 bits | 56 bits | 16 | Broken |
| 3DES | 64 bits | 112/168 bits | 48 | Deprecated |
| AES | 128 bits | 128/192/256 bits | 10/12/14 | Secure (current standard) |

#### Advantages:
- Very **fast** (hardware optimized). Low computational overhead. Suitable for large data volumes.

#### Disadvantages:
- **Key distribution problem**: How do you securely share the key with the other party?
- Does not scale well: `n` users need `n(n-1)/2` unique keys.
- No non-repudiation.

---

### 🟢 Q36. What is Public Key Encryption? Discuss any one approach.

#### What is Public Key (Asymmetric) Encryption?
In **asymmetric cryptography**, two mathematically related keys are used:
- **Public Key** — Known to everyone, used for **encryption**.
- **Private Key** — Known only to the owner, used for **decryption**.

```
Sender: Plaintext + Receiver's Public Key --> Ciphertext
Receiver: Ciphertext + Receiver's Private Key --> Plaintext
```

**Key property:** Knowing the public key does NOT allow you to determine the private key.

---

#### RSA (Rivest-Shamir-Adleman) Algorithm:

RSA is the most widely used public-key algorithm, based on the difficulty of **factoring large prime numbers**.

**Key Generation:**
1. Choose two large prime numbers `p` and `q`.
2. Compute `n = p x q`.
3. Compute Euler's totient: `phi(n) = (p-1)(q-1)`.
4. Choose `e` such that `1 < e < phi(n)` and `gcd(e, phi(n)) = 1`.
5. Compute `d` such that `d x e ≡ 1 (mod phi(n))` (modular inverse).
6. **Public key:** `(e, n)`. **Private key:** `(d, n)`.

**Encryption:**
```
C = M^e mod n
```

**Decryption:**
```
M = C^d mod n
```

**Example (small numbers):**
- p=61, q=53 → n=3233
- phi(n)=3120, e=17 → d=2753
- Encrypt M=65: C = 65^17 mod 3233 = 2790
- Decrypt C=2790: M = 2790^2753 mod 3233 = 65 (verified)

**Security:** Breaking RSA requires factoring `n = p x q`. With 2048-bit keys, this is computationally infeasible.

#### Uses of RSA:
- **HTTPS** (TLS/SSL) — secures key exchange.
- **Digital Signatures** — authenticate sender.
- **Email encryption** (PGP, S/MIME).
- **SSH** — secure remote access.

#### Advantages of Asymmetric Key:
- No key distribution problem (public key can be shared openly).
- Supports **digital signatures** and **non-repudiation**.

#### Disadvantages:
- Much **slower** than symmetric encryption (100-1000x slower).
- **Solution:** Use asymmetric encryption to securely exchange a symmetric session key (hybrid approach — used in TLS/HTTPS).

---

### 🟢 Q37. Write a short note on World Wide Web (WWW).

#### What is the World Wide Web?
The **World Wide Web (WWW)** is an information system built on top of the Internet that allows users to access and share **documents, images, videos, and other resources** via web browsers.

Invented by **Tim Berners-Lee** at CERN in 1989.

**Web vs Internet:** The Internet is the underlying network infrastructure; the Web is a service running on it.

#### Key Components:

**1. HTML (HyperText Markup Language):**
- The language used to create web pages.
- Defines structure using tags: `<html>`, `<body>`, `<h1>`, `<a>`, `<img>`, etc.

**2. URL (Uniform Resource Locator):**
- Address that identifies every resource on the Web.
- Format: `scheme://host:port/path?query#fragment`.

**3. HTTP/HTTPS (HyperText Transfer Protocol):**
- Application-layer protocol for fetching web resources.
- **Request-Response** model: Client sends request; server sends response.
- **HTTP Methods:** GET (retrieve), POST (submit), PUT (update), DELETE (remove).
- **HTTPS** adds TLS encryption for security.

**4. Web Browsers:** Software that fetches, renders, and displays web pages.
Examples: Chrome, Firefox, Edge, Safari.

**5. Web Servers:** Servers that host web content and respond to HTTP requests.
Examples: Apache, Nginx, IIS.

#### How the Web Works:
```
1. User types URL in browser
2. Browser performs DNS lookup (URL -> IP address)
3. Browser establishes TCP connection (port 80 or 443)
4. Browser sends HTTP GET request
5. Server processes request, returns HTTP response (HTML)
6. Browser renders HTML, fetches linked resources (CSS, JS, images)
7. Page displayed to user
```

#### Evolution of the Web:

| Era | Name | Characteristics |
|-----|------|----------------|
| Web 1.0 | Static Web | Read-only, static HTML pages |
| Web 2.0 | Social Web | Dynamic, user-generated content, AJAX |
| Web 3.0 | Semantic/Decentralized Web | AI, blockchain, decentralized apps |

---

# 🎯 Quick Revision: All Short Questions at a Glance

| Q# | Question | Answer Summary | Unit |
|----|---------|---------------|------|
| Q1 | What is a protocol? | Rules for communication: syntax, semantics, timing | I |
| Q2 | Applications of networks | Business, email, web, entertainment, education | I |
| Q3 | Un-guided media | Radio, microwave, infrared, visible light/laser | I |
| Q9 | Functions of DLL | Framing, addressing, error control, flow control, access control | II |
| Q10 | Purpose of MAC sublayer | Control access to shared medium, prevent collisions | II |
| Q11 | Channel allocation problem | How to share one channel fairly among multiple users | II |
| Q16 | What are datagrams? | Self-contained packets routed independently; no connection | III |
| Q17 | Design issues of Network Layer | Routing, addressing, fragmentation, congestion, QoS | III |
| Q18 | IPv4 vs IPv6 | 32-bit vs 128-bit; NAT vs auto-config; optional vs built-in IPSec | III |
| Q24 | SAP in transport layer | Port number identifying a process/service on a host | IV |
| Q25 | Define socket | IP address + Port number = unique communication endpoint | IV |
| Q26 | What is buffering? | Temporary memory storage to handle speed mismatch | IV |
| Q31 | URI and URL | URI identifies resources; URL provides location + access method | V |
| Q32 | Define encryption | Transform plaintext to ciphertext using a key algorithm | V |

---

# 📌 Master Cheat Sheet

| Topic | Key Facts |
|-------|-----------|
| OSI Model | 7 layers: Physical, DLL, Network, Transport, Session, Presentation, Application |
| TCP/IP Model | 4 layers: Network Access, Internet, Transport, Application |
| Ethernet (IEEE 802.3) | CSMA/CD, 48-bit MAC, min frame 64 bytes, max payload 1500 bytes |
| IPv4 Classes | A(0-127, /8), B(128-191, /16), C(192-223, /24), D(224-239, multicast) |
| TCP 3-Way Handshake | SYN -> SYN-ACK -> ACK |
| TCP vs UDP | TCP: reliable, ordered, flow control; UDP: fast, connectionless, 8-byte header |
| AES | 128-bit block, 128/192/256-bit key, 10/12/14 rounds, current standard |
| DES | 64-bit block, 56-bit key, 16 rounds, BROKEN |
| RSA | Public/private key pair, based on prime factorization difficulty |
| DNS | Translates domain -> IP; hierarchical: Root -> TLD -> Authoritative |
| POP3 | Port 110, downloads email from server, 3 phases: Auth/Transaction/Update |
| SMTP | Port 25, sends email between mail servers |
| URL format | scheme://host:port/path?query#fragment |
| Leaky Bucket | Constant output rate regardless of input; no bursts allowed |
| Token Bucket | Allows controlled bursts up to b tokens; long-term rate = r |
| Link State / OSPF | Dijkstra's algorithm; each router has complete topology; fast convergence |
| Distance Vector / RIP | Bellman-Ford; share table with neighbors only; count-to-infinity problem |
| Fragmentation | IPv4: at routers and source; IPv6: only at source (Path MTU Discovery) |
| Framing Techniques | Char count, Byte stuffing (PPP), Bit stuffing (HDLC), Coding violations |
| Sliding Window | Go-Back-N (RWS=1, retransmit all) vs Selective Repeat (buffer out-of-order) |

---

*End of CN Exam Prep Guide — All the best, Sannith! 🚀*
