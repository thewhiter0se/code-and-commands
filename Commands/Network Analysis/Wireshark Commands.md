# Wireshark — Packet Analysis Reference

Wireshark is cross-platform. Use it only on your own network or authorized captures. Saved captures may contain confidential data.

## 1. Display filters (Wireshark GUI)

Enter these in the display-filter bar. They narrow what is displayed, without removing packets from the original capture.

### Protocols

| Display filter | Purpose |
| --- | --- |
| `eth` | Ethernet frames |
| `arp` | Address Resolution Protocol |
| `ip` | IPv4 traffic |
| `ipv6` | IPv6 traffic |
| `icmp` | IPv4 ICMP messages |
| `icmpv6` | IPv6 ICMP messages |
| `tcp` | TCP traffic |
| `udp` | UDP traffic |
| `dns` | DNS requests and responses |
| `dhcp` | DHCP traffic |
| `http` | Decoded HTTP traffic |
| `http2` | Decoded HTTP/2 traffic |
| `tls` | TLS traffic |
| `quic` | QUIC traffic |
| `ssh` | SSH traffic |
| `ntp` | Network Time Protocol |
| `smb2` | SMB version 2 or 3 traffic |

### Addresses and ports

| Display filter | Purpose |
| --- | --- |
| `ip.addr == 192.0.2.10` | Match either IPv4 endpoint |
| `ip.src == 192.0.2.10` | Match a source IPv4 address |
| `ip.dst == 192.0.2.10` | Match a destination IPv4 address |
| `ip.addr == 192.0.2.0/24` | Match either endpoint in a subnet |
| `ipv6.addr == 2001:db8::1` | Match either IPv6 endpoint |
| `eth.addr == 02:00:00:00:00:01` | Match either Ethernet address |
| `tcp.port == 443` | Match a source or destination TCP port |
| `tcp.srcport == 443` | Match source TCP port |
| `tcp.dstport == 443` | Match destination TCP port |
| `udp.port == 53` | Match source or destination UDP port |
| `udp.dstport == 123` | Match destination UDP port |

### TCP behavior and troubleshooting

| Display filter | Purpose |
| --- | --- |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Initial TCP connection requests |
| `tcp.flags.syn == 1 && tcp.flags.ack == 1` | SYN-ACK responses |
| `tcp.flags.fin == 1` | Connection termination requests |
| `tcp.flags.reset == 1` | TCP connection resets |
| `tcp.analysis.retransmission` | Suspected retransmissions |
| `tcp.analysis.fast_retransmission` | Suspected fast retransmissions |
| `tcp.analysis.duplicate_ack` | Duplicate ACKs |
| `tcp.analysis.out_of_order` | Suspected out-of-order segments |
| `tcp.analysis.lost_segment` | Inferred missing segments |
| `tcp.analysis.zero_window` | Advertised TCP receive window is zero |
| `tcp.analysis.window_full` | Sender has filled the receiver's window |
| `tcp.stream == 0` | Examine one TCP connection by stream number |
| `udp.stream == 0` | Examine one UDP conversation by stream number |
| `tcp.len > 0` | Segments containing TCP application data |

TCP analysis flags are Wireshark's observations based on captured traffic, not proof of an attack.

### DNS behavior

| Display filter | Purpose |
| --- | --- |
| `dns.flags.response == 0` | DNS queries |
| `dns.flags.response == 1` | DNS responses |
| `dns.flags.rcode == 3` | NXDOMAIN responses |
| `dns.flags.rcode != 0` | Non-success DNS response codes |
| `dns.qry.name == "example.com"` | Queries or responses for an example domain |
| `dns.qry.type == 1` | A-record question |
| `dns.qry.type == 28` | AAAA-record question |
| `dns.qry.type == 16` | TXT-record question |

### HTTP and TLS diagnostics

| Display filter | Purpose |
| --- | --- |
| `http.request` | Decoded HTTP requests |
| `http.response` | Decoded HTTP responses |
| `http.request.method == "GET"` | HTTP GET requests |
| `http.response.code == 200` | Successful HTTP responses |
| `http.response.code >= 400 && http.response.code < 500` | Client-error responses |
| `http.response.code >= 500` | Server-error responses |
| `tls.handshake.type == 1` | TLS Client Hello |
| `tls.handshake.type == 2` | TLS Server Hello |
| `tls.handshake.type == 11` | TLS certificate handshake messages visible to the dissector |
| `tls.alert_message` | Visible decoded TLS alerts |

Encrypted application content generally cannot be inspected without appropriate authorized decryption. Metadata alone can often support troubleshooting.

