## Task 5: Capture and Analyze Network Traffic Using Wireshark

### Objective
- Capture live network packets and identify basic protocols and traffic types using Wireshark.

### Step-by-Step Solution

1. **Install Wireshark:**
   - Download from the official site and install for your OS.

2. **Start Capturing:**
   - Open Wireshark and select your active network interface (usually highlighted or shows live packets).

3. **Generate Traffic:**
   - Open a web browser and visit any website or use `ping google.com` in Command Prompt/Terminal.

4. **Stop Capture:**
   - Wait about a minute. Click the red square button to stop.

5. **Filter Captured Packets:**
   - Use filters like:
     - `http` (for web traffic)
     - `dns` (for domain lookups)
     - `tcp` or `udp` (for transport-level protocols)

6. **Identify at least 3 Protocols:**
   - For example: **HTTP, DNS, TCP** (add others like ARP, UDP, TLS if present).

7. **Export as .pcap:**
   - File > Export Specified Packets (or Save As) and choose `.pcap` format.

8. **Summary Report Example:**
   ```
   ## Protocols Identified
   1. HTTP - Used for web requests and responses.
   2. DNS - Resolves domain names to IP addresses.
   3. TCP - Transmission protocol ensuring reliable delivery.

   ## Packet Details (examples)
   - HTTP GET request to example.com, showing request and response headers.
   - DNS Query for 'example.com' with corresponding response IP.
   - TCP 3-way handshake (SYN, SYN-ACK, ACK).
   ```

***

### Interview Questions & Answers

**1. What is Wireshark used for?**
- Wireshark is a network protocol analyzer used to capture and analyze packets traversing a network in real time.

**2. What is a packet?**
- A packet is a formatted unit of data carried by a network, consisting of control information and user data.

**3. How to filter packets in Wireshark?**
- Use the display filter bar. Example: `http`, `tcp.port == 80`, `dns`, etc.

**4. What is the difference between TCP and UDP?**
- **TCP** is connection-oriented, reliable, guarantees delivery and order. **UDP** is connectionless, faster, but doesn't guarantee delivery or order.

**5. What is a DNS query packet?**
- It's a packet sent from a client to a DNS server requesting the IP address associated with a domain name.

**6. How can packet capture help in troubleshooting?**
- By analyzing captured packets, one can identify connectivity issues, protocol errors, misconfigurations, and malicious traffic.

**7. What is a protocol?**
- A protocol is a set of rules and standards for communication between network devices.

**8. Can Wireshark decrypt encrypted traffic?**
- Wireshark can decrypt some protocols (e.g., TLS) if you have the encryption keys, but generally, encrypted traffic remains unreadable without keys.

***

### Key Concepts

- **Packet Capture**
- **Protocol Analysis**
- **TCP/IP Stack**
- **Network Troubleshooting**
- **Wireshark Filters**
