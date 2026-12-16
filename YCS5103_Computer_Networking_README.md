# Computer Networking Laboratory (`YCS 5103`) — Practical Solutions

**JIS University — End Semester Practical Examination (ODD 2026)**  
**Subject:** `YCS 5103`: Computer Networking Laboratory | **Time:** 2 Hrs | **Max. Marks:** 40  
**Instruction:** Attempt Any TWO Questions *(all 6 solutions are provided below; Q.4 and Q.5 can be run directly in Python without Packet Tracer/Wireshark).*

---

## Q.1. Demonstrate Bus, Star, and Hybrid Topology using Packet Tracer

### 1. Star Topology
- **Devices:** `1 × Switch (2960-24TT)`, `4 × PCs (PC0–PC3)`
- **Cabling:** Connect each PC's `FastEthernet0` to the Switch (`Fa0/1`–`Fa0/4`) using **Copper Straight-Through** cables.
- **IP Addressing (`192.168.1.0/24`):**
  - `PC0`: `192.168.1.1` / `255.255.255.0`
  - `PC1`: `192.168.1.2` / `255.255.255.0`
  - `PC2`: `192.168.1.3` / `255.255.255.0`
  - `PC3`: `192.168.1.4` / `255.255.255.0`
- **Verification:** On `PC0` Command Prompt, run `ping 192.168.1.3` -> `Reply from 192.168.1.3: bytes=32 time<1ms TTL=128`.

### 2. Bus Topology
*(Packet Tracer simulates a linear bus by daisy-chaining Hubs/Switches along a shared backbone).*
- **Devices:** `3 × Hubs (Hub-PT)` (or `3 × Coaxial/Repeater/Hub` backbone segments) + `3 × PCs` (`PC0`, `PC1`, `PC2`)
- **Cabling:**
  - Connect `Hub0` ↔ `Hub1` ↔ `Hub2` using **Copper Cross-Over** cables (forming the shared linear bus).
  - Connect `PC0` to `Hub0`, `PC1` to `Hub1`, `PC2` to `Hub2` using **Copper Straight-Through** cables.
- **IP Addressing (`192.168.2.0/24`):** `192.168.2.1`, `192.168.2.2`, `192.168.2.3` (`255.255.255.0`).
- **Verification:** Switch to **Simulation Mode** and send a Simple PDU from `PC0` to `PC2`. Observe that the Hub broadcasts the frame to all ports on the bus, and only `PC2` accepts it while others drop it.

### 3. Hybrid Topology (Star + Bus / Star-of-Stars)
- **Devices:** Combine two Star topologies (`Switch0` with `PC0, PC1` and `Switch1` with `PC2, PC3`) connected via a central backbone (`Hub0` or `Switch2`) or a direct trunk link (`Switch0` ↔ `Switch1` using a **Copper Cross-Over** cable).
- **IP Addressing (`192.168.3.0/24`):** `PC0` (`192.168.3.1`) through `PC3` (`192.168.3.4`), subnet mask `255.255.255.0`.
- **Verification:** Ping across branches (`PC0` -> `ping 192.168.3.4`) and verify 0% packet loss.

---

## Q.2. Configure and Test Static Routing

### Topology & IP Plan
```text
[PC0] --- (Fa0/0) [Router0] (Gi0/0) ====== (Gi0/0) [Router1] (Fa0/0) --- [PC1]
192.168.1.0/24               10.0.0.0/30                 192.168.2.0/24
```
- **PC0:** IP `192.168.1.2`, Mask `255.255.255.0`, Default Gateway `192.168.1.1`
- **Router0:** `Fa0/0` = `192.168.1.1/24`, `Gi0/0` = `10.0.0.1/30`
- **Router1:** `Gi0/0` = `10.0.0.2/30`, `Fa0/0` = `192.168.2.1/24`
- **PC1:** IP `192.168.2.2`, Mask `255.255.255.0`, Default Gateway `192.168.2.1`

### Router0 CLI Configuration
```ios
enable
configure terminal
hostname R1
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/0
 ip address 10.0.0.1 255.255.255.252
 no shutdown
exit
ip route 192.168.2.0 255.255.255.0 10.0.0.2
end
write memory
```

### Router1 CLI Configuration
```ios
enable
configure terminal
hostname R2
interface GigabitEthernet0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit
interface FastEthernet0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
exit
ip route 192.168.1.0 255.255.255.0 10.0.0.1
end
write memory
```

### Testing & Verification
1. On `R1` and `R2`, run `show ip route` — confirm `S   192.168.2.0/24 [1/0] via 10.0.0.2` (on `R1`) and `S   192.168.1.0/24 [1/0] via 10.0.0.1` (on `R2`).
2. On `PC0` Command Prompt, run:
   - `ping 192.168.2.2` -> 4 replies received (after first ARP timeout if any).
   - `tracert 192.168.2.2` -> Hops: `192.168.1.1` -> `10.0.0.2` -> `192.168.2.2`.

