# Day 1  
## morning  
### CTFs  
> Stack number 14  
> User: PAMU-007-M  
> Pass: Eta0RPadogUVAK1  
> PIVOT: 10.50.34.25  
### Pen Testing  
> Phase 1 = Mission Definition (Goals/Targets, Scope, RoE)  
> Phase 2 = Recon (Info Gathering)  
> Phase 3 = Footprinting (Scan/Interact with Target/Resources)  
> Phase 4 = Exploitation/Initial Access (Initial Foothold)  
> Phase 5 = Post-Exploitation (Persistence, escalation, obfuscation, exfiltration)  
> Phase 6 = Document (Report on the Mission)  
> Must take opnotes through entire process  
> Executive Summary vs Technical Summary  
### Exploitation Research  
> Initial Access (Phishing, Social Engineering, Sniffing)  
> Recon -> Attack  
> Leverage what you learned about the network  
> CVEs  
> Pair their vulnerabilities to known exploits  
> Open research and through your organization  
> MITRE ATTACK, exploit-db.com  
> Everything depends on the Mission Objectives  
> COMSEC (Communication Security)  
> NIPR, SIPR, JWICS  
> Test exploits, and verify effectiveness  
> Maximize efficiency and minimize footprint  
> Delegate and plan  
### Scanning and Recon  
> OSINT (Appropriate Documentation, Usage of Data, Methods)  
> Documentation  
> Collection and Use (Limits and Documentation)  
> Rules, Laws, Titles  
> Data to Collect (Web Data, Sensitive Data, Publicly Accessible, Social Media, Domain/IP Data)  
> HTML (web, tags, CSS)  
> Browsers are client-side interpretation, utilizes elements, redirects for server interaction  
> Host Discovery, Port Enumeration, Port Interrogation  
> Ping Sweep  
```
for i in {1..254} ;do (ping -c 1 IP.$i | grep "bytes from" &) ;done | awk -F" " '{print $4}' | sed s/://g
```
> Nmap  
```
nmap IP -Pn -p- #for every port  
nmap IP -Pn -sS/-sT  
nmap -iL #input list file.txt -Pn  
nmap -Pn IP--script SCRIPTNAME.nse -p PORT #scripts in /usr/share/nmap/scripts  
```
## afternoon  
# Day 2  
## morning  
## afternoon  
# Day 3  
## morning  
## afternoon  
# Day 4  
## morning  
## afternoon  