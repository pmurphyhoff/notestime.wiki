# Day 1  
## morning  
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
> "-" = parameter  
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
> parentheses come first  
> string, char, byte, float, int(32), long(64), array, single, double, datetime  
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
> get-service | sort-object -property status  
> cmdlet | sort-object -property (property to filter on)  
> cmdlet | group-object -property (filter with count)  
> cmdlet | group-object (-property is default) (property to filter by) | format-table -groupby (property to sort by)  
> get-variable | sort-object name | format-table name, description -autosize -wrap  
> get-service | where-object {$_.status -eq "running"}  
> where-object {$_.name -eq "(process to find)"} | select-object -property (property to check)  
> -expandproperty to take away the headers  
> first and last = head and tail  
> for each object, iterate through an array that was passed  
> $array | foreach-object {$sum += $_; $sum} then $sum  
> get-service | select-object -first 10 | foreach-object {"the service {0} is '{1}':{2}" -f $_.name $_.displayname $_.status}  
> get-unique (must be sorted prior)  
> measure-object length -average -maximum -minimum -sum  
> compare-object $before $after -property length, name  
### objects  
```
$mycar = New-Object object  
add-member -membertype noteproperty -name color -value "matte black" -inputobject $mycar  
add-member -membertype noteproperty -inputobject $mycar -name make -value bugatti  
add-member -inputobject $mycar noteproperty model "chiron"
$mycar | add-member noteproperty cab "two door coupe"
$mycar | add-member noteproperty speed "fast af boi"
add-member scriptmethod -inputobject $mycar -name speeding -value {"always"}
$mycar | add-member scriptmethod accelerate {"to the top"}
$mycar | add-member scriptmethod turn {"can't"}
$mycar | add-member scriptmethod stop {"to smell the coffee"}
$mycar | add-member scriptmethod crash {"break the bank"}
$mycar
$mycar.speeding()
$mycar.accelerate()
$mycar.turn()
$mycar.stop()
$mycar.crash()
```
### single comparison operators  
> equals/not requires an exact match  
> like works with wildcard  
> single vs single = true or false  
> single vs multiple will return what matches  
> eq,ne,gt,lt,ge,le  
> -like, -notlike,*=anything,?=any one character, [a-z], [abc]  
> -match $pattern (regex), returns true or false  
> $matches stores the matches to the pattern, can be referenced  
> -contains, -in, true or false  
### multiple comparision operators  
> $num = 5  
> (($num -gt 1) -and ($num -lt 10))  
> -and -or  
### branching statements  
```
$x = (get-random -minimum 0 -maximum 10)
if ($x -eq 10){
"high roller"
}
elseif ($x -eq 9){
"almost there"
}
```
### switch statement  
> hits everything  
> initiate switch  
> executes on any match  
```
$val ="meg"
switch($val) {
peter {"father"}
lois {"mother"}
stewie {"youngest"}
chris {"oldest"}
default {"shup up $val"}
}
```
### activities  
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

get-process | where-object{$_.starttime} | measure-object starttime -minimum -maximum | select-object name, minimum, maximum 
get-process | sort-object starttime | select-object -first 1 -last 1 starttime 
Get-Process | Select-Object starttime -first 1 -last 1 | sort-object starttime  
get-date | select-object dayofweek 
(get-date).dayofweek
get-date -uformat %A 
get-hotfix | sort-object installedon | select-object installedon, hotfixid
get-hotfix | sort-object description | select-object description, installedon, hotfixid

