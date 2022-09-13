# IP  
> ssh -X student@10.50.27.45  
# CTF-d  
> http://10.50.41.18/challenges  
# Bash Student Guide  
> https://cted.cybbh.io/tech-college/pns/public/pns/latest/guides/bash_sg.html  
# Day 1  
## morning  
### introductions and learning objectives  
### helping yourself   
> man bash, or man (command), man -k (keyword) | egrep -i 'add'  
> use man pages to find commands, man those commands for syntax and use  
> curl (displays contents of a web page) cht.sh/(command)  
> explainshell, be prepared to use offline --help, man pages  
> find, to find files, / to search for keyword, N for up, n for down  
> online resources in the slack  
### file navigation  
> /path/to/whatever  
> /root = root of file system  
> /home/user = user's home directory  
> relative vs absolute  
> $HOME vs ~ vs /home/student  
> history, !number of command, reverse i search (ctrl + r)  
> tagging, adding a comment to a commmand for reference  
### file manipulation  
> mkdir, rm -rf, touch, ls, cd, pwd, cp, mv, umask    
> mkdir -p to create nested directories that don't exist  
> reference previous path you were at, cd -   
> awk and cut  
### linking  
> symbolic, soft links, shortcuts  
> hard links, address space  
### file contents  
> cat, head, tail, more, vim  
> less or more  
### finding files  
> locate, sudoupdatedb, whereis, which  
> find (location) (options) (actions)  
> options = name, iname, ilname, inum #, size, group, gid, user, uid, maxdepth, type, (a,c,m)time, empty, executable, path, perm  