### ICMP, packet length and combining filters

| Display filter | Purpose |
| --- | --- |
| `icmp.type == 8` | IPv4 echo request |
| `icmp.type == 0` | IPv4 echo reply |
| `icmp.type == 3` | IPv4 destination unreachable |
| `icmpv6.type == 128` | IPv6 echo request |
| `icmpv6.type == 129` | IPv6 echo reply |
| `frame.number == 42` | Find one numbered frame |
| `frame.len > 1500` | Frames exceeding 1500 bytes |
| `frame.time_relative < 10` | First ten seconds of the capture |
| `tcp && ip.addr == 192.0.2.10` | AND: match both conditions |
| `dns || icmp` | OR: match either condition |
| `!arp` | NOT: hide ARP packets |
| `(tcp.port == 80 || tcp.port == 443) && ip.addr == 192.0.2.10` | Combine port and address conditions |

## 2. Capture filters (Wireshark GUI or TShark)

Capture filters use libpcap syntax. Unlike display filters, excluded packets are not saved. Enter these before capturing on an authorized interface.

| Capture filter | Purpose |
| --- | --- |
| `host 192.0.2.10` | Traffic to or from one host |
| `src host 192.0.2.10` | Traffic from that address |
| `dst host 192.0.2.10` | Traffic to that address |
| `net 192.0.2.0/24` | Traffic involving an example subnet |
| `tcp` | TCP packets |
| `udp` | UDP packets |
| `icmp` | IPv4 ICMP packets |
| `icmp6` | IPv6 ICMP packets |
| `tcp port 443` | TCP traffic involving port 443 |
| `udp port 53` | UDP DNS port traffic |
| `port 53` | TCP or UDP traffic involving port 53 |
| `tcp portrange 8000-8010` | TCP traffic in a defined port range |
| `host 192.0.2.10 and tcp port 443` | Combine host and TCP port |
| `udp port 53 or icmp` | DNS-port traffic or ICMP |
| `not arp` | Exclude ARP |

## 3. TShark — command-line packet analysis

TShark is Wireshark's terminal tool. Install it and add it to PATH. These examples analyze your own saved lab capture; on Windows, use PowerShell with the same command name or `tshark.exe`.

### Help and file inspection

```bash
tshark --version                          # Show installed version
tshark -h                                 # Display available CLI options
tshark -D                                 # List capture interfaces
tshark -r lab.pcapng                      # Read the saved lab capture
tshark -n -r lab.pcapng                   # Avoid network name resolution
tshark -r lab.pcapng -c 20                 # Read only the first 20 packets
tshark -r lab.pcapng -V                    # Show decoded packet detail
capinfos lab.pcapng                       # Show capture file metadata
```

### Display filtering with -Y

```bash
tshark -r lab.pcapng -Y "dns"              # Show DNS traffic
tshark -r lab.pcapng -Y "tcp"              # Show TCP traffic
tshark -r lab.pcapng -Y "tls"              # Show TLS traffic
tshark -r lab.pcapng -Y "tcp.analysis.retransmission"
                                           # Show suspected TCP retransmissions
tshark -r lab.pcapng -Y "dns.flags.rcode == 3"
                                           # Show NXDOMAIN responses
```

### Statistics and reporting

```bash
tshark -r lab.pcapng -q -z io,phs          # Summarize protocols
tshark -r lab.pcapng -q -z conv,tcp        # Summarize TCP conversations
tshark -r lab.pcapng -q -z conv,udp        # Summarize UDP conversations
tshark -r lab.pcapng -q -z endpoints,ip    # Summarize IPv4 endpoints
tshark -r lab.pcapng -q -z io,stat,1       # Count traffic in one-second intervals
tshark -r lab.pcapng -Y "dns" -w dns.pcapng # Save matching DNS packets as a separate file
```

### Wireshark GUI analysis menus

| Menu | Purpose |
| --- | --- |
| Statistics → Protocol Hierarchy | Review protocol composition |
| Statistics → Conversations | Review communicating endpoint pairs |
| Statistics → Endpoints | Review individual addresses |
| Statistics → I/O Graphs | Inspect packet or byte rates over time |
| Analyze → Expert Information | Review protocol warnings and notices |

## References

- [Wireshark display filter syntax](https://www.wireshark.org/docs/man-pages/wireshark-filter.html)
- [Display filter field reference](https://www.wireshark.org/docs/dfref/)
- [Capture filters](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html)
- [TShark manual](https://www.wireshark.org/docs/man-pages/tshark.html)
