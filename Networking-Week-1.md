# Useful links  
> Activity CTFd: http://10.50.20.75:8000/  
> Practice CTFd: http://10.50.22.14:8000/  
> FG: https://net.cybbh.io/public/networking/latest/index.html  
> WhiteBoard: https://miro.com/app/board/o9J_klSqCSY=/  
# Day 1  
## morning  
### networking fundamentals  
> binary, hex and base64  
> message formatting - data, encapsulated with headers, goes from layer to layer  
> know what headers look like to watch for injection  
> Application -> Presentation -> Session -> Transport -> Network -> Data Link -> Physical  
### Physical  
> hardware specs, encoding and signaling, data transmission and reception, physical network design, data (1s and 0s)  
### Data Link  
> sublayered into MAC (Media Access Control) and LLC (Logical Link Control)  
> Ethernet Header = 7 byte preamble, 1 byte SFD, Frame (64-1518 bytes)  
> Frame = MAC Header, Data, CRC/FCS  
> MAC Header 14 bytes = Dest MAC, Source MAC, Ethertype byte 12-13  
> Data 46-1500 bytes = Payload  
> CRC/FCS 4 bytes  
> Ethertypes = 0800, 0806, 86DD, 8100 (IPv4, ARP, IPv6, VLAN)  
> ARP = 2 byte hardware type, 2 byte protocol type, 1 byte hardware address, 1 byte protocol address, 2 bytes operation, 6 byte sender hardware address, 4 byte sender protocol address, 6 byte target hardware address, 4 byte target protocol address  
> ARP = layer 2 to 3, MAC to IP and vice versa  
### Network  
> IPv4 header = version 4 bits, IHL 4 bits, DSCP 6 bits, ECN 2 bits, Total Length 2 bytes, identification 2 bytes, flags 3 bits (evil bit = 0, don't fragment, more fragments), fragment offset 13 bits, TTL 1 byte, protocol 1 byte, header checksum 2 bytes, source/dest IP 4 bytes, options 4 bytes (not really used)  
> fragmentation = MTU sizes are different, reserved bit = 0, don't fragment can be 0 or 1 to indicate whether it is going to be fragmented, more fragments indicates whether it is the last fragment or if there are more  
> IPv6 header = version 4 bits, traffic class 1 byte, flow label 20 bits, payload length 2 bytes, next header 1 byte, hop limit 1 byte, source/dest ipv6 16 bytes  
> fingerprinting = chosen values for TTL, MTUs, and other identifiers can help identify OS and architecture  
> ICMP header = type 1 byte, code 1 byte, checksum 2 bytes, message variable length  
> APIPA and SLAAC for IPv4 and IPv6  
## afternoon  
### SCAPY  