## afternoon  
### find command  
> 2>/dev/null to remove errors from screen  
> {} \; at the end of exec  
> % = directive, -printf   
> ```find $HOME -maxdepth 1 -type f -printf '%p %s %u\n' | column -t ```   
> ```find /etc/ -iname *.conf -uid 0 -printf '%f %u\n' 2>/dev/null  ```  
### grep   
> options = c, r, R, f, E, o, i, l  
> egrep, which takes regex and more  
> egrep -v for inverse  
> egrep (options) (pattern) (file)  
> wc -l, word count on line  
> -A after, -B before (context grep)  
### regex  
> Character Class/Range (.,w,d,s)  
> Quantifiers (+, {#}, *, ?)  
> Anchors (^, $, \b)  
> ^((25[0-5]|(2[0-4]|1\d|[1-9]|)\d)\.?\b){4}$ for ips  
### brace expansion  
> ls 11{23,24,45,46}  
> preamble + postamble  
> mkdir dir{1..5}  
### processes and memory  
> ps -elf, pkill (name), kill (PID)  
> -HUP  
### cut  
> -d: (delimiter = :)   
> -d: -f1 (before first instance of delimiter)  
> -d: -f1- (before first instance and anything up to next)  
> -d: -f1- -s (before first and up to next, suppress lines without delimiter)  
> -f[# or range] (only third field, delimited by space)  
> -c[# or range] (characters in line)  
### command chaining operators  
> & background, ; multiple in one, && and, || or, ! not, | pipe  
### redirection operators  
> (> creates, >> appends, 2>(>) stderr output, &> stderr and stdout, < use file as input, << text as input, <> file for both)  

# Day 2  
## morning  
### CTF-d answers  
```
#1 mkdir 11{23,34,45,56}
#1.2 mkdir $HOME/1123 | touch $HOME/1123/{1,2,3,4,5,6~,7~,8~,9~}.txt
#1.3 find $HOME/1123 -iname *.txt
#1.3 find $HOME/1123 -iname *.txt | grep -v ~.txt
#2 find $HOME/1123 -type f -iname "*.txt" -not -iname "*~.txt" -exec cp {} $HOME/CUT \;
#3 find /var -empty -printf '%i %f\n'
#4 find / -inum 4026532575 -printf '%f\n' 2>/dev/null
#5 ls -l $HOME/CUT/{1..5}.txt |cut -d" " -f10 | cut -d'/' -f3  > $HOME/CUT/names
man find | egrep "^\s+\-(A|B|C)" for finding options in man pages 
```
## afternoon  
### awk  
> awk -F: '{print $1}' (first field delimited by :)  
> awk '{print $2}' (display second field, delimited by space)  
> awk '{print $0}' (all string data that matches)  
> awk -options '(condition) {print}' File  
> awk -F: '($3 == 0 ) {print $1}' /etc/passwd (print field 1 if field 3 = 0)  
> awk '{print $NF}' (last field of every line)  
> awk variables ($N, $F, -v OFS='')  
> awk as grep, regex (awk -F: '/ubuntu|root/ {print $1,$3,$4,$NF}' /etc/passwd)  
### sorting  
> sort (sorts according to position in ASCII table)  
> -n (numerically) -u (uniquely) -nr (numerically reversed) -k 2,4 (sorts by 2nd column THEN by fourth column) -t (to include field separator)  
### unique  
> uniq (sorts uniquely)  
> -c (include count reading)  
### conditionals  
> -e (exists?) -f (exists, is file?) -d (exists, is directory?) -s (exists, is not empty?) -x (exists, is executable?) -w (exists, i can write?)  
```
if [[ condition ]]; then 
execute this;
elif [[ other ]]; then
do this instead;
else
do this one;
fi
```
> to create a variable, (name=whatever it is), reference by $  
> if you're using numbers, use -lt,-gt (letters), if using strings use ==, > (symbols)  
### aliases  
> alias rm='rm -i' (interactive removal)  
> alias x='cat /etc/passwd'  
> alias y=$(cat /etc/passwd)  
> \ls (negates the alias, runs normally)  
> save to bashrc  
> alias (local aliases) -p (global and local)  
> unalias ls (unset an alias  )  
### sed  
> sed '/.dll/{x;p;p;p;x}' -i document.txt (alters document.txt, adds 3 empty lines before regex '.dll')  
> sed '/stuff/G;/stuff/G' -i document.txt (adds two empty lines after regex)  
> sed -i -e 's/ANCHOVIES/SAUSAGE/g' pizaster.htm (replace anchovies with sausage)  
> sed -i '/^#/d' /etc/hosts.allow (remove all lines starting with #)  
> -e 's//g' e for pattern, s starts and g is for global (all instances)  
> sed "/^$/d" to delete white space  
### command substitution  
> A=$(command) (nesting commands)  
### CTF-d exercises  
```
egrep -o "([0-9]{1,3}\.){3}[0-9]{1,3}" StoryHiddenIPs | sort -n | uniq -c | sort -r 
awk -F: '($3 > 3) {print $0}' $HOME/passwd | awk -F: '($NF == "/bin/bash") {print $1}' > $HOME/SED/names.txt
```
# Day 3  
## morning  
### CTF-d answers  
```
#6 egrep -o "([0-9]{1,3}\.){3}[0-9]{1,3}" StoryHiddenIPs | sort | uniq -c | sort -nr 
#6A grep -P "^((25[0-5]|(2[0-4]|1\d|[1-9]|)\d)\.?\b){4}$" StoryHiddenIPs | sort|uniq -c|sort -nr
#7 awk -F: '$3>3 && $NF =="/bin/bash" {print $1}' /etc/passwd
#8 dmesg | egrep "CPU|BIOS" | egrep -iv "usable|reserved" | cut -d] -f2-
#9 awk -F: -v h=$HASH 'BEGIN{OFS=":"}{$2=h;print}' $HOME/PASS/shadow.txt  HASH=$(openssl passwd -1 -salt bad4u Password1234)
#10 sed '/\/bin\/false/d;/\/bin\/sh/d' $HOME/passwd > $HOME/PASS/passwd.txt   
```
## afternoon  
### variables  
> parameter = entity that stores value, variable = named paremeter  
> name=value, no spaces  
### builtin variables  
``` $#, $0, $i, $*, $!, $_, $$, $@, $-  ```
> number of arguments, script name, (i)th arg passed, all args, PID of last background process, exit status of last command, last argument given, PID of current shell, holds all arguments passed and makes it an array, current flags set in shell  
> .himBH = flags, histexpand, monitor, hashall, braceexpand, interactive  
> source = interactive  
### CTF-d exercises  
```
find $HOME -iname "*.bin" -printf '%h\n' |sort -u  
find /bin /sbin /usr/bin /usr/sbin -type f -executable |sort | head | md5sum $(tail -1)| awk '{print $1}'
```
# Day 4  
## morning  
### CTF-d answers  
```
#11 find $HOME -iname "*.bin" -printf '%h\n' | sort -u  
#12 
FILE=$1
USER=$2
ID=$3
LINE=$(tail -1 $FILE)
echo "$LINE" | awk -F: -v u=$USER -v i=$ID 'BEGIN{OFS=":"}{$1=u;$3=$4=i;$6="/home/"u;$NF="/bin/bash";print}' >> $FILE
#13 find /bin /sbin /usr/bin /usr/sbin -type f -executable | sort | head | md5sum $(tail -1) | awk '{print $1}'
#14 cat /etc/passwd | sort -t: +3n | head | tail -1 | awk -F: '{print $(NF-1)}' | md5sum | cut -d' ' -f1
#15 
find /var /bin /etc -maxdepth 3 ! -type p -exec md5sum {} \; 2>STDERR.del >STDOUT.del
GUCCI=$(wc -l < STDOUT.del)
echo "Successfully Hashed Files: $GUCCI"
SHADE=$(grep -ci "directory" STDERR.del)
echo "Unsuccessfully Hashed Directories: $SHADE"
```
### for loops  
> for item in [list], do [commands] done  
> list = series of strings separated by spaces, range of numbers, output of a command, array  
### while and until loops  
> while performs set of commands unknown amount of times, as long as condition is true  
> until executes set of commands as long as condition is false  
### break and continue  
> break terminates the current loop, passes program control to following statement  
> continue exits the current iteration, passes program control to the next iteration  
## afternoon  
### CTF-d answers    
```
#16 
ls $HOME/SSH || mkdir $HOME/SSH
if [[ -d $HOME/.ssh ]]; then
cp $HOME/.ssh/* $HOME/SSH
else
echo "Run ssh-keygen"
fi
#17 
dg=$(ip route | egrep -i "default" | awk '{print $3}')
pth=$(which ping)
png=$($pth -c 6 $dg)
time=$(echo "$png" | egrep -i " 6 received")
if [[ $time != "" ]]; then
echo "successful"
else
echo "failure"
fi
#18 
mkdir $HOME/ZIP
touch $HOME/ZIP/file{1..3}
echo "12345" | md5sum | cut -d' ' -f1 > $HOME/ZIP/file1
echo "6789" | md5sum | cut -d' ' -f1 > $HOME/ZIP/file2
echo "abcdef" | md5sum | cut -d' ' -f1 > $HOME/ZIP/file3
zip -j $HOME/ZIP/file.zip $HOME/ZIP/file1 $HOME/ZIP/file2 $HOME/ZIP/file3
tar -czf $HOME/ZIP/file.tar.gz -C $HOME/ZIP file.zip
#19 
#!/bin/bash
creator () {
users='LARRY CURLY MOE'
for user in $users
do
cat $HOME/$user.txt > $HOME/etcpasswd
uid=$(awk -F' ' '{print}' $HOME/etcpasswd) 
echo $user:x:$uid:$uid:root:'$HOME/'$user:/bin/bash >> $HOME/passwd
mkdir $HOME/$user
done
}
creator

#or

function bozos () {
for NAME in LARRY CURLY MOE 
do
FILE=$(cat $HOME/$NAME.txt)
mkdir $HOME/$NAME    
line=$(egrep /root $HOME/passwd) 
echo $line | awk -F: -v f=$FILE -v n=$NAME '{OFS=":"}{$1=n;$3=$4=f;$6="$HOME/"n;$NF="/bin/bash"}{print}' >> $HOME/passwd
done
}   
bozos
#20 
for i in $(find /etc -type f 2>/dev/null)
do 
oct="$(stat -c '%a' $i)"
echo $oct >> all.txt
done
cat all.txt | while read -r LINE
do 
if [[ $LINE -ge 642 ]]; then
echo $LINE >> high.txt
else
echo $LINE >> low.txt
fi 
done
echo "Files w/ OCTAL Perm Values 642+:"
echo "$(cat high.txt | sort | uniq -c | sort -r)"
echo ""
echo "Files w/ OCTAL Perm Values 0-640:"
echo "$(cat low.txt | sort | uniq -c | sort -r)"
rm *.txt
```
# Day 5  
## morning  
### practice exam answers    
```
#1  
infile=$1
outfile=$2
sed 's/cat/dog/g; s/Navy/Army/g' $infile >> $outfile
#i for case insensitive, e for expression 
#2  
awk -F: '{print $1}' /etc/passwd
#3  
filename=$1
awk -F: '{print $1}' | sort -t: +2nr
awk -F: '{print $1,$3}' $filename | sort -n | awk -F: '{print$1}' 
#4  
dirname=$1
ls -A $dirname | wc -l || echo "Invalid directory"
#5  
dirdel=$1
rm -r $dirdel
#6  
newfile=$1
filedate=$2
touch -t -m ${filedate}1730 $newfile
#7  
fname=$1
cont=$(cat $fname)
if [[ $cont -lt 10 ]];then
echo "single digit"
elif [[ $cont -lt 100 ]];then
echo "double digit"
elif [[ $cont -lt 1000]];then
echo "triple digit"
else
echo "Error"
fi
#8  
src=$1
dst=$2
match=$3
egrep -v $match $src > $dst
#9  
procname=$1
pkill $procname
#10  
dirpath=$1
find $dirpath -type f -mtime -1 | sort 
tar -czfv
create,zip,file,verbose
e-x-tract,d-irectory
```
## afternoon  
### Test  
> fuck that  