$compsys = Get-WmiObject win32_computersystem | select-object -expandproperty Name
$bios = Get-WmiObject win32_BIOS | select-object -expandproperty SMBIOSBIOSVersion 
$os = Get-WmiObject win32_OperatingSystem | select-object -expandproperty version
$logic = Get-WmiObject win32_logicaldisk | select-object -expandproperty classpath
$man = get-wmiobject win32_computersystem | select-object -expandproperty manufacturer 
$computer = [PSCustomObject]@{
ComputerName = $compsys
OperatingSystem = $os
Version = $bios
Manufacturer = $man
Disks = $logic
}
$computer
$compsys = Get-WmiObject win32_computersystem | select-object -expandproperty Name
$bios = Get-WmiObject win32_BIOS | select-object -expandproperty SMBIOSBIOSVersion 
$os = Get-WmiObject win32_OperatingSystem | select-object -expandproperty version
$logic = Get-WmiObject win32_logicaldisk | select-object -expandproperty classpath
$man = get-wmiobject win32_computersystem | select-object -expandproperty manufacturer 
$computer = New-Object object
$computer | Add-Member noteproperty computername $compsys
$computer | Add-Member noteproperty operatingsystem $os
$computer | Add-Member noteproperty version $bios
$computer | Add-Member noteproperty manufacturer $man
$computer | Add-Member noteproperty disks $logic
$computer

$compinfo = get-wmiobject win32_computersystem
$osinfo = get-wmiobject win32_operatingsystem
$biosinfo = get-wmiobject win32_bios
$diskinfo = get-wmiobject win32_logicaldisk
$myobject = new-object -typename psobject 
$myobject | add-member noteproperty computername $compinfo.name
$myobject | add-member noteproperty opertatingsystem $osinfo.caption
$myobject | add-member noteproperty version $osinfo.version
$myobject | add-member noteproperty manufacturer $biosinfo.manufacturer
$myobject | add-member noteproperty disks $diskinfo.__path
$myobject

$line1 = "Do you have model number: MT5437 for john.doe@sharklasers.com?" 
$line2 = "What model number for john.doe@sharklasers.com?"
$matcher = '((\w{2})\d{2,5})'

if ($line1 -match $matcher){
write-host "Found a model number:"$Matches[0]
}
else {
write-host "Model number not found"
}
switch($matcher) {
{$line1 -match $matcher | out-null
$model = $matches[0]
"line1 has the model number of $model"}
{$line2 -match $_} {
line2 -match $matcher |out-null
$model = $matches[0]
"line2 has the model number $model"}
{$line1 -notmatch $_} {
"no model number in line1"}
{$line2 -notmatch $_} {
"no model number in line2"}
}
```
# Day 3  
## morning  
### loops  
for (initialization;condition;increment) {code block}  
foreach (variable){do code block}  
foreach-object gives real time vs foreach has to complete  
while and do while  
until and do until  
```
1..5|Foreach-object {$_ *2}
$num1 = get-random -minimum 0 -maximum 100
$num2 = get-random -minimum 0 -maximum 100
$num3 = get-random -minimum 10 -maximum 200
do { code } while(condition)
while (condition) {do code}
do {code} until()
until (condition) {do code}
```
### content  
> add-content, -path, -value -nonewline  
> get-content  -path 
### activities  
```
$procs = "notepad", "msedge", "mspaint"
$procs | foreach-object {start-process $_}
get-process
$procs | foreach-object {stop-process -processname $_}

$procs = "notepad", "msedge", "mspaint"
$file = "$pwd\procs.txt"
foreach($proc in $procs){
get-process | where-object{$_.name -like $proc} | foreach-object{add-content $file $_.id}}
get-content .\procs.txt | foreach-object{stop-process -id $_} 2>$null

