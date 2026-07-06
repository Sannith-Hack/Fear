# 📘 ULTIMATE COMPUTER NETWORKS EXAM GUIDE
### Organized: Unit-Wise → Marks-Wise (Short 2-5M → Long 5-7.5M → Long 10-12M)
### Every Single Question from All Previous Year Papers Answered

---

# ═══════════════════════════════════════════
# UNIT-I: INTRODUCTION & PHYSICAL LAYER
# ═══════════════════════════════════════════

## 📌 SHORT ANSWER QUESTIONS (2 Marks)

---

### Q1. Define Computer Network.
**[Asked in: Mid-1 2026 KUCET]**

A **computer network** is an interconnected collection of autonomous computers and devices that can exchange data and share resources (printers, files, internet) using communication links and protocols.

**Example:** A university lab where 50 computers are connected via Ethernet cables and a switch.

---

### Q2. What is a Protocol? List hardware and software components of Computer Networks.
**[Asked in: Mid-1 2026 KUCET, Mid-1 AIML]**

A **protocol** is a set of formal rules governing how data is formatted, transmitted, received, and acknowledged between devices.

**Hardware Components:** Routers, Switches, Hubs, Bridges, NIC, Cables, Modems, Access Points
**Software Components:** Network OS, Protocol Stacks (TCP/IP), Firewalls, Network Applications

---

### Q3. Define LAN, WAN, MAN.
**[Asked in: Mid-1 2026 KUCET]**

| Type | Coverage | Speed | Example |
|------|----------|-------|---------|
| **LAN** | Small area (room, campus) | Very High (100 Mbps-10 Gbps) | Office network |
| **MAN** | City-wide | Moderate | Cable TV network |
| **WAN** | Country/Global | Lower | The Internet |

---

### Q4. List different un-guided (wireless) transmission media.
**[Asked in: Semester 5038/4, Semester 5038/5, Mid-1 2026 KUCET]**

1. **Radio Waves** — Omni-directional, penetrates walls (Wi-Fi, AM/FM radio)
2. **Microwaves** — Uni-directional, line-of-sight (satellite links, cellular)
3. **Infrared** — Short-range, blocked by walls (TV remotes)
4. **Satellite Communication** — Uses GEO/MEO/LEO satellites

---

### Q5. What is TCP & UDP?
**[Asked in: Mid-1 2026 KUCET]**

| Feature | TCP | UDP |
|---------|-----|-----|
| **Connection** | Connection-oriented (handshake) | Connectionless |
| **Reliability** | Reliable (guaranteed delivery) | Unreliable (best-effort) |
| **Speed** | Slower | Faster |
| **Example** | HTTP, SMTP, FTP | DNS, Streaming, VoIP |

---

### Q6. Types of communication satellites?
**[Asked in: Mid-1 AIML]**

| Type | Altitude | Use Case |
|------|----------|----------|
| **GEO** (Geostationary) | ~35,786 km | TV broadcasting, Weather |
| **MEO** (Medium Earth Orbit) | 5,000-15,000 km | GPS navigation |
| **LEO** (Low Earth Orbit) | 500-1,500 km | Starlink Internet, Iridium |

---

### Q7. How does the Channel Allocation Problem occur?
**[Asked in: Semester 5038/4, Mid-1 AIML]**

When multiple stations share a single broadcast channel, their simultaneous transmissions cause **collisions** (signals corrupt each other). The challenge is deciding *which station transmits when*.

- **Static Allocation** (FDM, TDM) — Fixed portions, wastes bandwidth
- **Dynamic Allocation** — On-demand (ALOHA, CSMA)

---

## 📌 MEDIUM ANSWER QUESTIONS (5-7.5 Marks)

---

### Q8. List out hardware components of a network.
**[Asked in: Mid-1 2026 KUCET — 7.5 Marks]**

1. **NIC (Network Interface Card):** Connects computer to network, has unique MAC address
2. **Hub:** Broadcasts data to all ports (Layer 1, no intelligence)
3. **Switch:** Forwards data to specific port using MAC addresses (Layer 2)
4. **Router:** Connects different networks, routes packets using IP addresses (Layer 3)
5. **Bridge:** Connects two LANs, filters traffic by MAC address
6. **Gateway:** Connects networks with different protocols, acts as translator
7. **Modem:** Converts digital↔analog signals for telephone line transmission
8. **Repeater:** Amplifies/regenerates signals to extend range
9. **Access Point:** Allows wireless devices to connect to wired networks
10. **Transmission Media:** Cables (twisted pair, coaxial, fiber optic)

---

### Q9. Briefly Explain about Packet Switching.
**[Asked in: Mid-1 2026 KUCET — 7.5 Marks]**

**Packet switching** breaks messages into smaller **packets**, each routed independently through the network.

**Working:**
1. Sender breaks data into packets with headers (source/dest address, sequence number)
2. Each packet routed independently — may take different paths
3. At each router: store-and-forward (inspect header, forward toward destination)
4. Receiver reassembles packets in correct order

**Types:**
- **Datagram:** Each packet independent, no pre-established path (IP/Internet)
- **Virtual Circuit:** Logical path established first, all packets follow it (ATM)

```
Sender ──[Pkt1]──→ Router A ──→ Router C ──→ Receiver
       ──[Pkt2]──→ Router B ──→ Router D ──→ Receiver
  (Each packet may take a different path!)
```

**Advantages:** Efficient bandwidth use, fault-tolerant
**Disadvantages:** Variable delay, packets may arrive out of order

---

## 📌 LONG ANSWER QUESTIONS (7.5 / 10 / 12 Marks)

---

### Q10. Briefly Explain the OSI Model with a neat diagram.
**[Asked in: Mid-1 2026 KUCET — 7.5 Marks]**

The **OSI (Open Systems Interconnection)** model is a 7-layer framework by ISO for standardizing network communication.

```
┌─────────────────────────────────────────┐
│  Layer 7: APPLICATION LAYER             │  ← User interaction (HTTP, FTP, SMTP)
├─────────────────────────────────────────┤
│  Layer 6: PRESENTATION LAYER            │  ← Data format, Encryption, Compression
├─────────────────────────────────────────┤
│  Layer 5: SESSION LAYER                 │  ← Session management, Authentication
├─────────────────────────────────────────┤
│  Layer 4: TRANSPORT LAYER               │  ← End-to-end delivery (TCP, UDP)
├─────────────────────────────────────────┤
│  Layer 3: NETWORK LAYER                 │  ← Routing, IP addressing
├─────────────────────────────────────────┤
│  Layer 2: DATA LINK LAYER               │  ← Framing, MAC addressing, Error detection
├─────────────────────────────────────────┤
│  Layer 1: PHYSICAL LAYER                │  ← Bits on the wire (cables, signals)
└─────────────────────────────────────────┘
```

