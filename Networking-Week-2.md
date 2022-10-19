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