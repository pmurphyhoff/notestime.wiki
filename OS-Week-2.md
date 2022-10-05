# Day 1  
## morning  
### linux boot  
> Bitches Might Get Killed in Russia  
> BIOS, MBR, GRUB, Kernel, INIT, RunLevel  
> BIOS, POST, boot firmware, loads and runs bootloader  
> MBR, GRUB, boot loader located in MBR, finds the kernel, loads into RAM, starts it  
> Kernel, initializes devices and drivers, mounts filesystem, starts init  
> init, PID of 1, start of user space, first process, starts everything else  
> runlevel, 0-6, single user, 0=halt, 1=sinlge user, 2=multiuser,w/o networking, 3=mutliuser,networking,CLI, 4=unused, 5=GUI, 6=reboot  
### BIOS  
> first program, loaded from flash or ROM  
> POST, integrity checks  
> builds a device tree  
> finds and runs the first sector on the boot disk (MBR)  
> loads bootloader  
### MBR  
> very beginning of boot disk (which is 512 bytes, divided into 4 partitions)  
> each primary partition is 16 bytes  
> contains GRUB, Grand Unified Boot Loader  
> LILO possible, Linux Loader  
> MBR always ends with 55aa  
> sudo xxd -l 512 -g 1 /dev/sda  
> first 512 bytes of hard drive  
> MBR is 4 partitions, 2 TB max each  
> /dev/sda or vda or hda  
> du = disk usage, df = disk free, lsblk = list block devices  
> sudo dd if=/dev/sda of=MBRcopy bs=1 count=512  
> 512 MBR = 446 bootloader, 64 partition table (4 partitions of 16), 2 magic number (55aa)  
### GRUB  
> configurable boot loader  
> config file /boot/grub/menu.lst for 1, /boot/grub/grub.cfg for 2  
> Select OS, defaults to config file  
### kernel  
> uncompresses into RAM  
> mounts /  
> process 0, kthreadd  
> runs /sbin/init (systemd)  
> ls -l /sbin/init, used to tell if SYSV or systemd  
### init (sysv)  
> configures environment  
> 0-6 levels  
> /etc/inittab  
> /etc/init.d  
> S=start, K=kill  
> service <name> status start stop restart  
> rc = run commands  
> fields = unique identifier,runlevel,actions  
### init (systemd)  
> loads system in parallel from binaries  
> uses targets to point to dependencies  
> default.target (basically default runlevel)  
> systemctl get-default and set-default  
> systemctl list-dependencies  
> systemctl status start stop application.service  
> config files /etc/systemd /etc/systemd/system  
> /lib/systemd/system ls -l | grep -v wants | grep run  
> systemctl cat graphical.target  
### runlevels  
> ls -l /etc/rc<0-6>.d  
### partitions  
> block device to partition table to partition to filesystem  
> must have at least one partition  
> partition = logical segmentation of single storage device  
> MBR = master boot record, GPT = GUID Partition Table  
### shells  
> interactive login shells  
> user = ~/.bash_profile, ~/.profile  
> system = /etc/profile  
> interactive nonlogin shells  
> user = ~/.bashrc  
> system = /etc/bash/bashrc  
## afternoon  
### CTF-ds  
# Day 2  
## morning  
### Windows Process Validity  
### process vs service  
> process = running execution of code, interactive  
> managed by OS and kernel  
> service = code that runs in background, non-interactive  
### finding processes or services  
> hidden processes or services = get-process SMSS,CSRSS,LSASS | sort id  
> boot process descriptions = get-process | select name,id,description | sort id  
> get-ciminstance win32_process or service| select name,processid,pathname  
> get-process | select name,id,path  
> system processes and services should run from C:\Windows\system32  
> look at default arguments for applications  
### PIDS/PPIDS  
> 5-1000 PIDs are for system level, not user space  
> PID 0 is kernel  
> PID 4 is system  
> system with a pipe, process injection = not good  
> handle = request to obtain resources outside of process  
### enumeration  
> Process Priority = get-process | select name,priorityclass   
> get-ciminstance win32_process | select name,parentprocessid,processid,sessionid,commandline | ft -wrap/autosize | out-file -Width 4096 -filepath ..\wmi_process.txt  
> tasklist /m | more  
> /fi "IMAGENAME eq powershell.exe" to find a specific process's dlls  
## afternoon  
### querying services  
> sc query(ex for extended) state=all / sc.exe  
> sc showsid  
> get-service | select displayname,servicename  
> get-ciminstance win32_loadordergroupservicemembers  
### scheduled tasks  
> check scheduled tasks = get-scheduledtask | select * | select -first 5  
> schtasks /query /tn "\<name>" /v /fo list | more  
> get-scheduledtask -taskpath \  
> get-wmiobject win32_process | where {$_.name -like "*calc*"} | select name,processid,parentprocessid,commandline | fl  
### registry for autorun  
> HKLM\Software\Microsoft\Windows\CurrentVerstion\Run (autorun on local machine)  
> HKLM\System\CurrentControlSet\Services (services on local machine)  
> HKCU\Software\Microsoft\Windows\CurrentVerstion\Run (current user)  
> HKU\<sid>\Software\Microsoft\Windows\CurrentVerstion\Run (for specific SID)  
### sysinternals  
> procmon = monitoring tool that shows real-time file system, registry, and process/thread activity (enable boot logging)  
> autoruns = shows apps started at boot, and registry and file system locations for auto-start configs  
> procexp = task manager and system monitor to see processes, kill them, and cpu activity  
> tcpview = detailed listings of tcp and udp endpoiints, locally and remotely, state of connections  
> psloggedon = currently logged on users  
> logonsessions = shows how users logged on and what they are running  
> pslist = commandline tool for process info  
> psinfo = gathers info about local or remote system including installation, kernel, org and owner, cpu info  
> handle = displays open file references, can terminate a handle  
> psexec = runs powershell commands across machines  
### user account control  
> limits privileges of user run apps to prevent modification of system files and resources  
> interactive acknowledgement is needed from the user  
> HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System  
> color coded = red blocked, blue and gold administrative, blue trusted and signed, yellow not trusted  
> binaries have manifests telling them how to launch  
> asInvoker (inherited privs), requireAdmin (msut be an Admin), highestAvailable (takes highest perms)  
> check for auto-elevate = ./strings C:\Windows\System32\*.exe -accepteula | select-string -SimpleMatch "autoelevate"  
> check for dig sig = ./sigcheck -m C:\Windows\System32\slui.exe -accepteula | Select-String -SimpleMatch "level"  
> C:\windows\system32 is trusted  
> User Interface Privilege Isolation = processes have priv level, send messages to lower levels only  
> bypassed by signed and trusted apps with UIaccess setting  
# Day 2  
## morning  
### linux process validity  
### kernel vs user space  
> for sysv, startup creates [kthreadd] and /sbin/init  
> processes are forked from these  
> kernel processes have PPID of 2, forked from kthreadd  
> user processes have PPID of 1, forked from sbin/init  
> kernel space = processes have unrestricted access to the processor and main memory  
> user space = subset of memory, safe CPU mode, only things user can access  
### looking at processes  
> ps -Nlf --ppid#  --context -B/A #  
> htop,btop  
> Load Average = 1m,5m,15m, for each CPU 0.00 - 1.00 for percentage  
> euid = access rights to a process  
> ruid = who initiated the process, who can kill and send signals  
### types of processes  
> system call = interaction between kernel and process  
> fork() = creates an child process underneath  
> exec() = starts whatever is in (), replacing the existing process  
> orphan = parent died, adopted by sbin/init, PPID of 1  
> daemons are orphans, disown -a && exit #  
> zombie = completed, still has an entry in (finite) process table, waiting on parent  
> fork bomb = DOS to replicate itself  
> remedy for fork bomb, ulimit -u 30 (max of 30 processes per user)  
### daemons and jobs  
> daemons are backgrounded, manage/monitors a service  
> useful for persistence, runs through whole uptime  
> ps --ppid 1 -lf  
> jobs = list of background jobs  
> fg/bg fore/back ground  
> ctrl-z/ kill -19 = stop/suspend  
### cron  
> /etc/crontab and /etc/cron.d  
> system cron = run as root, system-wide maintenance, /etc/crontab  
> user cron = crontab to create jobs, /var/spool/cron/crontab  
> crontab -u <name> <file> set equal to file  
> crontab -l -u <user> display user contents  
> crontab -r -u <user> remove contents  
> crontab -e -u <user> edit contents  
> lsof -u <username> -c <process> -p PID#  
> ls -l /proc/#PID  
## afternoon  
### CTF-ds  
# Day 3  
## morning  
### windows artifacts  
> artifact is anything left behind after code execution  
> to get a SID, get-ciminstance win32_useraccount | select name,sid  
> wmic useraccount get name,sid  
### Userassisst  
> registry key that tracks GUI-based programs  
> Get-ItemProperty 'REGISTRY::HKEY_USERS\*\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\UserAssist\{CEBFF5CD-ACE2-4F4F-9178-9926F41749EA}\Count'  
> get-itemproperty 'REGISTRY::HKEY_USERS\*\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\UserAssist\{F4E57C4B-2036-45F0-A9AB-443BCFE33D9F}\Count'  
### Background Activity Manager(BAM)  
> controls activity of background applications  
> get-item property 'HKLM:\SYSTEM\CurrentControlSet\Services\bam\(state)\UserSettings\*'  
### recycle bin  
> useful for forensics  
> gci 'C:\$RECYCLE.BIN' -Recurse -Verbose -Force | select *  
> get-childitem 'C:\$Recycle.Bin\' -force -recurse | foreach-object {if (($_.Name).StartsWith('$')) {Write-host "$_" -nonewline; write-host " ---> " -foregroundcolor green -nonewline; write-host $(get-content $_.fullname) } }  
### prefetch  
> files created when run from somewhere for the first time  
> gci -Path 'C:\Windows\Prefetch' -ErrorAction Continue | select * | select -first 5  
### jump lists  
> taskbar that allows users to jump to recently accessed items  
> gci -Recurse C:\Users\*\AppData\Roaming\Microsoft\Windows\Recent -ErrorAction Continue | select FullName, LastAccessTime  
### recent files  
> last files and folders opened  
> gci 'REGISTRY::HKEY_USERS\*\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs'  
> [System.Text.Encoding]::Unicode.GetString((gp "REGISTRY::HKEY_USERS\*\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs\.txt")."0")  
> Get-Item "REGISTRY::HKEY_USERS\*\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs\.txt" | select -Expand property | ForEach-Object { [System.Text.Encoding]::Default.GetString((Get-ItemProperty -Path "REGISTRY::HKEY_USERS\*\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs\.txt" -Name $_).$_)}  
### browser artifacts  
> stores details for each user  
> .\strings.exe 'C:\Users\<username>\AppData\Local\Google\Chrome\User Data\Default\History'  
> $History = (Get-Content 'C:\users\<username>\AppData\Local\Google\Chrome\User Data\Default\History') -replace "[^a-zA-Z0-9\.\:\/]",""  
> $History| Select-String -Pattern "(https|http):\/\/[a-zA-Z_0-9]+\.\w+[\.]?\w+" -AllMatches|foreach {$_.Matches.Groups[0].Value}| ft  
### windows auditing  
> auditpol.exe, /get /category:*, /set /subcategory:"<whatever>" /success:<enable/disable>  
> eventvwr, C:\windows\system32\winevt  
> wevtutil el, wevtutil gli security  
> get-eventlog -logname <name> -newest # | ft -wrap  
> event ids, user to priv group = 4728, 4732, 4756, security-enabled mod = 4735, logon = 4624/5, logon type = 4  
## afternoon  
### CTF-ds  
# Day 4  
## morning  
### linux logging  
### authentication  
> /var/log/auth.info  
> /var/run/utmp for users currently logged in  
> /var/log/wtmp for history of utmp  
> /var/log/btmp for failed logins  
### application  
> apache /apache  
> apt /apt  
> /var/log/mysql.log  
### system  
> /var/log/messages catch all, legacy  
> /var/log/syslog catch all, ubuntu/debian  
> dmesg, device messenger (/proc/kmesg), never fills, first logs created  
### easy logging  
> located = /var/log  
> config = /etc/rsyslog.conf  
> service = /usr/sbin/rsyslogd  
### rsyslogd  
> user space, reads messages from /dev/log, formats from config file  
> facility.severity standard  
> facility codes, 0 = kernel, 1 = user, 2 = mail, 3 = system, 4 = security/auth, 5 = from syslogd  
> severity levels, 0-7, panic, alert, crit, err, warn, notice, info, debug  
### log enumeration  
> separate logs by precedence and logic  
> sync time across network  
> control log access  
> utilize cronjobs, logrotate = /etc/logrotate.conf, check these too  
> tail -f, less /var/log/syslog, logger, > /var/log/messages, last -f /var/log/wtmp or btmp  
> logging is by system/application, auditing is by user  
> [kauditd], runs at kernel level, monitor individual syscalls, /sbin/auditd  
> auditctl =control/config, aureport = summary reports, ausearch = query audit logs  
> /etc/audit/audit.rules  
> journald = journalctl -d  
> journalctl = systemd, syslog = sysv  
> journalctl --list-boots, then -b <bootid>  
### ssh logging  
> auth.log, syslog, wtmp/utmp/btmp, journalctl, auditlog, messages, secure, sudo  
> remote*  
> dmesg  
> journalctl --verify  
## afternoon  
### CTF-ds  
# Day 5  
## morning  
### memory analysis  
### types of memory  
> volatile = non-persistent, requires power to maintain, RAM  
> non-volatile = persistent, does not require power, HD, USB  
> if data hasn't been written to the disk yet, it lives on memory  
> if deleted, it can be found in RAM since it hasn't been committed yet  
> bash = .bash_history, bash plugin, mfind mcat & mls plugins  
### order of volatility  
> CPU registers, cache  
> routing table, ARP cache, process table, kernel stats, memory  
> temporary file systems  
> disk  
> remote logging and monitoring data  
> physical config, network topology  
> archival media/backups  
### Volatility framework  
> cross platform, each with their own tool  
> Linpmem. Winpmem, OSXpmem  
> profile = memory layout based on the kernel of machine  
> virus total for any suspicious files  
### active directory  
> group nesting = group within group  
> local admin = use runas, never login, default local disabled  
> give everything out at least privilege, know who you are  
### group policy objects  
> gpresult = query  
> get-gpresultantsetofpolicy  
### user enumeration  
> methods = cmd, powershell, logs, 3rd party  
> dstools = dsadd, get, mod, move, query  
> powershell Active Directory = get-ADuser, new-ADuser  
### bloodhound  
> reveal hidden relationships and priviliges  
> find path to Domain Admin  
> Powerview Query  
## afternoon  
### CTF-ds  
# Day 6  
## morning  
### test review  
### windows  
> net use * https://live.sysinternals.com  
> netstat -anob  
> get-process (-id|select name,path), pslist, procexp  
> sc query, get-service  
> artifacts, left behind after execution  
> $Recycle bin, $I is location, $R is contents  
> UserAssist = ROT13  
> runkeys for users and local machine  
> schtasks  
> autoruns  
> echotrail for processes  
> powershell profiles/order of precedence, test-path  
### linux  
> netstat -anop/ltup  
> systemctl status #PID  
> /var/spool/cron/crontab = user, /etc/crontabs = system  
> ps -elf forest, htop  
> /etc/profile, /etc/bash.bashrc  
## afternoon  