**Layer-by-Layer Explanation:**

1. **Physical Layer (L1):** Transmits raw bits over physical medium. Defines cables, connectors, voltages. Devices: Hubs, Repeaters.
2. **Data Link Layer (L2):** Organizes bits into frames. Handles MAC addressing, error detection (CRC). Sub-layers: LLC, MAC. Devices: Switches, Bridges.
3. **Network Layer (L3):** Routes packets across networks using IP addresses. Protocols: IP, ICMP, ARP. Devices: Routers.
4. **Transport Layer (L4):** End-to-end reliable delivery, segmentation, flow/error control. Protocols: TCP, UDP. Uses port numbers.
5. **Session Layer (L5):** Establishes/manages/terminates sessions. Handles synchronization and checkpointing.
6. **Presentation Layer (L6):** Data format translation, encryption/decryption, compression (JPEG, ASCII).
7. **Application Layer (L7):** Network services to user applications. Protocols: HTTP, FTP, SMTP, DNS.

**Mnemonic (Bottom→Top):** "**P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way"

---

### Q11. Discuss TCP/IP reference model with a neat diagram. Compare OSI and TCP/IP.
**[Asked in: Semester 5038/4, Semester 5038/5, Mid-1 2026 KUCET — 7.5/12 Marks]**

```
┌──────────────────────────────────────────────────────────────────┐
│                TCP/IP MODEL              OSI MODEL               │
├──────────────────────────────────────────────────────────────────┤
│  ┌────────────────────┐         ┌────────────────────────┐      │
│  │   APPLICATION      │  ◄───►  │ Application            │      │
│  │  (HTTP,FTP,SMTP,   │         │ Presentation           │      │
│  │   DNS)             │         │ Session                │      │
│  ├────────────────────┤         ├────────────────────────┤      │
│  │   TRANSPORT        │  ◄───►  │ Transport              │      │
│  │   (TCP, UDP)       │         │                        │      │
│  ├────────────────────┤         ├────────────────────────┤      │
│  │   INTERNET         │  ◄───►  │ Network                │      │
│  │   (IP, ICMP, ARP)  │         │                        │      │
│  ├────────────────────┤         ├────────────────────────┤      │
│  │   NETWORK ACCESS   │  ◄───►  │ Data Link              │      │
│  │   (Ethernet, WiFi) │         │ Physical               │      │
│  └────────────────────┘         └────────────────────────┘      │
└──────────────────────────────────────────────────────────────────┘
```

**Layers:**
1. **Network Access Layer:** Combines OSI L1+L2. Hardware interfacing, MAC addressing (Ethernet, Wi-Fi)
2. **Internet Layer:** = OSI L3. Logical addressing, routing (IP, ICMP, ARP)
3. **Transport Layer:** = OSI L4. End-to-end communication (TCP=reliable, UDP=fast)
4. **Application Layer:** Combines OSI L5+L6+L7. High-level protocols (HTTP, SMTP, DNS, FTP)

**OSI vs TCP/IP Comparison:**

| Feature | OSI Model | TCP/IP Model |
|---------|-----------|-------------|
| **Layers** | 7 layers | 4 layers |
| **Development** | ISO, theoretical (model first) | US DoD, practical (protocols first) |
| **Session & Presentation** | Separate dedicated layers | Merged into Application layer |
| **Data Link & Physical** | Separate layers | Merged into Network Access |
| **Transport** | Only connection-oriented | Both TCP (connection) and UDP (connectionless) |
| **Network** | Both connection-oriented & connectionless | Only connectionless (IP) |
| **Real-world Usage** | Teaching/reference model | Runs the actual Internet |

---

### Q12. Explain Transmission Media. Give details about Guided Transmission Media.
**[Asked in: Mid-1 2026 KUCET, Mid-1 AIML — 5/7.5 Marks]**

```
              Transmission Media
             /                  \
      Guided (Wired)        Unguided (Wireless)
     /       |      \         /      |       \
Twisted   Coaxial  Fiber   Radio  Micro-   Infrared
 Pair      Cable   Optic   Waves  waves
```

#### 1. Twisted Pair Cable:
- Two insulated copper wires twisted together to reduce crosstalk
- **UTP** (Unshielded): CAT5 (100Mbps), CAT5e (1Gbps), CAT6 (10Gbps)
- **STP** (Shielded): Extra metal shield for noise protection
- **Use:** Telephone lines, LAN (Ethernet). **Cheap, easy to install.** Short range (~100m).

#### 2. Coaxial Cable:
```
  Outer Jacket → Braided Shield → Insulator → Inner Conductor
```
- Better shielding, higher bandwidth than twisted pair
- **Use:** Cable TV, older Ethernet, broadband internet

#### 3. Fiber Optic Cable:
```
  ┌──────────────────────────────────┐
  │  Outer Jacket                    │
  │  ┌──────────────────────────────┐│
  │  │  Cladding                    ││
  │  │  ┌────────────────────────┐  ││
  │  │  │  Core (Light →→→)      │  ││
  │  │  └────────────────────────┘  ││
  │  └──────────────────────────────┘│
  └──────────────────────────────────┘
```
- Transmits data as **light pulses** through glass/plastic fiber
- **Single-mode:** Thin core (9μm), laser, 100+ km
- **Multi-mode:** Larger core (50-62.5μm), LED, up to 2 km
- **Use:** Backbone networks, undersea cables. Extremely high bandwidth (Tbps), immune to EMI.

| Feature | Twisted Pair | Coaxial | Fiber Optic |
|---------|-------------|---------|-------------|
| **Bandwidth** | Low-Medium | Medium | Very High |
| **Distance** | Short (100m) | Medium (500m) | Very Long (100+ km) |
| **EMI Immunity** | Poor | Good | Excellent |
| **Cost** | Cheapest | Moderate | Most Expensive |

---

### Q13. Explain Circuit Switching, Datagram networks & Virtual Circuit networks.
**[Asked in: Semester 5038/4, Semester 5038/5, Mid-1 AIML — 5/12 Marks]**

#### 1. Circuit Switching:
A **dedicated path** is established before data transfer. Bandwidth is reserved for the entire duration.
```
Phase 1: Setup          Phase 2: Data Transfer     Phase 3: Teardown
A ════════ B            A ══DATA══► B              A ──x── B
(path established)      (dedicated path)           (path released)
```
- **Example:** Telephone network (PSTN)
- **Advantage:** Guaranteed bandwidth, no delay, in-order delivery
- **Disadvantage:** Wastes bandwidth during silence, setup delay

