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
### alias  
> aliases are for that session only  
> new-alias/set-alias  
> new alias does not overwrite, will only create  
> set-alias will overwrite or create  
> get-alias  
> everything is an object  
> remove-item or get-alias del  
> aliases are stored on the alias drive (alias:), found using get-psdrive  
> remove-item alias:(name)  
> add-content -value (whatever you want saved) -path $profile.allusersallhosts  
### powershellisms  
> start powershell.exe -noprofile -windowstyle hidden  
> cmdlet = native to powershell, has to have a help file, written in C# for .net  
> block of code written in powershell, called upon to do something  
> workflows= interact and operate within execution  
> application=non-native binary running  
> command= anything you're running  
> single quotes is literal, double is string  
> ` is escape character  
> get-variable/get-childitem variable:  
> remove-item/remove-variable  
### variables  
> $args = array containing undeclared parameters/arguments passed to a function  
> $input = array containing enurated input passed to a function  
> $_/$PSItem = current object in the current pipeline  
> $$ = last argument  
> $true/$false = T/F  
> $null = null  
> string.length -eq 0  
> [string]::IsNullOrEmpty()  
> [string]::ISNullOrWhiteSpace()  
> environmental variables, global, maintained by OS  
> must manually be reloaded by powershell  
> $env:(variable) for environmental variables  
> dynamic variables  
> .GetType().name  
> [desired type](input)  
> parentheses come first  
> string, char, byte, float, int(32), long(64), array, single, double, datetime  
```
update-help -force -erroraction silentlycontinue
get-process, start stop 
get-service
write-output
get-alias, set, remove-item
get-command
read-host

get-process
get-process s*
get-alias 
get-netfirewallrule
new-alias -name gh -value get-help

$var1 = get-random -minimum 25 -maximum 50
$var2 = get-random -minumum 1 -maximum 10
$sum = $var1 + $var2
$sub = $var1 - $var2
$prod = $var1 * $var2
$quo = $var1 / $var2
write-host "$var1 + $var2 = $sum"
write-host "$var1 - $var2 = $sub"
write-host "$var1 * $var2 = $prod"
write-host "$var1 / $var2 = $quo"

$start = get-random -minimum -10 -maximum 0
$stop = get-random -minimum 1 -maximum 20
$arr = $start..$stop
[array]::Reverse($arr) 
$revarr = $arr[($arr.Length-1)..0] 

$employee1 = @{} 
$employee2 = @{} 
$employee2 = @{}
$employee1["First"] = "Mary"
$employee1["Last"] = "Hopper"
$employee1["ID"] = "001"
$employee1["Job"] = "Software Developer"
$employee1["Job"] = "Software Lead"
$employee1["Username"] = "mhopper001"
$employee2["First"] = "John"
$employee2["Last"] = "Williams"
$employee2["ID"] = "002"
$employee2["Job"] = "Web Developer"
$employee2["Username"] = "jwilliams002"
$employee3["First"] = "Alex"
$employee3["Last"] = "Moran"
$employee3["ID"] = "003"
$employee3["Job"] = "Software Developer"
$employee3["Username"] = "amoran003"
$employee1["Status"] = "Management"
$employee2["Status"] = "Intermediate"
$employee3["Status"] = "Entry Level"
```
# Day 2  
## morning  
### lists/arrays  
> lists are the output of something, arrays are lists  
> $array = @() empty without spaces  
> [array]$anotherarray="" empty with new line as first element  
> $again = 1..5  
> $strings = "something", 1, 'get-help'  
> invoke-expression $strings[2]  
> $strings += "" or $strings  
> $strings | select -index  
> $strings[0,6]  
### nested arrays  
> $nested = @, !, $array, #  
> {@,!,{1,2,3},#}  
> pads with nulls  
### multi-dimensional  
> $multi = tri, square, $nested, cir  
> {tri, square, {@,!,{1,2,3},#}, cir}  
### hash tables  
> $hash = @ {}  
> $viggieGaemz = @{"key"="value";}  
> $GG = [ordered] @{key=value}  
> $GG.Add(key,value)  
> $GG.Add(key, @(value1, value2))  
> $GG[key]=value  
```
$compsys = Get-WmiObject win32_computersystem | select Name
$bios = Get-WmiObject win32_BIOS | select SMBIOSBIOSVersion 
$os = Get-WmiObject win32_OperatingSystem | select version
$logic = Get-WmiObject win32_logicaldisk | 
$myObj = [PSCustomObject]@{
}
```
## afternoon  
### pipeline  
> everything is an object, pipeline sends objects thru, objects have properties and methods  
> use format-table * to find all the displayable properties  
> format-list * uses a list structure  
> get-member shows properties and methods of a given object  
> get-member -inputobject <cmd-let> for a specific object   
> if you pipe into it, you are operating or looking at it based on the output  
> get-command -verb format  
### write-host vs write-output  
> write-host sends output to the screen, not the pipeline  
> write-output sends it to the pipeline, usable and sortable  
### scriptblock  
> powershell instructions to call upon  
> set something to be evaluated every time it is called  
> $myblock = {cmdlet| cmdlet}  
> & before scriptblock  
> 
# Day 3  
## morning  
## afternoon  
# Day 4  
## morning  
## afternoon  
### test  