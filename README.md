# CShark

A command-line packet sniffer in C, built on libpcap. You pick a network interface, it captures live traffic and prints each packet layer by layer: Ethernet, then IPv4, IPv6 or ARP, then TCP or UDP, then the payload. You can capture everything or filter by protocol, and after a capture you can go back and inspect any stored packet in full.

Built for the Operating Systems and Networks course at IIIT Hyderabad (Monsoon 2025). About 1,200 lines of C.

## Build and run

Linux, with gcc, make and the libpcap headers:

```bash
sudo apt install libpcap-dev     # or: make install-deps
make
sudo ./cshark                    # capturing packets needs root
```

## Using it

1. CShark lists the network interfaces it finds and asks you to pick one (`lo` is handy for testing).
2. Pick from the menu: sniff all packets, sniff with a filter, or inspect the last session.
3. Ctrl+C stops a capture and returns to the menu. Ctrl+D at the menu exits.

Filters: HTTP (port 80), HTTPS (port 443), DNS (port 53), ARP, TCP and UDP.

To try it on loopback, run CShark on `lo` in one terminal and make some traffic in another:

```bash
ping -c 3 127.0.0.1
curl http://localhost:8000      # with something listening, e.g. python3 -m http.server
```

## What it shows for each packet

- **Ethernet:** source and destination MAC, EtherType.
- **IPv4:** addresses, protocol, TTL, header length and flags. **IPv6:** addresses, next header, hop limit, traffic class and flow label. **ARP:** request or reply, sender and target MAC and IP.
- **TCP:** ports, sequence and acknowledgement numbers, flags (SYN, ACK, FIN, RST, PSH, URG) and window size. **UDP:** ports, length and checksum.
- **Payload:** the protocol guessed from the port (HTTP, HTTPS or DNS) and a hex and ASCII dump of the first 64 bytes.

Inspecting the last session lists every stored packet with a one-line summary. Choosing one prints the full frame as a hex dump and the layer-by-layer breakdown, with raw values next to their meaning.

## How it works

- Interfaces come from `pcap_findalldevs`, and capture uses `pcap_open_live` in promiscuous mode with `pcap_loop` calling a packet handler.
- Filters are compiled into BPF programs with `pcap_compile` and attached with `pcap_setfilter`, so the kernel drops unwanted packets before they reach the program.
- The handler walks the headers by hand: it reads the EtherType, casts the next bytes to the IPv4, IPv6 or ARP header, uses the IP header length to find the TCP or UDP header, and uses the TCP data offset to find the payload.
- Each captured packet is copied into a session buffer of up to 10,000 packets for later inspection. Starting a new capture frees the previous session.
- Ctrl+C is caught with a signal handler that calls `pcap_breakloop`, so a capture stops cleanly without killing the program.

## Code layout

```
cshark.c             main menu
interface.c          listing and choosing interfaces
capture.c            capture loop, header parsing, session storage, packet inspection
filter.c             protocol filter menu
cshark.h             shared declarations
custom_ether_arp.h   ARP header struct
```
