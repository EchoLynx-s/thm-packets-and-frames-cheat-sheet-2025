# TryHackMe: Packets & Frames — 2025 Newcomer Cheat Sheet (EchoLynx)

A fast, practical companion for the **Packets & Frames** room (Pre‑Security → Network Fundamentals). Exact Q&A, step‑by‑step flow, and careful clarifications where people often get tripped up — updated for **2025**.

---

## TL;DR — What you’ll do
- **Task 1:** Packets (L3) vs Frames (L2) + encapsulation.
- **Task 2:** TCP/IP refresher + 3‑way handshake (SYN → SYN/ACK → ACK).
- **Task 3:** Re‑assemble the handshake in the static lab (grab the flag).
- **Task 4:** UDP/IP — stateless, fast, best‑effort.
- **Task 5:** Ports 101 + quick practical (connect to a port to get a flag).
- **Task 6:** Continue to **Extending Your Network**.

---

## Room Q&A (exact answers)
### Task 1 — What are Packets and Frames
- **What is the name for a piece of data when it _does_ have IP addressing information?** → **Packet**
- **What is the name for a piece of data when it _does not_ have IP addressing information?** → **Frame**

### Task 2 — TCP/IP (The Three‑Way Handshake)
- **What is the header in a TCP packet that ensures the integrity of data?** → **checksum**
- **Provide the order of a normal Three‑way handshake (comma‑separated).** → **SYN,SYN/ACK,ACK**

### Task 3 — Practical (Handshake)
- **Flag at the end of the conversation:** → **THM{TCP_CHATTER}**

### Task 4 — UDP/IP
- **What does “UDP” stand for?** → **User Datagram Protocol**
- **What type of connection is “UDP”?** → **stateless**
- **What protocol would you use to transfer a file?** → **TCP**
- **What protocol would you use to have a video call?** → **UDP**

### Task 5 — Ports 101 (Practical)
- **Flag from the challenge:** → **THM{YOU_CONNECTED_TO_A_PORT}**

### Task 6 — Continue Your Learning
- **Join “Extending Your Network”** → **No answer needed**

---

## Step‑by‑step walkthrough
### Task 1 — Packets vs Frames (and why it matters)
- **Layer mapping:**
  - **Frame (L2 — Data Link):** Local‑hop delivery using **MAC** addresses (source/destination MAC). Carries an **EtherType** (e.g., IPv4/IPv6) and a **payload** (often an IP packet), then an **FCS**/**CRC** trailer for link‑level integrity.
  - **Packet (L3 — Network):** End‑to‑end delivery using **IP** addresses (source/destination IP). The IPv4 header includes **Version, IHL, Total Length, ID/Flags/Frag Offset, TTL, Protocol, Header Checksum, Src/Dst IP**.
- **Letter analogy:** **Packet = letter (content)**, **Frame = envelope (local delivery)**. Switches read **MACs** (L2); routers read **IPs** (L3) and build a **new frame** for the next hop.
- **Encapsulation:** App data → (L4) segment/datagram → (L3) **packet** → (L2) **frame** → (L1) bits. On receive, each layer strips its header (**decapsulation**).
- **Efficiency:** Small chunks = less blocking and easier recovery. Your browser rebuilds images from many packets, not one giant blob.

> **Careful note:** You’ll see fields like **TTL** and the **IP header checksum** discussed alongside packets/frames. **TTL is an IP (L3) field.** TCP/UDP also have their **own checksums** at L4 (UDP checksum is mandatory in IPv6 and typically used in IPv4).

---

### Task 2 — TCP/IP refresher + 3‑way handshake
- **TCP/IP model (practical stack):** **Application → Transport → Internet → Network Interface**.
- **TCP (Transport, connection‑oriented):** reliability & ordering via **Sequence**/**Acknowledgement** numbers, **checksum**, and a **flags** field.
  - **Ports:** **Source port** (ephemeral, random free 0–65535) & **Destination port** (well‑known/service port like 80/443/22/21/445/3389).
  - **3‑way handshake:** **SYN → SYN/ACK → ACK** → connection established → **DATA** flows.
  - **Graceful close:** **FIN → ACK → FIN → ACK** (labs may show “FIN/ACK” paired messages; conceptually it’s a four‑step close).
  - **Abrupt reset:** **RST** ends the conversation immediately.
- **Why TCP can be slower:** extra work (retransmits, ordering, windowing) and reserved state on both ends → **reliability over speed**.

---

### Task 3 — Practical (Handshake lab)
Pick the normal sequence to bring the connection **up**:
1) **SYN : Can you hear me Bob?**  
2) **SYN/ACK : Yes, I can hear you!**  
3) **ACK : OK, great**  

Then show normal traffic and a clean **close** (DATA/ACK and FIN/ACK flows). Ignore decoys (ICMP ping, RESET, oddball lines). Capture the flag **THM{TCP_CHATTER}**.

---

### Task 4 — UDP/IP (fast, stateless)
- **UDP:** no handshake, no in‑order guarantee, no retransmit; the app decides pacing. Great for **voice/video** and discovery protocols.
- **Header reality check:** Diagrams often show **TTL**/IPs/ports together; remember **TTL is from IP (L3)**. UDP’s own header is just **Src Port, Dst Port, Length, Checksum** + **data** (carried inside an IP packet).
- **Trade‑off:** speed and simplicity vs. reliability; on poor links you’ll see drops or glitches.

---

### Task 5 — Ports 101 (plus a quick win)
- **Ranges:**
  - **0–1023:** well‑known (HTTP 80, HTTPS 443, SSH 22, FTP 21, SMB 445, RDP 3389)
  - **1024–49151:** registered
  - **49152–65535:** dynamic/ephemeral
- **Non‑standard ports:** Allowed (e.g., web on 8080), but clients must specify `host:port`.
- **Practical:** In the site, connect to **8.8.8.8:1234** → flag **THM{YOU_CONNECTED_TO_A_PORT}**.

---

## Acronyms & terms — plain English (2025)
- **MAC:** Media Access Control address (L2 hardware identifier)
- **FCS/CRC:** Frame Check Sequence / Cyclic Redundancy Check (link‑layer integrity)
- **TTL:** Time To Live (IPv4 hop counter; decremented by routers)
- **SYN/ACK/FIN/RST:** TCP control flags
- **Ephemeral port:** short‑lived source port chosen by the client

---

## 2025 notes & good practice
- **Routers rewrite L2:** Every router hop **strips** the old frame and **builds** a new one (L3 packet persists; L2 frame changes per hop).
- **MTU & fragmentation:** Large packets may fragment (IPv4) or require **Path MTU Discovery**; avoid fragmentation where possible.
- **Security heads‑up:** UDP is spoofable; TCP adds state but is still vulnerable to abuse (SYN floods without protection). Use sane firewall defaults.