#### 2. Datagram Networks (Connectionless Packet Switching):
Each packet routed **independently**. No path setup needed.
```
Sender → [Pkt1]→ Router A → Router C → Receiver
       → [Pkt2]→ Router B → Router D → Receiver
  (Different packets, different paths!)
```
- **Example:** IP/Internet
- **Advantage:** Efficient, no setup delay, fault-tolerant
- **Disadvantage:** Out-of-order arrival, variable delay

#### 3. Virtual Circuit Networks (Connection-Oriented Packet Switching):
A **logical path** is established first. All packets follow the same path in order. Bandwidth is shared.
```
Setup: A → R1 → R3 → R5 → B  (VC ID assigned)
Data:  [Pkt1] → R1 → R3 → R5 → B  (all follow same VC)
       [Pkt2] → R1 → R3 → R5 → B
Teardown: VC released
```
- **Example:** ATM, Frame Relay, MPLS
- **Advantage:** In-order delivery, short VC ID header
- **Disadvantage:** Setup delay, path breaks if router fails

| Feature | Circuit Switching | Datagram | Virtual Circuit |
|---------|------------------|----------|-----------------|
| **Setup** | Physical path | Not needed | Logical path |
| **Dedicated Path** | Yes (physical) | No | Yes (logical) |
| **Bandwidth** | Reserved (may waste) | Shared, efficient | Shared, efficient |
| **Packet Order** | Guaranteed | Not guaranteed | Guaranteed |
| **Fault Tolerance** | Low | High | Low |
| **Example** | PSTN | IP/Internet | ATM |

---

### Q14. Explain GSM Architecture.
**[Asked in: Mid-1 AIML — 5 Marks]**

**GSM (Global System for Mobile Communications)** — standard for mobile cellular networks.

```
┌──────────────────────────────────────────────────────────┐
│  ┌─────────┐    ┌──────────────────┐    ┌─────────────┐  │
│  │ Mobile   │    │ Base Station     │    │ Network     │  │
│  │ Station  │◄──►│ Subsystem (BSS)  │◄──►│ Switching   │  │
│  │ (MS)     │    │  ┌────┐ ┌────┐  │    │ Subsystem   │  │
│  │ Phone +  │    │  │BTS │ │BSC │  │    │ (NSS)       │  │
│  │ SIM Card │    │  └────┘ └────┘  │    │ ┌───┐ ┌───┐ │  │
│  └─────────┘    └──────────────────┘    │ │MSC│ │HLR│ │  │
│                                         │ │VLR│ │AuC│ │  │
│                                         │ └───┘ └───┘ │  │
│                                         └─────────────┘  │
└──────────────────────────────────────────────────────────┘
```

- **MS (Mobile Station):** Phone + SIM card (stores IMSI, authentication key)
- **BSS:** BTS (cell tower — radio signals) + BSC (manages BTSs, handover)
- **NSS:** MSC (call routing), HLR (permanent subscriber data), VLR (temporary/roaming data), AuC (authentication), EIR (equipment identity)

---

# ═══════════════════════════════════════════
# UNIT-II: DATA LINK LAYER & MAC SUBLAYER
# ═══════════════════════════════════════════

## 📌 SHORT ANSWER QUESTIONS (2 Marks)

---

### Q1. What is bit & byte stuffing?
**[Asked in: Mid-1 AIML]**

- **Byte Stuffing:** FLAG byte marks frame boundaries. If FLAG appears in data, insert ESC byte before it.
- **Bit Stuffing:** After five consecutive 1-bits in data, automatically insert a 0-bit.

```
Example (Bit Stuffing):
Original:     01111111 10
After Stuff:  011111[0]1 1[0]10    (0 inserted after five 1s)
Receiver:     01111111 10          (stuffed 0s removed)
```

---

### Q2. What is piggybacking?
**[Asked in: Mid-1 AIML]**

Attaching an ACK onto the next outgoing **data frame** instead of sending a separate ACK frame. Saves bandwidth.

---

### Q3. What are port numbers and their range?
**[Asked in: Mid-1 AIML]**

Port = 16-bit integer (0-65535) identifying a process on a host.
- **0-1023:** Well-known (HTTP=80, HTTPS=443, FTP=21, SMTP=25, DNS=53)
- **1024-49151:** Registered (application-specific)
- **49152-65535:** Dynamic/Private (temporary client connections)

---

## 📌 LONG ANSWER QUESTIONS (5 / 10 / 12 Marks)

---

### Q4. Explain Data Link Layer design issues.
**[Asked in: Mid-1 AIML — 5 Marks]**

1. **Services to Network Layer:** Unacknowledged connectionless, Acknowledged connectionless, Acknowledged connection-oriented
2. **Framing:** Breaking bitstream into discrete frames with identifiable boundaries
3. **Error Control:** Detecting/correcting transmission errors (CRC, Hamming codes, ARQ retransmission)
4. **Flow Control:** Preventing fast sender from overwhelming slow receiver (Stop-and-Wait, Sliding Window)

---

### Q5. Explain different framing techniques employed by the data link layer.
**[Asked in: Semester 5038/4, Semester 5038/5 — 12 Marks]**

#### 1. Character Count:
Header contains total bytes in frame.
```
[5][A][B][C][D]  [4][E][F][G]  [6][H][I][J][K][L]
 ^count=5         ^count=4      ^count=6
```
**Problem:** If count corrupted, synchronization lost forever. Rarely used.

#### 2. Flag Bytes with Byte Stuffing:
FLAG byte marks start/end. If FLAG/ESC appears in data, insert ESC before it.
```
Original:     ... A FLAG B ESC C ...
After Stuff:  FLAG ... A [ESC] FLAG B [ESC] ESC C ... FLAG
Receiver:     ... A FLAG B ESC C ...  (restored)
```

#### 3. Flag Bits with Bit Stuffing:
Flag pattern = `01111110`. After five consecutive 1s in data, insert 0-bit.
```
Original:     ...01111111 10...
After Stuff:  ...011111[0]1 1[0]0...
Frame:        01111110 [stuffed data] 01111110
```
**Used in:** HDLC protocol.

#### 4. Physical Layer Coding Violations:
Use invalid electrical signals (in Manchester encoding) to mark frame boundaries. No stuffing needed.

---

### Q6. Explain Checksum & CRC with Example.
**[Asked in: Mid-1 AIML — 5 Marks]**

#### Checksum:
```
Data words:   1100  1010
Sum:          1100 + 1010 = 10110
Wrap carry:   0110 + 1 = 0111
Checksum:     1000 (1's complement)
Send:         1100, 1010, 1000
Receiver:     1100+1010+1000 = 11110 → 1110+1 = 1111 ✓ (all 1s)
```

#### CRC (Cyclic Redundancy Check):
```
Data: 1101011    Generator: 1001  (degree 3, append 3 zeros)
Augmented: 1101011 000

XOR Division:
  1101011 000 ÷ 1001
  Remainder = 011 ← CRC

Transmitted: 1101011 011
Receiver: 1101011011 ÷ 1001 → Remainder = 000 → No error ✓
```