---

## Q.3. Configure and Test Dynamic Routing using RIPv2

### Topology & IP Plan
Use the same topology and interface IP addresses as Q.2 (without `ip route` static entries).

### Router0 (R1) CLI Configuration
```ios
enable
configure terminal
hostname R1
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/0
 ip address 10.0.0.1 255.255.255.252
 no shutdown
exit
router rip
 version 2
 no auto-summary
 network 192.168.1.0
 network 10.0.0.0
end
write memory
```

### Router1 (R2) CLI Configuration
```ios
enable
configure terminal
hostname R2
interface GigabitEthernet0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit
interface FastEthernet0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
exit
router rip
 version 2
 no auto-summary
 network 192.168.2.0
 network 10.0.0.0
end
write memory
```

### Testing & Verification
1. Run `show ip route` on `R1` — verify the learned RIP route marked with `R`:
   `R    192.168.2.0/24 [120/1] via 10.0.0.2, 00:00:12, GigabitEthernet0/0`
2. Run `show ip protocols` — verify `Routing Protocol is "rip"`, `Default version control: send version 2, receive version 2`, and `Automatic network summarization is not in effect`.
3. On `PC0`, run `ping 192.168.2.2` -> successful end-to-end connectivity.

---

## Q.4. Demonstrate Client-Server Communication (Python Sockets)

### `server.py`
```python
import socket

HOST = '127.0.0.1'
PORT = 65432

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as server_socket:
    server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server_socket.bind((HOST, PORT))
    server_socket.listen(1)
    print(f"[Server] Listening on {HOST}:{PORT}...")

    conn, addr = server_socket.accept()
    with conn:
        print(f"[Server] Connected by {addr}")
        data = conn.recv(1024).decode('utf-8')
        print(f"[Server] Received from client: {data}")

        reply = f"ACK: Server received '{data}'"
        conn.sendall(reply.encode('utf-8'))
        print(f"[Server] Sent to client: {reply}")
```

### `client.py`
```python
import socket

HOST = '127.0.0.1'
PORT = 65432

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as client_socket:
    client_socket.connect((HOST, PORT))
    message = "Hello Server, this is Client!"
    client_socket.sendall(message.encode('utf-8'))
    print(f"[Client] Sent: {message}")

    response = client_socket.recv(1024).decode('utf-8')
    print(f"[Client] Received: {response}")
```

### Execution & Observed Output
*(Run `python server.py` in Terminal 1, then `python client.py` in Terminal 2.)*
```text
[Server] Listening on 127.0.0.1:65432...
[Server] Connected by ('127.0.0.1', 56168)
[Server] Received from client: Hello Server, this is Client!
[Client] Sent: Hello Server, this is Client!
[Client] Received: ACK: Server received 'Hello Server, this is Client!'
[Server] Sent to client: ACK: Server received 'Hello Server, this is Client!'
```

---

## Q.5. Simulate Stop-and-Wait Protocol (Timeouts, Retransmissions & Alternating Sequence Numbers)

### `stop_and_wait.py`
```python
import time

def simulate_stop_and_wait(frames, timeout_sec=0.3):
    """
    Simulates Stop-and-Wait ARQ demonstrating:
    - Alternating sequence numbers (0 and 1)
    - Lost frame -> sender timeout -> retransmission
    - Lost ACK -> sender timeout -> duplicate detection at receiver + ACK retransmission
    """
    sender_seq = 0
    receiver_expected_seq = 0
    delivered = []
    attempt_counts = [0] * len(frames)

    for idx, data in enumerate(frames):
        while True:
            attempt_counts[idx] += 1
            attempt = attempt_counts[idx]
            print(f"[Sender] Sending Frame {idx + 1} | Seq={sender_seq} | Data='{data}' (Attempt {attempt})")

            # Simulate lost frame on Frame 2, Attempt 1
            if idx == 1 and attempt == 1:
                print("  [Channel] X Frame lost in transit!")
                time.sleep(timeout_sec)
                print(f"  [Sender] ! Timeout after {timeout_sec}s -> Retransmitting Seq={sender_seq}\n")
                continue

            # Receiver processes frame using alternating expected sequence number
            if sender_seq == receiver_expected_seq:
                print(f"  [Receiver] Received Seq={sender_seq} | Data='{data}' -> Accepted")
                delivered.append(data)
                ack_num = sender_seq
                receiver_expected_seq = 1 - receiver_expected_seq
            else:
                print(f"  [Receiver] Received Duplicate Seq={sender_seq} (Expected {receiver_expected_seq}) -> Discarded, resending ACK")
                ack_num = sender_seq

            # Simulate lost ACK on Frame 3, Attempt 1
            print(f"  [Receiver] Sending ACK={ack_num}")
            if idx == 2 and attempt == 1:
                print("  [Channel] X ACK lost in transit!")
                time.sleep(timeout_sec)
                print(f"  [Sender] ! Timeout after {timeout_sec}s -> Retransmitting Seq={sender_seq}\n")
                continue

            print(f"[Sender] Received ACK={ack_num} -> Moving to next frame\n")
            sender_seq = 1 - sender_seq
            break

    print("Transmission Complete. Delivered Frames:", delivered)

if __name__ == "__main__":
    frames_to_send = ["Packet-A", "Packet-B", "Packet-C", "Packet-D"]
    simulate_stop_and_wait(frames_to_send, timeout_sec=0.3)
```

