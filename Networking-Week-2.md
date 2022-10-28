# Day 1  
## morning  
### Host Discovery    
> netscan.sh  
> (proxychains) nmap -Pn IP/CIDR -p 21-23,80 -T4 | egrep -i "open|scan report"  
> nc IP PORT  
> for i in {1..254};do (ping -c 1 IP.$i 2>/dev/null | grep "bytes from"&);done  
### Port Discovery  
> nmap  
> nc  
> netscan.sh  
### Port Validation  
> nc IP PORT (banner grabbing)  
> versions and vulnerabilities  
### Follow On  
> 80: wget -r IP:PORT  
> 21: wget -r ftp://IP:PORT  
> 22/23: Connect, passive recon  
### Passive Recon  
> ps -elf  
> ls -lar  
> hostname  
> ip a  
> arp -a  
> find  
> /usr/share/cctc  
> ss -ntlp  
> which <name of binary/tool>  
> scp -P  
### Scan Methodology  
> Quick Scan = 21-23,80  
> Otherwise Ignore It  
> Scan specific ports based on flags/ports  
> Scan well known ports 1-1023  
> Do segments of 500-1000  
> 1-65535 and pray if all else fails  
## afternoon  
### CTF-ds  
# Day 2  
## morning  
### dynamic tunneling  
> Box 1 to Box 3  
> tunnel to box2 ssh port = ssh user@localhost(box1) -p (port connecting to ssh on box2 if needed) -L (new port):box3:(ssh port) -NT  
> tunnel to put dynamic on box2 facing box3 = ssh user@localhost(box1) -p 11001(box2 ssh) -D 9050 (proxychains) -NT  
## afternoon  
### CTF-ds  
# Day 3  
## morning  
### Fingerprinting   
> fingerprinting = variances in OS's and systems, host identification  
> Active vs passive = scanning vs sniffing  
> P0F = passive os fingerprinting  
> TTL, frag flag, defaults, window size, and options, /etc/p0f/p0f.fp  
> p0f -r <pcap>  
> baselining = snapshot of network, no standard, 7 days, determines state of network, isolate resources, verify traffic  
> analysis thru wireshark, protocol hierarchy, conversations, endpoints, I/O graph, ipv4/6, expert info  
### Data Collection  
> sensors, inline and passive  
> Data Types = Full Packet Capture, Session, Statistical, Packet Strings, Alert and Logs  
> to collect, use TAP, SPAN, or ARP spoofing  
### Detection/Indicators  
> Indicators of Attack (IOA) = Proactive, focus on the intention, sus actions, looking for vulnerabilities  
> Indicators of Compromise (IOC) = Reactive, Forensic evidence, need to find information  
> look for = .exe, NOP Sled, repeats, signatures, mismatches, unusual traffic, anything off baseline  
### Malware  
> Adware/Spyware, Virus, Worm, Trojan (haha condoms), Rootkit, Backdoor, Botnets, Polymorphic/Metamorphic  
> Ransomware, Mobile Code, Info Worms, BIOS/Firmware  
### afternoon  
![image](https://user-images.githubusercontent.com/112363169/197208186-9f6b6f78-b8df-428b-b744-49c7848226b9.png)  
# Day 4  
## morning  
### Filtering  
> Filter by different things, such as email, application, MAC or network traffic  
> decrease workload on network, efficiently flow data, verify traffic, obfuscate  
> Different filters use different mechanisms to work on different layers  
> From physical filters to virtual filters, ACLs to firewalls, Layer 2 to 7  
> Whitelist (allowed) vs blacklist (blocked)  
> Implicit vs Explicit  
> Network devices routed vs transparent  
> IDS (out of line) vs IPS (inline)  
> Filtering Device Placements  
> Firewall Filtering = Stateless vs Stateful  
> Ingress vs Egress  
> Inline vs Outline  
### Host Based  
> Windows Defender vs IpTables  
> IpTables = Netfilter Framework  
> provides packet filtering, stateless/stateful Firewalls, NAT and PAT  
> Prerouting, Input, Forward, Output, Postrouting  
> Tables -> Chains -> Rules (what to match, what action to perform)  
> before you flush, set it back to default accept  
```
iptables -t (table) -P (chain) (ACCEPT)  
iptables -t (table) -F  
iptables -t (table name) -A/I INPUT/OUTPUT -p (protocol) --dport/sport -m multiport --ports -j ACCEPT/REJECT/DROP  
sudo iptables -L -n --line-numbers  
sudo iptables -A INPUT -f -j DROP  
sudo iptables -A INPUT -i eth0 -p tcp --syn -m limit --limit 10/second -j ACCEPT  
sudo iptables -A INPUT -m state --state INVALID -j DROP  
for CHAIN in INPUT FORWARD OUTPUT;do sudo iptables -P $CHAIN ACCEPT;done  
sudo iptables -A INPUT/OUTPUT -p tcp -m multiport --ports 22,6010,6011,6012 -j ACCEPT  
sudo iptables-save > iptables.conf  
sudo iptables-restore < iptables.conf  
```
```
sudo apt-get install nftables -y  
nft add table (Family = ip, ip6, inet, arp, bridge, netdev) (table = Name)  
nft add chain (family) (table) (chain = name) { type (type = filter, route, nat) hook (hook = prerouting, ingress, input, forward, output, postrouting) priority (priority = 0) \; policy (accept or drop) \;}  
nft add/insert rule (family) (table) (chain) (matches = ip, ip6, tcp, udp, icmp, ether) (statement = log, accept, drop, reject, counter, nat)  
nft insert rule ip filter input/output tcp dport/sport 22 accept  
nft list ruleset -ann  
nft {list|flush} ruleset  
nft {delete | list | flush } table (family) (table)  
nft {delete | list | flush } chain (family) (table) (chain)  
nft list table (family) (table) -a  
sudo nft add rule ip filter input ip saddr <ip> drop  
sudo nft add rule ip filter output ip daddr <ip> drop  
sudo nft insert rule ip filter input position <handle #> ip saddr <ip> drop  
sudo nft delete rule ip filter input <handle #>  
sudo nft list ruleset > nft.conf  
#change default back to accept  
sudo nft flush ruleset  
sudo nft -f nft.conf  
```
## afternoon  
### Filtering Devices, Mechanisms, and Layers  
![T1_Filtering_Devices_Mechanisms Layer](https://user-images.githubusercontent.com/112363169/197529196-3822ff61-848c-41c4-8f69-c3d9f72859d8.jpg)  
# Day 5  
## morning  
### IDS/IPS  
> Placement = inline or out of line  
> Recognition Methods = Signature or Heuristic  
### Snort  
> sudo snort -D -l /var/log/snort -c /etc/snort/snort.conf  
> alert icmp any any -> 10.10.0.40 any ( msg: "ping"; sid: 2021; rev: 1; )
> header = action protocol s.ip s.port direction d.ip d.port (match conditions;)  
> actions = alert, log, pass, drop, reject  
> protocol = tcp, udp, icmp, ip  
> direction = inbound or outbound  
> rule (in parentheses) = msg, reference, sid, rev, Classtype, priority, metadata  
> payload detection = content, |HEX|, nocase, depth, distance, within, offset  
> non-payload detection = flow, ttl, tos, ipopts, seq, ack, flags, itype, icode  
> post detection = logto, session, react, tag, activates, activated_by, count  
> supression = type (limit, threshold, both), track (by_src, by_dst), count (#), seconds (#)  
### Attacking/Evading  
> Insertion = IDS accepts your packet, host does not get the packet  
> Evasion = IDS does not accept packet, host gets the packet  
> technical attacks = fragmented packets out of order, manipulation of headers/options, overlapping packets, sending data during TCP handshake  
> human attacks = during times of low manpower, during high activity times  
> link IDS/IPS to other tools, multiconfig, tuning, Host-based  
## afternoon  

# CAPSTONE  
## Setting up first tunnel + Dynamic  
> ssh student@localhost -L 11001:10.50.29.115:22 -NT (to pivot)  
> ssh net1_student10@localhost -p 11001 -D 9050 -NT (place dynamic on pivot)  
> proxychains nmap + wget -r on all  
> proxychains telnet on 23s to do recon  
## BPFs  
> DSCP of 26 to dst ip = tcpdump -r pcap 'ip[6]>>2 =26 && ip[16:4] = 0xIPinHEX'  
> fragmented = tcpdump -r pcap 'ip[6] & 0x20 = 0x20 || ip[6:2] & 0x1fff > 0'  
> Dont FragFlag + RST+FIN = tcpdump -r pcap 'ip[6] & 0x40 = 0x40 && tcp[13] = 5'  
> src ip sending syn/acks = tcpdump -r pcap 'ip[12:4] = 0xIPinHEX && (tcp[13] = 18)'  
## Socket  
```
#!/usr/bin/python3
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
ipaddr = '10.1.1.25'#(cap3IP)
port = 4869 #(discovered port)
s.connect((ipaddr, port))
s.send(b'Hi')#b = bytes-like
response, conn = s.recvfrom(1024)#recvfrom = power of 2
print(response.decode())#default utf-8
s.close()
```
## Finding the message from Cap5  
> tcpdump -i eth1 (1.1.1.0/25 network) -XX  
> wait for message and base64 it  
## Finding the next pivot  
> tcpdump -i eth0 'udp port 520' -vv -XX (ripv2 port, look for network advertised)  
## On that box  
> proxychains wget -r on port 80  
> change your ttl using iptables to 255  
> iptables -t mangle -A OUTPUT -j TTL --ttl-set 255  
> nmap -Pn IP -p 1000-9000 -T4  
## Reverse Tunnel from Cap7 to Cap6  
> using tunnel from IH to cap6 (11001 to cap6 port 7777)  
> tunnel from cap6 to cap7 telnet (11002 to cap7 port 23)  
> tunnel from cap7 to cap6 ssh (ON CAP7, reverse back to cap6 ssh)  
> ssh user@cap6(internal ip) -p (ssh port on cap6) -R (remote port opened on the cap6) 11099:localhost(cap7):(ssh port on cap7)  
> on IH, open new port to access the 11099 on cap6  
> ssh user@localhost -p 11001 (lands on cap6) -L 11003:localhost:11099 (11003 on IH lands on cap7 ssh thru cap6 reverse ssh)  
## find the cap8  
> move dynamic to the cap7 and scan the new network  
> ssh user@localhost -p 11003 -D 9050  
> nmap the network  
> wget ftp and http ports  
## from cap8 to internal  
> ip a, and find the private network  
> move dynamic up one tunnel to the cap8, and scan  
> ping the network from the 8, then nmap hosts  
> wget -r hints  
## finding hosts  
> ip a on every box to find networks  
> https://www.adminsub.net/ipv4-subnet-calculator/  
> then scan that subnet with  
```
for i in {1..254};do (ping -c 1 IP.$i 2>/dev/null | grep "bytes from"&);done
```    
> then nmap the hosts  
```
nmap -Pn ID/CIDR -p 21-23,80 -T4  
```
## scp pcap back to IH  
> move dynamic to cap13  
> proxychains scp net1_student10@192.168.10.101:pcap.pcap .  
## Snort  
> /etc/snort, cat the config files, look thru rules  
> to find logging, ps -elf | grep snort  
# CappyStoney  
> recon (host discovery {nmap, nc, scan, ping sweep}, port discovery {nmap, nc, netscan.sh}, port validation {nc banner grab}, follow on {connect or wget -r})  
> scan method (quick scan {21-23, 80}, ports from hints, common {0-1023}, chunks {2000}, hail mary {0-65535})  
> passive recon (hostname, ip a, ip neigh, ls -l /usr/share/cctc, ss -nltp, uname -a)  
```
ssh student@localhost -L 11001:10.50.20.228:7777 -NT
ssh net1_student10@localhost -p 11001 -L 11002:10.2.2.7:23 -NT
ssh net1_student10@10.2.2.6 -p 7777 -R 11099:localhost:2222 -NT
ssh net1_student10@localhost -p 11001 -L 11003:localhost:11099 -NT
ssh net1_student10@localhost -p 11003 -L 11004:10.10.10.182:504 -NT
ssh net1_student10@localhost -p 11005 -D 9050 -NT
ssh net1_student10@localhost -p 11004 -L 11005:192.168.10.111:22 -NT
ssh net1_student10@localhost -p 11005
```