---

### Q7. Explain HDLC protocol.
**[Asked in: Mid-1 AIML — 5 Marks]**

**HDLC (High-level Data Link Control)** — bit-oriented protocol.

```
┌────────┬──────────┬─────────┬──────────────────┬──────┬────────┐
│  FLAG  │ ADDRESS  │ CONTROL │  DATA (Payload)  │  FCS │  FLAG  │
│01111110│  8 bits  │  8 bits │   Variable       │16 bit│01111110│
└────────┴──────────┴─────────┴──────────────────┴──────┴────────┘
```

- **I-frame:** Carries user data with sequence numbers
- **S-frame:** Flow/error control (RR, RNR, REJ, SREJ)
- **U-frame:** Link management (setup/teardown)
- Uses **bit stuffing** to prevent flag patterns in data

---

### Q8. Explain ALOHA protocol and its types.
**[Asked in: Mid-1 AIML — 5 Marks]**

#### Pure ALOHA:
- Transmit **anytime**. If collision (no ACK), wait random time, retry.
- Vulnerable period = 2T. **Max throughput ≈ 18.4%**

#### Slotted ALOHA:
- Transmit only at **slot boundaries**. Halves vulnerable period.
- **Max throughput ≈ 36.8%** (double Pure ALOHA)

```
Pure:    Station A: ───[Frame]──────────────
         Station B: ────────[Frame]───────  ← COLLISION (overlap)

Slotted: |──Slot 1──|──Slot 2──|──Slot 3──|
         A: [Frame]             [Frame]
         B:          [Frame]                 ← Must wait for slot boundary
```

---

### Q9. What is CSMA/CD? Explain collision free protocols.
**[Asked in: Mid-II 2025 CSE, Mid-II 2026 CSM, Mid-1 AIML — 5/10 Marks]**

#### CSMA/CD (Carrier Sense Multiple Access with Collision Detection):
Used in **wired Ethernet** (IEEE 802.3).

1. **Listen** before transmitting (Carrier Sense)
2. If idle → transmit while **continuing to listen**
3. If collision detected (voltage spike) → **STOP** → send **JAM signal** → wait **random backoff** → retry

**Binary Exponential Backoff:** After i-th collision, wait random(0 to 2^i - 1) slot times.

#### Collision-Free Protocols:

**1. Bit-Map Protocol:**
```
Contention:  [1][0][1][0][1]   ← Stations 0, 2, 4 reserve slots
Data Phase:  [Stn0 data][Stn2 data][Stn4 data]  ← No collisions!
```

**2. Binary Countdown:**
- Stations broadcast binary addresses simultaneously, bit by bit
- Higher address wins → transmits
- Very efficient, but biased toward higher-numbered stations

---

### Q10. Write about IEEE Ethernet protocol.
**[Asked in: Semester 5038/4, Semester 5038/5, Mid-II 2025 CSE, Mid-II 2026 CSM — 10/12 Marks]**

**Ethernet Frame Format:**
```
┌──────────┬───────────┬───────────┬──────┬──────────┬──────────┬─────┐
│ Preamble │ Dest MAC  │ Src MAC   │ Type │   Data   │ Padding  │ CRC │
│ 8 bytes  │ 6 bytes   │ 6 bytes   │2 byte│46-1500 B │(if needed)│4 B  │
└──────────┴───────────┴───────────┴──────┴──────────┴──────────┴─────┘
```

**IEEE 802.3 Standards:**

| Standard | Speed | Medium |
|----------|-------|--------|
| 802.3 | 10 Mbps | Coaxial/Twisted Pair |
| 802.3u (Fast Ethernet) | 100 Mbps | CAT5 |
| 802.3ab (Gigabit) | 1 Gbps | CAT5e/6 |
| 802.3z (Gigabit) | 1 Gbps | Fiber Optic |
| 802.3ae (10G) | 10 Gbps | Fiber Optic |

**Key Features:** Star topology, MAC addresses (48-bit), CSMA/CD, modern switched Ethernet is full-duplex (no collisions).

---

### Q11. Explain Bluetooth Technology.
**[Asked in: Mid-II 2025 CSE, Mid-II 2026 CSM — 10 Marks]**

**Bluetooth** (IEEE 802.15.1) — short-range wireless PAN. Operates at **2.4 GHz ISM band**, uses **Frequency-Hopping Spread Spectrum (FHSS)** — 79 channels, 1600 hops/sec.

**Architecture:**
```
     PICONET                    SCATTERNET
  ┌─────────────┐           Piconet 1  ←→  Piconet 2
  │   [S1]      │           (interconnected via
  │    ↑        │            a bridge device that
  │  [MASTER]   │            is slave in one and
  │  / | \      │            master in other)
  │[S2][S3][S4] │
  └─────────────┘
```

- **Piconet:** 1 Master + up to 7 active Slaves
- **Scatternet:** Multiple interconnected piconets

| Version | Speed | Range |
|---------|-------|-------|
| 1.0 | 721 Kbps | 10m |
| 2.0+EDR | 3 Mbps | 10m |
| 4.0 (BLE) | 1 Mbps | 50m |
| 5.0 | 2 Mbps | 300m |

---

### Q12. Explain Sliding Window Protocol (Flow control over noisy channels).
**[Covered in Semester syllabus — 10/12 Marks]**

#### 1. Stop-and-Wait ARQ:
Send 1 frame → wait for ACK → send next. If timeout → retransmit. **Very inefficient.**

#### 2. Go-Back-N ARQ:
Send up to N frames without waiting. Receiver accepts **only in-order**. If frame lost → retransmit that frame + **ALL subsequent frames**.
```
Sender:   →[F0]→[F1]→[F2]→[F3]→
Receiver:  ✓F0  ✓F1  ✗F2(lost)  ✗F3(discarded)
Timeout: Retransmit →[F2]→[F3]→  (Go back to F2)
```

#### 3. Selective Repeat ARQ:
Receiver **buffers out-of-order frames**. Only the **specific lost frame** is retransmitted.
```
Sender:   →[F0]→[F1]→[F2]→[F3]→[F4]→
Receiver:  ✓F0  ✓F1  ✗F2(lost)  Buffer F3  Buffer F4
Retransmit ONLY →[F2]→. Receiver delivers F2,F3,F4 in order.
```

| Feature | Stop-and-Wait | Go-Back-N | Selective Repeat |
|---------|--------------|-----------|-----------------|
| Sender Window | 1 | N | N |
| Receiver Window | 1 | 1 | N |
| Retransmission | Single frame | All from lost | Only lost frame |
| Efficiency | Very Low | Moderate | High |

---

