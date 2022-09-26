# Day 1  
## morning  
### useful pages  
> https://vta.cybbh.space/horizon/project/instances/  
> http://10.50.22.25:8000/challenges  
> https://os.cybbh.io/public/os/latest/index.html  
### CTF-d  
> do not copy question or flag directly  
### logins  
> Old Windows Op station xfreerdp /u:student /v:10.50.31.160 /dynamic-resolution +glyph-cache +clipboard   
> Old Linux Op Station ssh -X root@10.50.27.45  
> ssh -X 10.
> 
### powershell again  
> CIM classes, pull directly from the kernel, nothing can be hidden  
> API can be hidden from, unreliable  
> can be used for persistence  
> win32/wmiobject is for older powershell  
> get-cimclass/instance is for newer powershell  
> CIM is not OS specific, works with any  
> get-wmiobject win32_process | select * -first #  
> -erroraction silentlycontinue  
> get/set-executionpolicy -executionpolicy unrestricted -scope currentuser  
> $$ last token in the last line, $? exit status of last operation, $^ first token in last line  
> $_ current object in pipeline, $args undeclared parameters passed  
> $profile powershell profile for current user and host application  
> reads profiles in reverse order  
> ($profile | get-member -MemberType NoteProperty).Name | foreach-object { if ((test-path $PROFILE.$_) -eq $true) {write-host "`$PROFILE.$_" -ForegroundColor Green -NoNewline ; Write-Host " exists" }}  
> start powershell -noprofile  
### powershell remoting  
> winrm has to be running  
> get-service winrm  
> get-item WSMAN:\localhost\Client\trustedhosts  
> set-item ^ -value win10_pwnd  
> to add multiple, double quotes and separate with commas  
> -concatenate, -force  
> temporary session = invoke-command  
> invoke-command -computername "Infected_machine" { <command> }  
> invoke-command -computername "Infected_machine" -filepath "C:\find_the_evils.ps1" -asjob   
> -asjob backgrounds it, receive-job <#> to view  
> new-pssession permanent  
> .net will be given  
## afternoon  
# Day 2  
## morning  
### windows registry  
> subfile system, can hide start up processes in there  
> regquery hklm\software\microsoft\windows\currentversion\run  
> run on boot  
> regedit  
> copy calc.exe $home\desktop\calc.fuk  
> new-item -path hklm:\software\classes -name .fuk  
> new-itemproperty -path -name "(Default)" -propertytype string  
> -value "exefile"  
> -name "content type" -value "application\x-msdownload"  
> get-item, get-childitem, get-itempropert  
> reg.exe query 'hklm\software\classes'  
> get-psdrive  
> get-item registry::hkeyuesers  
> new-psdrive -name -psprovider -root  
> (get-mppreference).disablerealtimemonitoring  
> new-item hklm\windows nt\currentversion\image file execution objects  
> new-itemproperty hklm\windows nt\currentversion\^ -name "debugger" -type string -value "powershell"  
### alternate data streams  
> NTFS for compatibility for other systems  
> only mainstream is visible, ADS is hidden  
> doesn't change hash, can be seen by anti-virus  
> cannot be disabled  
> $data looked at first  
> windows explorer only looks at default $data stream, not ADS  
> add-content -passthru <file> -value <what it do> -stream <name> 
> get-content and get-filehash to check  
> get-content -stream to check your own  
> new-itemproperty -path -name -propertytype -value  
> feed location of powershell, -windowstyle hidden, -noprofile, -command, -force, -erroraction silentlycontinue  
> registry::hkey_users\*\  
> get-childitem | foreach-object {get-item $_.fullname -stream * | where {$_.stream -ne ':$data'} }  
## afternoon  
### CTFs  
# Day 3  
## morning  
### host enumeration  
> hostname, uname -a  
> whoami  
> w, who  
> ip a, ifconfig  
> ip n, arp  
> ip r, route  
> ss -ntlp, netstat, ps -elf, top  
> nft list tables, iptables -L  
> sudo -l  
> id   
> ls -lisa  
> cat /etc/os-release  
> sudo !!  
> man -k  
> whereis  
### linux filesystem  
> /bin, /sbin, /etc, /sys, /var, /home, /proc, /dev, /usr, /boot, /lib, /mnt, /media, /tmp ,/lib64, /run, /root, /opt, /srv  
## afternoon  
### permissions  
> suid, sgid, sticky bit  
> user, group, others  
> 421 octal format  
# Day 4  
## morning  
### windows boot  
> rootkits run in kernel mode, firmware, driver, bootkits  
> BIOS, POST, MBR is read, active partition is found, PBR is loaded, loads bootmgr  
> bootmgr loads BCD, loads OS, winload.exe or winresume.exe, loads kernel ntoskrnl.exe  
> UEFI, POST, GPT is read, loads bootmgrfw.efi, loads bcd, loads OS,   
> winload.efi or winresume.efi, loads kernel ntoskrnl.exe  
> fast boot uses winresume  
> hibernation uses hiberfile.sys  
### BIOS  
> POST, MBR, Volume boot sector, bootloader (bootmgr.exe), BCD, OS (winload.exe, winresume.exe), kernel (ntoskrnl.exe)  
### UEFI  
> POST, GUID Partition Table, boot manager (bootmgrfw.efi), BCD, OS (winload.efi, winresume.efi), kernel (ntoskrnl.exe)  
### windows 10 logon  
> system, smss.exe, splits into session 0 and 1  
> session 0, csrss.exe, winnit.exe, lsass.exe, svhost.exe, services.exe  
> session 1, csrss.exe, winlogon.exe, logonui.exe, userinit.exe, explorer.exe  
### bcdedit  
> bcdedit.exe, bcdedit /export (/import) C:\SAVEDBCD  
> edit the current bootloader  
> bcdedit /deletevalue safebootalterateshell  
> msconfig  
> turn off safeboot  
## afternoon  