### Observed Output
```text
[Sender] Sending Frame 1 | Seq=0 | Data='Packet-A' (Attempt 1)
  [Receiver] Received Seq=0 | Data='Packet-A' -> Accepted
  [Receiver] Sending ACK=0
[Sender] Received ACK=0 -> Moving to next frame

[Sender] Sending Frame 2 | Seq=1 | Data='Packet-B' (Attempt 1)
  [Channel] X Frame lost in transit!
  [Sender] ! Timeout after 0.3s -> Retransmitting Seq=1

[Sender] Sending Frame 2 | Seq=1 | Data='Packet-B' (Attempt 2)
  [Receiver] Received Seq=1 | Data='Packet-B' -> Accepted
  [Receiver] Sending ACK=1
[Sender] Received ACK=1 -> Moving to next frame

[Sender] Sending Frame 3 | Seq=0 | Data='Packet-C' (Attempt 1)
  [Receiver] Received Seq=0 | Data='Packet-C' -> Accepted
  [Receiver] Sending ACK=0
  [Channel] X ACK lost in transit!
  [Sender] ! Timeout after 0.3s -> Retransmitting Seq=0

[Sender] Sending Frame 3 | Seq=0 | Data='Packet-C' (Attempt 2)
  [Receiver] Received Duplicate Seq=0 (Expected 1) -> Discarded, resending ACK
  [Receiver] Sending ACK=0
[Sender] Received ACK=0 -> Moving to next frame

[Sender] Sending Frame 4 | Seq=1 | Data='Packet-D' (Attempt 1)
  [Receiver] Received Seq=1 | Data='Packet-D' -> Accepted
  [Receiver] Sending ACK=1
[Sender] Received ACK=1 -> Moving to next frame

Transmission Complete. Delivered Frames: ['Packet-A', 'Packet-B', 'Packet-C', 'Packet-D']
```

---

## Q.6. Packet Analysis Using Wireshark Under Various Data Transfer Scenarios

### Capture Setup
1. Launch **Wireshark** and select the active network interface (e.g., `Wi-Fi`, `Ethernet`, or `Adapter for loopback traffic capture` for local tests).
2. Click **Start capturing packets** (blue shark-fin icon).
3. Generate traffic for each scenario below, then click **Stop** (red square) and apply display filters.

### Scenario 1: ICMP Ping (`ping 8.8.8.8`)
- **Display Filter:** `icmp`
- **Observed Packets:**
  - `Echo (ping) request` (`Type = 8, Code = 0`) from local IP to `8.8.8.8`.
  - `Echo (ping) reply` (`Type = 0, Code = 0`) from `8.8.8.8` to local IP.
- **Fields Analyzed:** Identifier, Sequence Number, TTL (Time to Live), and Round-Trip Time (`Time` delta between request and reply).

### Scenario 2: TCP 3-Way Handshake & Data Transfer (e.g., Client-Server or HTTP)
- **Display Filter:** `tcp.port == 65432` (or `tcp.port == 80`)
- **Observed Packets:**
  1. **Connection Setup (3-Way Handshake):**
     - `Client -> Server`: `[SYN]` (`Seq=0`)
     - `Server -> Client`: `[SYN, ACK]` (`Seq=0, Ack=1`)
     - `Client -> Server`: `[ACK]` (`Seq=1, Ack=1`)
  2. **Data Transfer:**
     - `[PSH, ACK]` carrying payload bytes (`Len > 0`), acknowledged by `[ACK]` with incremented `Ack` number.
  3. **Connection Teardown:**
     - `[FIN, ACK]` and `[ACK]` exchange.
- **Fields Analyzed:** Source/Destination Ports, Sequence & Acknowledgment numbers, Window Size, TCP Flags.

### Scenario 3: DNS & HTTP Transfer (`curl http://example.com`)
- **Display Filters:** `dns` and `http`
- **Observed Packets:**
  - **DNS:** UDP port `53` `Standard query A example.com` followed by `Standard query response A <IPv4>`.
  - **HTTP:** `GET / HTTP/1.1` request followed by `HTTP/1.1 200 OK` response containing headers (`Content-Type`, `Content-Length`) and HTML payload.

### Scenario 4: ARP Resolution (LAN Discovery)
- **Display Filter:** `arp`
- **Observed Packets:**
  - Broadcast `Who has <Target IP>? Tell <Sender IP>` (`ff:ff:ff:ff:ff:ff`).
  - Unicast `<Target IP> is at <MAC Address>`.