# ═══════════════════════════════════════════
# UNIT-III: NETWORK LAYER
# ═══════════════════════════════════════════

## 📌 SHORT ANSWER QUESTIONS (2-5 Marks)

---

### Q1. What are the design issues of Network Layer?
**[Asked in: Mid-II 2025 CSE, Mid-II 2026 CSM — 5 Marks]**

1. **Store-and-Forward Packet Switching:** Routers receive, inspect, and forward packets
2. **Services to Transport Layer:** Connection-oriented (VC) vs connectionless (datagram)?
3. **Routing:** Optimal path selection (static vs dynamic algorithms)
4. **Congestion Control:** Preventing network overload
5. **Quality of Service (QoS):** Guaranteeing bandwidth, delay, jitter
6. **Internetworking:** Connecting heterogeneous networks

---

### Q2. Explain Classes of IP Address?
**[Asked in: Mid-II 2025 CSE, Mid-II 2026 CSM — 5 Marks]**

| Class | Leading Bits | 1st Octet Range | Split | Subnet Mask | Purpose |
|-------|-------------|----------------|-------|-------------|---------|
| **A** | 0 | 1-126 | N.H.H.H | 255.0.0.0 | Large orgs |
| **B** | 10 | 128-191 | N.N.H.H | 255.255.0.0 | Medium orgs |
| **C** | 110 | 192-223 | N.N.N.H | 255.255.255.0 | Small orgs |
| **D** | 1110 | 224-239 | N/A | N/A | Multicast |
| **E** | 1111 | 240-255 | N/A | N/A | Experimental |

*127.x.x.x = loopback (localhost)*

**Examples:** Class A: `10.0.0.1`, Class B: `172.16.5.4`, Class C: `192.168.1.100`

---

### Q3. What are datagrams?
**[Asked in: Semester 5038/4]**

A **datagram** is a self-contained, independent packet with complete addressing info (source/dest IP). Routed independently, may arrive out of order or be lost. The Internet (IP) uses datagrams.

---

### Q4. Define Congestion Factors.
**[Asked in: Mid-II 2025 CSE, Mid-II 2026 CSM — 5 Marks]**

1. Insufficient bandwidth
2. Slow router processors
3. Insufficient buffer space (queue overflow → packet drops)
4. Bursty traffic from multiple sources
5. Aggressive retransmissions making congestion worse

---

### Q5. Explain Network Security (brief).
**[Asked in: Mid-II 2026 CSM — 5 Marks]**

- **Confidentiality:** Only authorized users read data (encryption)
- **Authentication:** Verifying identity of parties
- **Integrity:** Data not altered (hashing, digital signatures)
- **Non-repudiation:** Sender can't deny sending (digital signatures)
- **Availability:** Services accessible to legitimate users (anti-DoS)

---

## 📌 LONG ANSWER QUESTIONS (5 / 10 / 12 Marks)

---

### Q6. What is routing? Explain Distance Vector Routing (DVR) algorithm.
**[Asked in: Mid-II 2025 CSE, Mid-II 2026 CSM — 10 Marks]**

**Routing** = selecting the best path for packets across interconnected networks.

**DVR Principle:** Each router maintains a table with the best known distance to every destination and the next hop neighbor.

**Algorithm (Bellman-Ford):**
1. **Init:** Each router knows cost to direct neighbors only. All others = ∞
2. **Exchange:** Periodically share entire routing table with neighbors
3. **Update:** `New_Cost = Cost_to_Neighbor + Neighbor's_Cost_to_Dest`. If shorter, update route.
4. **Converge:** Repeat until tables stabilize

**Example:**
```
        2        7
   A ─────── B ─────── C
   |                   |
   | 1              1  |
   |                   |
   D ─────────────── E
           3

Router A's table evolution:
Initial:  B=2(via B), D=1(via D), C=∞, E=∞
After exchange with B: C=2+7=9(via B)
After exchange with D: E=1+3=4(via D)
After more iterations: C=min(9, 4+1)=5(via D→E→C)
```

**Count-to-Infinity Problem:**
```
A ──1── B ──1── C    (If B-C link fails:)
B sets C=∞. But A says "I can reach C for 2!"
B thinks: C = 1+2 = 3 via A
A updates: C = 1+3 = 4. B updates: C = 1+4 = 5...
...loops until infinity!
```

**Solutions:** Split Horizon, Poison Reverse, Hold-down timers
**Protocol:** RIP (Routing Information Protocol)

---

### Q7. Explain Link State Routing algorithm.
**[Asked in: Semester 5038/4 — 12 Marks]**

**5 Steps:**
1. **Discover Neighbors:** Using HELLO packets
2. **Measure Link Costs:** Hop count, delay, bandwidth
3. **Build LSP:** Link State Packet with neighbors & costs
4. **Flood LSPs:** Broadcast to ALL routers (not just neighbors)
5. **Compute Shortest Paths:** Every router runs **Dijkstra's Algorithm**

**Dijkstra's Example:**
```
        2        3
   A ─────── B ─────── D
   |         |         |
   | 1       | 4       | 2
   |         |         |
   C ─────── E ─────── F
       5         1

From A:
Step 1: Visit A → B=2, C=1. Closest: C(1)
Step 2: Visit C → E=1+5=6. Closest: B(2)
Step 3: Visit B → D=2+3=5, E=min(6,2+4)=6. Closest: D(5)
Step 4: Visit D → F=5+2=7. Closest: E(6)
Step 5: Visit E → F=min(7,6+1)=7.

Shortest: A→C:1, A→B:2, A→B→D:5, A→C→E:6, A→B→D→F:7
```

**Advantages over DVR:** Fast convergence, no count-to-infinity
**Protocol:** OSPF (Open Shortest Path First)

---

### Q8. Discuss IPv4 address classification and its header.
**[Asked in: Semester 5038/4, 5038/5, Mid-II 2025 CSE, Mid-II 2026 CSM — 10/12 Marks]**