$procs = "notepad", "msedge", "mspaint"
$procs | foreach-object {start-process $_}
foreach($proc in $procs){
get-process | where-object{$_.name -like $proc} | format-table -property id,name,starttime,totalprocessortime,virtualmemorysize,workingset64 
}
sleep 5
foreach($proc in $procs){
(get-process $proc).kill()
}
```
## afternoon  
### functions  
> powershell sends everything through out-default  
> when calling a function, it creates a sub pipeline, runs all code and parameters, plugs it to out-default and returns to pipeline  
> $input and $args(undeclared, no parameter)  
> function <name> {all code}  
> call by name  
> get-childitem function:*  
> get-content function:<name>  
> function <name> ($<parameter name>) {code block}  
> if you don't reference the parameter by name, it will default place them in order  
> <function name> -<parameter name> <value>  
> function <name> ($parameter1,$parameter2) {code}  
> return -1 for errors/false  
> function <name> { param($parameter1='<default value>',$parameter2='<default value>')}  
> function <name>{ param([switch] $switchparam) code }  
> switch params off by default, doesn't accept value, operates off boolean  
> <function name> -<name of switch param> turns it on  
> param[parameter(mandatory=$true)$param] code here, requires a parameter (will prompt)  
> will accept white space or anything else, doesn't check  
> while([string]::isnullorwhitespace()) {$param = read-host -prompt "enter something"})  
> helpmessage=<message>  
### activites   
```
function get-ordinaldate {get-date -uformat %Y-%j}
function get-squarenum ($n) {$n*$n}
function get-product ($1,$2,$3) {$1*$2*$3}
function tri ($a, $b) { 
$c= ($a*$a) + ($b*$b) 
write-host $c
}
function tri2 ($a,$b) {
$diff = 180 - ($a +$b)
write-host $diff}
function info {
param(
[Parameter(mandatory=$true)]$first,
[Parameter(mandatory=$true)]$last,
[Parameter(mandatory=$true)]$age,
[Parameter(mandatory=$true)]$weight)
$hash = [ordered]@{}
$hash.add("first","$first")
$hash.add("last","$last")
$hash.add("age","$age")
$weight1 = ($weight / 2.2)
$hash.add("weight","$weight1")
$hash
}
```
# Day 4  
## morning  
### practice answers  
```
function q1($var1,$var2,$var3,$var4) {
        $sum = ($var1*$var2*$var3*$var4)
        return $sum
#or
    return $var1*$var2*$var3*$var4
}
function q2($arr,$rows,$cols,$key) {
       foreach($whatever in $arr) {
            if($whatever[0] -eq $key) {
                return $whatever[9]
                }
            }
            return -1
#or
    $x = 0
    foreach($i in $arr)
        {
          if($arr[$x][0] -eq $key){
          return $arr[$x][9]
        }
        $x = $x + 1
    }
    return -1
}
function q3 {
        $num = 0
        $high = 0
        while ($num -ne -1){
            [int]$num = Read-Host -Prompt "put in a positive number"
            if ($num -gt $high){
                $high = $num
            }
        }
        return $high
#or
    $ints = @()
    do {
        [int]$read = Read-Host -Prompt "put in a positive number"
        if ( $read -ne -1 ) {
            $ints += $read
        }
    } Until ( $read -eq -1 )
    return ($ints | Measure-Object -Maximum).Maximum
  
}
function q4($filename,$whichline) {
        $content = Get-Content -Path $filename
        return $content[$whichline]
#or
        return (Get-Content -Path $filename)[$whichline]
#or
        Get-Content -Path $filename | Select -Index $whichline
#or
    foreach ($line in $filename) {
        return (Get-Content -Path $filename -TotalCount 50)[$whichline]
        }
}
function q5($path) {
    Get-ChildItem -path $path | Sort-Object -Property Name
}
function q6 {
    $sum = 0 
        foreach ( $element in $input) {
             $sum += $element    
        }
        return $sum
}
function q7 {
     Get-Command -Noun process
}
function q8($adjective) {
     return "Powershell is $adjective"
}
function q9($addr) {
        if ($addr -match "(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)") {
            return $true
            }
        else {
            return $false
#or
    if ($addr -as [IPAddress]) {
        return $true
    }
    else {
        return $false
    }
#or
    return $addr -as [IPAddress] -as [Bool]
 
}
function q10 ($filepath,$lasthash) {
        $hashes = get-filehash $filepath | select-object -ExpandProperty Hash
        if ($hashes -ne $lasthash) {
            return $true
        }
        else {
            $false
        }
#or
        $newhashes = get-filehash $filepath
        return $newhashes.Hash -ne $lasthash
#or
    return (get-filehash $filepath).Hash -ne $lasthash
}
```
### join strings  
> $strings = @("something", "goes", "here")  
> $strings -join('whatever you want')  
### process block  
> everything is in the pipeline  
> begin, process, end  
> begin runs before everything else  
> process takes everything passed, enumerated and thrown into pipeline of function  
> end is after everything, post-processing code block, delete and cleanup  

## afternoon  
### test  