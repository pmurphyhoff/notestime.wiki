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
## afternoon  
