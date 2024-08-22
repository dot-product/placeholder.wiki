# TCP/IP protocol stack

* It is 4 layer system
* Each layer has its own functionality

| Layer | Protocols | Devices | Unit of trasfer | Address |
|---|---|---|---|---|
|Application | SMTP,HTTP, telnet | | Data | 
|Trasnsport | TCP,UDP | Segment | 16 bit port|
|Network | IP, ICMP,IGMP | Router | Packet | 32-bit IP|
|Data link && Physical | Ethernet | Switch, Hub,Repeater,NIC | Frames | 48-bit MAC|


### MTU
- Maximum Transmisison Unit
- it is 1500 bytes by default in Ethernet
- Path MTU : smallest MTU of any data link that packets traverse between the hosts
- How to identify path MTU in linux ?

---
# Protocol Dependency Tree
![WhatsApp Image 2024-07-29 at 11 23 11 AM](https://github.com/user-attachments/assets/4e470031-e7f6-4d8c-9d3a-9a6be649411f)

---
# Network Layer

It provide two services to its top layer
* Networking
* Routing

Provides unreliable, connection less datagram delivery service

* Unreliable : no guarantee that an IP datagram successfully gets to its dst
* Connectionless : does not maintain any state about successive datagrams
* IP ( Internet protoal) is the protocol used at network layer


### IP Packet Header

![WhatsApp Image 2024-07-29 at 11 34 28 AM](https://github.com/user-attachments/assets/2f28db23-a5b0-4f7c-ab55-01517110b8b2)

### Networking 

* Every host is part of some network ( collection of connected devices )
* Internet is called network of networks
* Ip protocol divides 32-bit ip address into two parts 


Network ID | Host ID
-- | --

* Based on Number of bits assigned to network id, ip address are assigned in-to below classes

**IP address Classes**

| Class | Address Range         | Default Subnet Mask       | Purpose                                      |
|-------|-----------------------|---------------------------|----------------------------------------------|
| A     | 1.0.0.0 - 126.0.0.0   | 255.0.0.0                 | Large networks (up to 16 million hosts)      |
| B     | 128.0.0.0 - 191.255.0.0| 255.255.0.0               | Medium-sized networks (up to 65,000 hosts)   |
| C     | 192.0.0.0 - 223.255.255.0| 255.255.255.0         | Small networks (up to 254 hosts)             |
| D     | 224.0.0.0 - 239.255.255.255| N/A                  | Multicast groups                             |
| E     | 240.0.0.0 - 255.255.255.255| N/A                  | Experimental; reserved for future use        |



**Private IP addresses**
```
10.0. 0.0/8        IP addresses: 10.0. 0.0 – 10.255. 255.255.
172.16. 0.0/12     IP addresses: 172.16. 0.0 – 172.31. 255.255.
192.168. 0.0/16    IP addresses: 192.168. 0.0 – 192.168. 255.255.
```

### Routing

### Fragmentation

### CIDR ( Classless Inter Domain Routing )
 
---
# ARP( Address Resolution Protocol)

It is used to convert ip address to data-link layer address ( usually 48-bit MAC address )


### How ARP works
* ARP send ethernet frame called - ARP request broadcast
```yaml
Frame:
    - Destination MAC Address: FF:FF:FF:FF:FF:FF (Broadcast)
    - Source MAC Address: 00:0A:95:9D:68:16 (Host A MAC Address)
    - EtherType: 0x0806 (ARP)

ARP Request:
    - Hardware Type: Ethernet (1)
    - Protocol Type: IPv4 (0x0800)
    - Hardware Address Length: 6
    - Protocol Address Length: 4
    - Opcode: Request (1)
    - Sender MAC Address: 00:0A:95:9D:68:16 (Host A MAC Address)
    - Sender IP Address: 192.168.1.1 (Host A IP Address)
    - Target MAC Address: 00:00:00:00:00:00 (Unknown)
    - Target IP Address: 192.168.1.2 (Host B IP Address)


```
* All hosts in the broadcast domain reply with interface ( IP - MAC ) address
```yaml
Frame:
    - Destination MAC Address: 00:0A:95:9D:68:16 (Host A MAC Address)
    - Source MAC Address: 00:0C:29:68:22:43 (Host B MAC Address)
    - EtherType: 0x0806 (ARP)

ARP Response:
    - Hardware Type: Ethernet (1)
    - Protocol Type: IPv4 (0x0800)
    - Hardware Address Length: 6
    - Protocol Address Length: 4
    - Opcode: Reply (2)
    - Sender MAC Address: 00:0C:29:68:22:43 (Host B MAC Address)
    - Sender IP Address: 192.168.1.2 (Host B IP Address)
    - Target MAC Address: 00:0A:95:9D:68:16 (Host A MAC Address)
    - Target IP Address: 192.168.1.1 (Host A IP Address)

```
* Sender keeps this data in its ARP table ( ARP cache )
* How to check arp entries


**What happens when you run ftp bsdi command to connect to ftp server on bsdi?**

* ftp  → gethostbyname() → DNS resolver
* gethostbyname() looks for ip address in /et/hosts first after that it launches dns resolver
* Use TCP to establish connection (src_ip,src_port) —> (dst_ip,dst_port)
* Routing happens at Network layer
* If the dst_ip is in local subnet , packet is directly send to dst_host
* If not, it is sent to Gateway
* At Gateway router, ARP is used to convert dst_ip to MAC and ethernet frame is sent to dst host.

```bash
[venky@nixos:~/openvpn]$ arp
Address                  HWtype  HWaddress           Flags Mask            Iface
192.168.1.3              ether   bc:c7:46:c1:bc:a6   C                     wlp0s20f3
_gateway                 ether   64:fb:92:77:e5:27   C                     wlp0s20f3



```

---
# ICMP ( Internet Control Message Protocol )

- It is usually part of internet layer of (TCP/IP) stack
- ICMP message is encapsulated in IP datagram
- ICMP message type && code are used by different programs

| Type | Code | Description                                      |
|------|------|--------------------------------------------------|
| 0    | 0    | Echo Reply (ping response)                       |
| 3    | 0    | Destination Unreachable: Network Unreachable     |
| 3    | 1    | Destination Unreachable: Host Unreachable        |
| 3    | 2    | Destination Unreachable: Protocol Unreachable    |
| 3    | 3    | Destination Unreachable: Port Unreachable        |
| 3    | 4    | Destination Unreachable: Fragmentation Needed    |
| 3    | 5    | Destination Unreachable: Source Route Failed     |
| 3    | 6    | Destination Unreachable: Destination Network Unknown |
| 3    | 7    | Destination Unreachable: Destination Host Unknown|
| 3    | 8    | Destination Unreachable: Source Host Isolated    |
| 3    | 9    | Destination Unreachable: Communication with Destination Network Administratively Prohibited |
| 3    | 10   | Destination Unreachable: Communication with Destination Host Administratively Prohibited   |
| 3    | 11   | Destination Unreachable: Network Unreachable for ToS |
| 3    | 12   | Destination Unreachable: Host Unreachable for ToS |
| 3    | 13   | Destination Unreachable: Communication Administratively Prohibited |
| 5    | 0    | Redirect: Redirect Datagram for the Network      |
| 5    | 1    | Redirect: Redirect Datagram for the Host         |
| 5    | 2    | Redirect: Redirect Datagram for the ToS and Network |
| 5    | 3    | Redirect: Redirect Datagram for the ToS and Host |
| 8    | 0    | Echo Request (ping request)                      |
| 9    | 0    | Router Advertisement                             |
| 10   | 0    | Router Solicitation                              |
| 11   | 0    | Time Exceeded: TTL Expired in Transit            |
| 11   | 1    | Time Exceeded: Fragment Reassembly Time Exceeded |
| 12   | 0    | Parameter Problem: Pointer Indicates the Error   |
| 12   | 1    | Parameter Problem: Missing a Required Option     |
| 12   | 2    | Parameter Problem: Bad Length                    |
| 13   | 0    | Timestamp Request                                |
| 14   | 0    | Timestamp Reply                                  |
| 15   | 0    | Information Request                              |
| 16   | 0    | Information Reply                                |
| 17   | 0    | Address Mask Request                             |
| 18   | 0    | Address Mask Reply                               |
| 30   | 0    | Traceroute                                       |


---
# Important N/W tools
## Ping

- Sends : ICMP echo request message
<pre>
0                   1                   2                   3  
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1  
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|     8 (Type)  |     0 (Code)  |          Checksum             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|       1234 (Identifier)       |       1 (Sequence Number)     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|       Data (e.g., "ping test message")                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

</pre>
- Receives : ICMP echo reply message


| Field Name     | Size (bits) | Description                                             |
| -------------- | ----------- | ------------------------------------------------------- |
| Type           | 8           | Type of message (0 for Echo Reply)                      |
| Code           | 8           | Code (0 for Echo Reply)                                 |
| Checksum       | 16          | Error-checking data calculated from the ICMP header and data |
| Identifier     | 16          | Identifier to match requests and replies                |
| Sequence Number| 16          | Sequence number to match requests and replies           |
| Data           | Variable    | Optional data sent with the request                     |

---
## traceroute

- traceroute lets us to see the route that ip address follow from src to dst
- uses ICMP && TTL field in the IP datagram
  - TTL is 8-bit field
  - default recommended is 64, ping uses 255
  - also used as hop counter
  - its purpose is to prevent datagram from ending up in infinite loops
  - when route receives packets with TTL 0, it send back the IMCP " Time Exceeded" message

### how it works
By incrementally increasing the TTL value and recording the response times from intermediate routers, traceroute provides a map of the path taken by packets to reach a specified destination, helping in network diagnostics and troubleshooting.

```
traceroute to example.com (93.184.216.34), 30 hops max, 60 byte packets
 1  192.168.1.1 (192.168.1.1)  1.123 ms  0.913 ms  1.045 ms
 2  10.0.0.1 (10.0.0.1)  2.345 ms  2.214 ms  2.167 ms
 3  172.16.0.1 (172.16.0.1)  10.234 ms  10.212 ms  10.145 ms
 4  93.184.216.34 (93.184.216.34)  15.345 ms  15.214 ms  15.167 ms

```
1. Initiation:

* Traceroute sends a sequence of Internet Control Message Protocol (ICMP) Echo Request packets (used by Windows) or User Datagram Protocol (UDP) packets (used by Unix-based systems) towards the destination IP address. Each packet is sent with a progressively increasing Time-To-Live (TTL) value.
2. TTL Value:

* The TTL field in an IP packet specifies the maximum number of hops (routers) the packet can pass through before being discarded. Each router that forwards the packet decrements the TTL by one. When the TTL reaches zero, the packet is discarded, and the router sends an ICMP "Time Exceeded" message back to the source.
3. Incremental TTL:

* Traceroute starts by sending packets with a TTL of 1. The first router decrements the TTL, finds it to be zero, discards the packet, and sends back an ICMP Time Exceeded message.
* Traceroute records the time it took to receive the ICMP message and the IP address of the router that sent it.
* Traceroute then sends packets with a TTL of 2. The first router decrements the TTL to 1, forwards the packet to the next router, which decrements the TTL to zero, discards the packet, and sends back an ICMP Time Exceeded message.
* This process repeats, with the TTL value incrementing by one each time, until the packets reach the destination or a maximum TTL value is reached.
3. Destination Reached:

* When a packet finally reaches its destination, the destination host sends back an ICMP Echo Reply (for ICMP packets) or a "Port Unreachable" message (for UDP packets), indicating that the destination has been reached.
4. Results:
  - Traceroute records the round-trip time for each hop along the path to the destination. It typically sends three packets per TTL value, showing the average time taken for each hop.
  - The output shows a list of routers (hops) the packet traverses, along with the time it takes for each hop.

---
# TCP ( Transmission Control Protocol )

- TCP provides three services to application layer
   - **connection oriented**
      - Applications using TCP must establish a TCP connection with each other before they can exchange data.
   - **reliable**
      - app data is broken into TCP segments and encapsulated in IP.
      - TCP sender maintains a timer, waits for ack from other end, if ack is not received in time, the segment is re-transmitted.
      - TCP receiver sends ack when it receives segment
      - TCP maintains a checksum on its header and data. The purpose of the checksum is to detect any modification of data in transit and discard at receiver end if the segment is corrupted.
      - TCP works over IP, so any out of order packets need to be ordered at receiver end( this is done using seq numbers )
      - TCP also provides flow control, each end of TCP connection has finite amount of buffer space. receiver allows the sender to send as much data as the receiver has buffers for.
      - TCP also avoids duplicate data 
   - **byte stream**
      - all data exchanged is considered as stream of 8-bit bytes
      - TCP does not interpret the contents of the bytes at all
      - TCP has no idea if the data bytes being exchanged are binary data, ASCII characters, EBCDIC characters
   

### TCP Header

```yaml

- IP datagram
  - 20-bytes IP Header
  - TCP Segment
    - 20-bytes TCP header
    - TCP data
```
```diff
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence Number                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Acknowledgment Number                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Data |Res|NS | CWR|ECE|URG|ACK|PSH|RST|SYN|FIN|   Window     |
| Offset|   |   |    |   |   |   |   |   |   |   |    Size       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|       Checksum                |    Urgent Pointer             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Options                    |    Padding    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                       Data (Variable Length)                  |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+


```
**TCP Header Format**
1. Source Port (16 bits): The port number of the sender.
2. Destination Port (16 bits): The port number of the receiver.
3. Sequence Number (32 bits): Used to ensure data arrives in order. This field specifies the sequence number of the first byte in the segment.
4. Acknowledgment Number (32 bits): If the ACK flag is set, this field contains the value of the next sequence number that the sender of the segment is expecting to receive.
5. Data Offset (4 bits): Specifies the size of the TCP header in 32-bit words. It indicates where the data begins.
6. Reserved (3 bits): Reserved for future use and should be set to zero.
7. Flags (9 bits): Control flags for managing the state of the connection. The flags are:
```
NS (1 bit): ECN-nonce - concealment protection.
CWR (1 bit): Congestion Window Reduced flag.
ECE (1 bit): ECN-Echo flag.
URG (1 bit): Urgent pointer field significant.
ACK (1 bit): Acknowledgment field significant.
PSH (1 bit): Push function.
RST (1 bit): Reset the connection.
SYN (1 bit): Synchronize sequence numbers.
FIN (1 bit): No more data from the sender.
```
8. Window Size (16 bits): Specifies the size of the sender's receive window (buffer space available).
9. Checksum (16 bits): Used for error-checking the header and data.
10. Urgent Pointer (16 bits): If the URG flag is set, this 16-bit field is an offset from the sequence number indicating the last urgent data byte.
11. Options (variable, typically 0-40 bytes): Optional additional fields for various purposes such as timestamping, window scaling, etc.
12. Padding (variable): Added to ensure that the header ends on a 32-bit boundary.

### TCP Connection state diagram

- TCP connection is 4-tuple  ( src_ip, src_port, dst_ip, dst_port )
- port is 16 bit number

```mermaid
stateDiagram
    [*] --> CLOSED
    CLOSED --> LISTEN : Passive Open
    CLOSED --> SYN_SENT : Active Open
    LISTEN --> SYN_RCVD : rcv SYN
    LISTEN --> CLOSED : Close
    SYN_RCVD --> FIN_WAIT_1 : Close
    SYN_RCVD --> ESTABLISHED : snd ACK
    SYN_SENT --> SYN_RCVD : rcv SYN, snd SYN/ACK
    SYN_SENT --> ESTABLISHED : rcv SYN/ACK, snd ACK
    ESTABLISHED --> FIN_WAIT_1 : Close
    ESTABLISHED --> CLOSE_WAIT : rcv FIN
    FIN_WAIT_1 --> CLOSING : rcv FIN
    FIN_WAIT_1 --> FIN_WAIT_2 : rcv ACK
    FIN_WAIT_1 --> TIME_WAIT : rcv FIN, snd ACK
    CLOSING --> TIME_WAIT : rcv ACK
    FIN_WAIT_2 --> TIME_WAIT : rcv FIN
    CLOSE_WAIT --> LAST_ACK : Close
    LAST_ACK --> CLOSED : rcv ACK
    TIME_WAIT --> CLOSED : Timeout
```

**TCP 3-way handshake**

- SYN (segement 1)
   - client send SYN message with initial seq number( ISN ) with window size and MSS ( Maximum Segment Size )
- SYN_ACK ( segment 2)
   - Server responds with its own SYN segment containing its ISN. 
   - it also acknowledges the client ISN by incrementing it by 1
   - SYN consumes one sequence number
- ACK (segment 3)
  - The client must acknowledge this SYN from the server by ACKing the server's ISN plus 1



**Connection Termination Protocol**

- It takes 4 segments to terminate the connection
- FIN
  - client sends FIN
- ACK
  - server send ACK for client FIN  by incrementing client FIN ISN
- FIN
  - server sends FIN 
- ACK
 - client send ACK for server FIN by incrementing server FIN ISN

### MSS ( Maximum Segment Size )

- largest chunk of data that TCP will send to the other end. 
- most of the cases it is set to 1024 bytes ( one should verify what is MSS default value on the system?)
- The resulting IP datagram is 40 bytes larger( 20 bytes for tcp header + 20 bytes for ip header )
- MSS option only appears in SYN segment
- even though host announces MSS, it is OK to send segements with less than MSS

### TIME_WAIT 
Also known as the "2MSL wait state" is a crucial part of the TCP connection termination process. Here's a detailed explanation:

**Definition and Purpose**\
TIME_WAIT: This is the state that a TCP connection enters after it has been closed by the initiating party (the one who sends the first FIN packet). The purpose of the TIME_WAIT state is to ensure that any delayed packets in the network are properly handled before the connection is fully closed.

**Key Functions**
**Reliability**: Ensures that any delayed or duplicate packets from an old connection are not mistaken for a new connection. By waiting for a duration of twice the maximum segment lifetime (2MSL), TCP ensures that all segments from the previous connection are either received and acknowledged or discarded by the network.

**Acknowledgment of the FIN Packet**: Ensures that the final acknowledgment (ACK) of the connection termination is successfully received by the other party. If the final ACK is lost, the other party will resend its FIN packet, which will be correctly acknowledged within the TIME_WAIT period.

**Duration**\
2MSL (Maximum Segment Lifetime): The duration of the TIME_WAIT state is typically set to twice the maximum segment lifetime. MSL is the maximum amount of time that any segment (packet) can exist in the network before being discarded. The exact time value for MSL can vary, but a common setting is 2 minutes, resulting in a TIME_WAIT duration of 4 minutes.
Transition to TIME_WAIT
A TCP connection enters the TIME_WAIT state after the following sequence of events:

* One party (let's call it Host A) sends a FIN packet to initiate the termination of the connection.
* The other party (Host B) responds with an ACK packet, and then sends its own FIN packet to confirm the termination.
* Host A sends a final ACK packet in response to Host B's FIN packet.
* Host A then enters the TIME_WAIT state and waits for 2MSL to ensure all packets related to the connection are handled.\
**Why is TIME_WAIT Important?**\
Prevents old duplicate segments: By ensuring the network has time to clear out any duplicate packets from an old connection, the TIME_WAIT state prevents these packets from being misinterpreted as part of a new connection.

Proper Connection Teardown: Guarantees that the connection termination process is fully completed, avoiding potential issues with prematurely reusing the same port numbers for new connections.

**Example Scenario**
Consider a client-server interaction:

The client (Host A) sends a FIN packet to the server (Host B).
The server responds with an ACK and then sends a FIN packet.
The client sends a final ACK and enters the TIME_WAIT state.
During the TIME_WAIT period, if any delayed packets arrive at the client, they are properly handled and not confused with new connection attempts.\
In summary, the TIME_WAIT state is a safeguard in the TCP protocol to ensure that connections are reliably and cleanly terminated, preventing issues that could arise from delayed or duplicated packets in the network.



# DNS 

- Domain Name Service
- works on UDP, port 53

### How does dns work at host?

![dns_at_host](https://github.com/user-attachments/assets/789f9898-45e2-43c9-9e1b-87e525922c9d)



















