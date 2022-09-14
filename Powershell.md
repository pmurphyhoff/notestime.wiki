# Day 1  
## morning  
### DOS architecture  
### Pre-Windows 7  
> kernel to app to cli to ui  
> updated to kernel to app to conhost (bat,vb,cmd, vis studio) to cli/ui  
> used powershell to talk directly to the kernel
> og powershell = C++ in blue, skips application and software layer  
### Windows 7  
> rewrote powershell in C#, did not need compilation  
> reworked to kernel to check for system management automation dll  
> checks from where it is called, powershell.exe, powershell.ise.exe, or cmd.exe  
> conhost acts as interpreter, takes C#, .net, .ps1, .cmd, .vbs  
> PS.exe, cmd.exe powershell, ps.ise.exe, binaries could go straight to kernel  
### Windows Vista  
> requirements were above standard specs  
> kernel protected by fake kernel ring  
### Windows 8  
> added .net support ahead of system management automation, acts as kernel's buffer  
> .net could skip the kernel  
### Windows 10  
> .net no longer got immediate kernel access, was actually checked  
> could feed it raw C#, skip kernel and take every resource  
> system.management.automation.dll is the actual shell for dll called for Powershell  
> dll is unblockable because of backend automation  
### logon  
> xfreerdp /u:student /v:10.50.31.160 /dynamic-resolution +glyph-cache +clipboard  
### execution policy  
> get/set-executionpolicy -executionpolicy (policy to follow) -scope (who it affects)  
### get-help  
> update-help -force -erroraction silentlycontinue  
> -showwindow, -online (takes into account your version)  
> get-command *firewall*  -verb -noun (for specification)  
> get-help about_*
### get-service  
> - = parameter  
> <> = argument  
> [] = accepts multiple values  
> parameter sets for commands  
### get-childitem  
> get-childitem -path (path) -filter "what you want" -recurse (recursively) -name (give just the name)  
### parameters  
> named parameters = key-value pair, needed parameter and argument  
> positional parameters = optional, parameter is optional and argument is not  
> undeclared argument gets put into a predefined parameter  
> arguments delimited by spaces  
> switch parameters = operate in boolean logic, on or off  
> common parameters = used by almost every command  
## afternoon  