**IPv4 Header (20-60 bytes):**
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version|  IHL  |Type of Service|         Total Length          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Identification        |Flags|    Fragment Offset      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Time to Live |    Protocol   |       Header Checksum         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Source IP Address                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Destination IP Address                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Field Descriptions:**
1. **Version (4 bits):** IP version = 4
2. **IHL (4 bits):** Header length in 32-bit words. Min=5 (20 bytes), Max=15 (60 bytes)
3. **Type of Service (8 bits):** QoS preferences
4. **Total Length (16 bits):** Header + data in bytes. Max=65,535
5. **Identification (16 bits):** Unique ID for fragmentation
6. **Flags (3 bits):** DF (Don't Fragment), MF (More Fragments)
7. **Fragment Offset (13 bits):** Position of fragment in original datagram
8. **TTL (8 bits):** Decremented at each router. TTL=0 → packet discarded (prevents loops)
9. **Protocol (8 bits):** 1=ICMP, 6=TCP, 17=UDP
10. **Header Checksum (16 bits):** Error-checking for header only
11. **Source & Dest IP (32 bits each):** Sender and receiver addresses

---

### Q9. Explain Congestion Control — Leaky Bucket and Token Bucket.
**[Asked in: Mid-II 2025 CSE, Mid-II 2026 CSM — 10 Marks]**

#### 1. Leaky Bucket Algorithm:
```
    Bursty Input
    ↓  ↓↓  ↓ ↓↓↓  ↓
  ┌─────────────────┐
  │  ██████████████  │  ← Bucket (Queue)
  │  ██████████████  │     Overflow → Packets
  │  ██████████████  │     DROPPED if full
  └──────┬──────────┘
         │
         ↓  ↓  ↓  ↓  ↓   ← CONSTANT rate output
      (to network)
```

- Packets enter at bursty rate, leave at **strictly constant rate**
- If bucket full → new packets **dropped**
- **No bursts allowed** — output always constant

#### 2. Token Bucket Algorithm:
```
    Token Generator (constant rate)
         ↓
  ┌─────────────────┐
  │  Token Bucket    │  ← Max capacity = C tokens
  │  ○ ○ ○ ○ ○ ○ ○  │     Overflow → Tokens discarded
  └──────┬──────────┘
         │
    Packet must consume
    a token to be sent
         ↓
  ┌─────────────────┐
  │  Packet Queue    │
  │  [Pkt][Pkt][Pkt] │
  └──────┬──────────┘
         ↓ (to network)
```

- Tokens generated at constant rate, stored up to capacity C
- To send: consume 1 token. Empty bucket → wait
- **Idle periods → tokens accumulate → allows burst of C packets!**

| Feature | Leaky Bucket | Token Bucket |
|---------|-------------|-------------|
| **Output Rate** | Strictly constant | Variable (allows bursts) |
| **Burst Handling** | No bursts | Up to capacity C |
| **Flexibility** | Rigid | Flexible |
| **Idle Periods** | Wasted | Tokens accumulate |

---

# ═══════════════════════════════════════════
# UNIT-IV: TRANSPORT LAYER
# ═══════════════════════════════════════════

## 📌 SHORT ANSWER QUESTIONS (2-5 Marks)

---

### Q1. What is UDP? Mention its features.
**[Asked in: Mid-II CSE VI-Sem — 2 Marks]**

**UDP** = connectionless, unreliable transport protocol. No handshake, no guaranteed delivery, no ordering, no flow/congestion control. Header = 8 bytes. Used for DNS, streaming, VoIP, gaming.

---

### Q2. Define Flow Control.
**[Asked in: Mid-II CSE VI-Sem — 2 Marks]**

Mechanism preventing a fast sender from overwhelming a slow receiver. Receiver advertises **window size** indicating acceptable data amount. TCP uses sliding window.

---

### Q3. What is a Service Access Point (SAP) in transport layer?
**[Asked in: Semester 5038/4 — 2 Marks]**

A SAP is where one layer provides services to the layer above. In Transport Layer, SAP = **port number** (16-bit integer, 0-65535).

---

## 📌 LONG ANSWER QUESTIONS (5 / 10 / 12 Marks)

---

### Q4. Explain services provided by Transport Layer. Discuss elements of Transport Protocols.
**[Asked in: Semester 5038/4, 5038/5, Mid-II CSE VI-Sem — 10/12 Marks]**

**Services:**
1. **Process-to-Process Delivery:** Uses port numbers to deliver to correct application
2. **Segmentation & Reassembly:** Break large messages into segments, reassemble at receiver
3. **Connection Control:** Connectionless (UDP) or Connection-oriented (TCP)
4. **Flow Control:** Prevent sender from overwhelming receiver (sliding window)
5. **Error Control:** Detect lost/corrupted/duplicate segments (checksum, ACK, retransmission)
6. **Congestion Control:** Reduce sending rate when network is congested
7. **Multiplexing/Demultiplexing:** Combine multiple app streams (mux) and separate at destination (demux)

**Elements of Transport Protocols:**
1. **Addressing:** TSAPs (port numbers) identify applications
2. **Connection Establishment:** 3-way handshake, handle duplicate old packets
3. **Connection Release:** Asymmetric (instant close, data loss) vs Symmetric (half-close, TCP uses this)
4. **Flow Control & Buffering:** Managing transmission rate and buffers
5. **Multiplexing:** Multiple transport connections over one network connection
6. **Crash Recovery:** Handling host/router crashes during connection

---

### Q5. Explain TCP connection establishment and termination using neat diagrams.
**[Asked in: Semester 5038/4, 5038/5, Mid-II CSE VI-Sem — 10/12 Marks]**

#### TCP Connection Establishment — 3-Way Handshake:

```
    CLIENT                                    SERVER
      |  State: CLOSED                        |  State: LISTEN
      |                                       |
      |───── SYN (seq=x) ───────────────────►|
      |  State: SYN-SENT                      |
      |                                       |
      |◄──── SYN+ACK (seq=y, ack=x+1) ──────|
      |                               State: SYN-RCVD
      |                                       |
      |───── ACK (seq=x+1, ack=y+1) ────────►|
      |  State: ESTABLISHED                   |  State: ESTABLISHED
      |                                       |
      |◄═══════ DATA TRANSFER ═══════════════►|
```

1. **SYN:** Client sends SYN with Initial Sequence Number x → SYN-SENT
2. **SYN-ACK:** Server acknowledges (ack=x+1) + own SYN (seq=y) → SYN-RCVD
3. **ACK:** Client acknowledges server's SYN (ack=y+1) → ESTABLISHED

#### TCP Connection Termination — 4-Way Handshake:

```
    CLIENT                                    SERVER
      |  State: ESTABLISHED                   |  State: ESTABLISHED
      |                                       |
      |───── FIN (seq=u) ───────────────────►|
      |  State: FIN-WAIT-1                    |
      |                                       |
      |◄──── ACK (ack=u+1) ─────────────────|
      |  State: FIN-WAIT-2            State: CLOSE-WAIT
      |                                       |
      |    (Server can still send data)       |
      |◄════ remaining data ═════════════════|
      |                                       |
      |◄──── FIN (seq=v) ───────────────────|
      |                               State: LAST-ACK
      |                                       |
      |───── ACK (ack=v+1) ────────────────►|
      |  State: TIME-WAIT                     |  State: CLOSED
      |  (waits 2×MSL)                        |
      |  State: CLOSED                        |
```

1. **FIN:** Client sends FIN → FIN-WAIT-1
2. **ACK:** Server acknowledges → Client FIN-WAIT-2, Server CLOSE-WAIT
3. **FIN:** Server sends its FIN → LAST-ACK
4. **ACK:** Client acknowledges → TIME-WAIT (waits 2×MSL) → CLOSED

---

### Q6. Explain TCP Header format and Congestion control methods.
**[Asked in: Mid-1 AIML — 5+5 Marks]**

**TCP Header (20 bytes minimum):**
```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Source Port           |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence Number                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Acknowledgment Number                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Offset |Rsrvd|U|A|P|R|S|F|            Window Size             |
|       |     |R|C|S|S|Y|I|                                     |
|       |     |G|K|H|T|N|N|                                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |         Urgent Pointer        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Fields:** Source/Dest Port (16b each), Seq Number (32b), ACK Number (32b), Data Offset (4b), Flags: URG, ACK, PSH, RST, SYN, FIN (6 bits), Window Size (16b), Checksum (16b), Urgent Pointer (16b).

**TCP Congestion Control:**
1. **Slow Start:** cwnd=1 MSS, doubles each RTT (exponential growth) until ssthresh
2. **Congestion Avoidance:** cwnd grows by 1 MSS per RTT (linear, additive increase)
3. **On Timeout:** ssthresh=cwnd/2, cwnd=1 MSS, restart Slow Start
4. **Fast Retransmit:** 3 duplicate ACKs → retransmit immediately (no timeout wait)
5. **Fast Recovery:** After Fast Retransmit: ssthresh=cwnd/2, cwnd=ssthresh+3, skip Slow Start

```
cwnd
 |            ssthresh
 |         ....../...............
 |        /     |  Linear growth
 |       /      |  (Congestion Avoidance)
 |      /       |
 |     /        |              Timeout!
 |    /         |              cwnd = 1
 |   / Slow     |              ssthresh = cwnd/2
 |  /  Start    |
 | / (Exponential)
 |/_____________|________________
                              time
```

---

### Q7. Write about UDP and differences between TCP and UDP.
**[Asked in: Multiple papers — 5/10 Marks]**

**UDP Header (8 bytes):**
```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Source Port           |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|            Length             |           Checksum            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**TCP vs UDP:**

| Feature | TCP | UDP |
|---------|-----|-----|
| **Connection** | Connection-oriented (handshake) | Connectionless |
| **Reliability** | Reliable (ACKs, retransmission) | Unreliable (best effort) |
| **Ordering** | In-order delivery | No ordering |
| **Header Size** | 20-60 bytes | 8 bytes |
| **Flow/Congestion Control** | Yes | No |
| **Speed** | Slower | Faster |
| **Broadcast/Multicast** | Not supported | Supported |
| **Use Cases** | HTTP, FTP, SMTP, SSH | DNS, VoIP, Streaming, Gaming |

---

# ═══════════════════════════════════════════
# UNIT-V: APPLICATION LAYER & NETWORK SECURITY
# ═══════════════════════════════════════════

## 📌 SHORT ANSWER QUESTIONS (2-5 Marks)

---

### Q1. Define: a. Email b. WWW c. URL
**[Asked in: Mid-II 2025 CSE, Mid-II 2026 CSM — 5 Marks]**

- **Email:** Digital message exchange using SMTP (send), POP3/IMAP (receive). Example: `sannith@gmail.com`
- **WWW:** System of interlinked hypertext documents accessed via browsers using HTTP/HTTPS
- **URL:** `protocol://hostname:port/path`. Example: `https://www.google.com:443/search?q=networks`

---

### Q2. What are URI and URL?
**[Asked in: Semester 5038/4 — 2 Marks]**

- **URI:** Generic string identifying a resource (superset)
- **URL:** Specific URI with protocol + location. Every URL is a URI, not vice versa.

---

### Q3. What is DNS? State its purpose.
**[Asked in: Mid-II CSE VI-Sem — 2 Marks]**

**DNS** translates domain names (www.google.com) to IP addresses (142.250.183.4). Lets users use memorable names instead of numbers.

---

### Q4. Expand SMTP, POP3, IMAP.
**[Asked in: Mid-II CSE VI-Sem — 2 Marks]**

- **SMTP:** Simple Mail Transfer Protocol (Port 25) — sending emails
- **POP3:** Post Office Protocol v3 (Port 110) — receive (download & delete)
- **IMAP:** Internet Message Access Protocol (Port 143) — receive (sync with server)

---

### Q5. Difference between POP & IMAP.
**[Asked in: Mid-II 2026 CSM — 5 Marks]**

| Feature | POP3 | IMAP |
|---------|------|------|
| **Storage** | Downloads & deletes from server | Keeps on server |
| **Multi-device** | Not suitable (one device) | Excellent (all devices sync) |
| **Offline** | Yes (downloaded locally) | Limited |
| **Folder Mgmt** | Limited | Full server-side folders |

---

### Q6. Differentiate Symmetric Key and Public Key Cryptography.
**[Asked in: Mid-II CSE VI-Sem, Mid-II 2026 CSM — 2/5 Marks]**

| Feature | Symmetric Key | Public Key (Asymmetric) |
|---------|--------------|------------------------|
| **Keys** | Same key for encrypt & decrypt | Public key (encrypt) + Private key (decrypt) |
| **Speed** | Very fast | Slow |
| **Key Distribution** | Difficult (must share secret) | Easy (public key is open) |
| **Examples** | DES, AES, 3DES | RSA, Diffie-Hellman, ECC |
| **Use Case** | Bulk data encryption | Key exchange, digital signatures |

---

## 📌 LONG ANSWER QUESTIONS (10 / 12 Marks)

---

### Q7. Explain the architecture and working of DNS with a neat diagram.
**[Asked in: Mid-II CSE VI-Sem — 10 Marks]**

**DNS Hierarchy:**
```
                     ┌──────────┐
                     │   ROOT   │
                     │ SERVERS  │
                     └────┬─────┘
           ┌──────────────┼──────────────┐
           ↓              ↓              ↓
      ┌────────┐    ┌────────┐    ┌────────┐
      │  .com  │    │  .org  │    │  .in   │  ← TLD Servers
      └───┬────┘    └───┬────┘    └───┬────┘
          ↓             ↓             ↓
    ┌──────────┐  ┌──────────┐  ┌──────────┐
    │google.com│  │wiki.org  │  │ ku.ac.in │  ← Authoritative
    └──────────┘  └──────────┘  └──────────┘
```

**Resolution Process for `www.example.com`:**
```
Browser → Local DNS Resolver → Root Server → .com TLD → example.com Auth Server
         ←  IP: 93.184.216.34  ←             ←            ←
```

1. OS checks local cache. Miss → query **Local DNS Resolver**
2. Resolver asks **Root Server** → gets .com TLD address
3. Resolver asks **.com TLD** → gets example.com Authoritative address
4. Resolver asks **Authoritative Server** → gets IP address
5. Caches result & returns to browser

**DNS Record Types:** A (IPv4), AAAA (IPv6), MX (mail server), CNAME (alias), NS (nameserver)

---

### Q8. Describe Electronic Mail architecture. Explain SMTP, POP3, IMAP.
**[Asked in: Mid-II CSE VI-Sem, Mid-II 2025 CSE, Mid-II 2026 CSM — 10 Marks]**

**Architecture:**
```
  SENDER                                              RECEIVER
┌──────────┐     ┌──────────┐        ┌──────────┐     ┌──────────┐
│  User    │     │ Sender's │        │Receiver's│     │  User    │
│  Agent   │─SMTP─►  Mail   │──SMTP──►  Mail    │◄─POP3/─  Agent │
│ (Outlook)│     │  Server  │        │  Server  │ IMAP │ (Gmail) │
└──────────┘     └──────────┘        └──────────┘     └──────────┘
```

**SMTP (Port 25):** Push protocol for sending email.
```
Client: HELO sender.com
Server: 250 Hello
Client: MAIL FROM:<alice@sender.com>
Client: RCPT TO:<bob@receiver.com>
Client: DATA
Client: Subject: Hello
        Message body here.
        .
Client: QUIT
```

**MIME:** Extends SMTP for non-ASCII text, attachments (images, audio, video). Adds Content-Type headers.

**POP3 (Port 110):** Downloads email, typically deletes from server.
- **Authorization:** USER/PASS commands
- **Transaction:** STAT, LIST, RETR n, DELE n
- **Update:** QUIT → deleted messages removed

**IMAP (Port 143):** Syncs email across devices, keeps on server. Supports folders, partial fetch, flags (read/unread).

---

### Q9. Explain POP3 protocol in detail.
**[Asked in: Semester 5038/4, 5038/5 — 12 Marks]**

**Three Phases:**

**Phase 1 — Authorization:**
```
Client: USER alice
Server: +OK
Client: PASS secret123
Server: +OK alice's maildrop has 3 messages
```

**Phase 2 — Transaction:**
```
Client: STAT          → +OK 3 4500
Client: LIST          → 1 1500, 2 2000, 3 1000
Client: RETR 1        → (message 1 content)
Client: DELE 1        → +OK message 1 deleted
Client: TOP 2 5       → (header + first 5 lines of msg 2)
```

**Phase 3 — Update:**
```
Client: QUIT
Server: +OK (1 message deleted, connection closed)
```

**Commands:** STAT, LIST, RETR n, DELE n, NOOP, RSET, TOP n k, QUIT

---

### Q10. Explain SMTP & MIME Protocol.
**[Asked in: Mid-II 2025 CSE, Mid-II 2026 CSM — 10 Marks]**

*(See Q8 above for complete SMTP and MIME details)*

---

### Q11. Write a brief note on Symmetric Key Algorithms.
**[Asked in: Semester 5038/4, 5038/5 — 12 Marks]**

```
Plaintext ──► [Encrypt with Key K] ──► Ciphertext ──► [Decrypt with Key K] ──► Plaintext
                 Sender                                    Receiver
              (SAME key K used for both)
```

**Major Algorithms:**

**1. DES:** 64-bit blocks, 56-bit key, 16 rounds Feistel cipher. Weak (brute-forceable).
**2. 3DES:** DES applied 3 times. Effective key: 112/168 bits. Encrypt→Decrypt→Encrypt.
**3. AES:** 128-bit blocks, 128/192/256-bit keys. 10/12/14 rounds. Current standard, very fast & secure.
**4. RC4:** Stream cipher, variable key (40-2048 bits). Fast but deprecated due to vulnerabilities.

**Advantages:** Very fast, simple implementation
**Disadvantages:** Key distribution problem, n users need n(n-1)/2 keys

---

### Q12. What is cryptography? Explain symmetric and public key algorithms.
**[Asked in: Mid-II 2026 CSM — 10 Marks]**

**Cryptography** = science of securing communication by converting plaintext → ciphertext.

#### Symmetric Key: *(See Q11 above)*

#### Public Key (Asymmetric):

**RSA Algorithm:**
1. Choose primes p, q. Compute n = p×q, φ(n) = (p-1)(q-1)
2. Choose e: gcd(e, φ(n))=1
3. Compute d: d×e ≡ 1 (mod φ(n))
4. **Public Key = (n, e), Private Key = (n, d)**

```
Encrypt: C = M^e mod n
Decrypt: M = C^d mod n

Example: p=3, q=11 → n=33, φ(n)=20, e=3, d=7
Encrypt M=7:  C = 7^3 mod 33 = 343 mod 33 = 13
Decrypt C=13: M = 13^7 mod 33 = 7 ✓
```

**Digital Signatures:**
- Sender encrypts hash with **own Private Key**
- Receiver decrypts with Sender's **Public Key**
- Proves: **Authentication** + **Integrity** + **Non-repudiation**

---

# ═══════════════════════════════════════════
# 📊 QUESTION FREQUENCY ANALYSIS (CHEAT SHEET)
# ═══════════════════════════════════════════

| # | Topic | Times Asked | Priority |
|---|-------|------------|----------|
| 1 | TCP/IP Model & OSI comparison | 4 | 🔴 VERY HIGH |
| 2 | IPv4 Classes & Header | 4 | 🔴 VERY HIGH |
| 3 | TCP Connection (3-way/4-way handshake) | 3 | 🔴 VERY HIGH |
| 4 | Routing (DVR algorithm) | 3 | 🔴 VERY HIGH |
| 5 | SMTP, POP3, IMAP (Email) | 4 | 🔴 VERY HIGH |
| 6 | Leaky Bucket & Token Bucket | 3 | 🔴 VERY HIGH |
| 7 | CSMA/CD & Collision-Free Protocols | 3 | 🔴 VERY HIGH |
| 8 | Ethernet (IEEE 802.3) | 3 | 🟠 HIGH |
| 9 | Bluetooth Technology | 2 | 🟠 HIGH |
| 10 | Framing Techniques | 2 | 🟠 HIGH |
| 11 | DNS Architecture | 2 | 🟠 HIGH |
| 12 | Symmetric & Public Key Cryptography | 3 | 🟠 HIGH |
| 13 | Transmission Media (Guided) | 2 | 🟡 MEDIUM |
| 14 | Circuit/Datagram/VC Switching | 2 | 🟡 MEDIUM |
| 15 | Transport Layer Services & Elements | 2 | 🟡 MEDIUM |
| 16 | GSM Architecture | 1 | 🟢 LOW |
| 17 | HDLC Protocol | 1 | 🟢 LOW |

---
**🎯 ALL THE BEST FOR YOUR EXAM, SANNITH! 💪**
