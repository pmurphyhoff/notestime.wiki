# Day 1 notes
## morning
* ssh tunneling 
* indoc for mh
* tngs vs mh
* food and drinks in class
## afternoon  
### overview  
```
ssh -X student@10.50.27.45
```
> -X and -Y are used for interactive  
> -Y for safer mode, -X for anything  
> password should be password, root = password
```
sudo apt-get update

```
* code wars
* .py and .md for good code reading
* terminator for better visibility
### vim/vi  
* vim, vi or nano
  * setting up vim  
    * ``vim ~/.vimrc``
    * ``syntax enable``  
    * ``set tabstop=4``
    * ``set shiftwidth=4``
    * ``set expandtab``
    * `` set number``
    * `` filetype indent on``
    * ``set autoindent``
```
vim text.vi
print ("hello world")
```
> i for insert, escape for command  
> lowercase o = line below, capital O = above  
> :w and :wq, ! neglects  
> ctrl + dd deletes entire line, stays in insert mode  
> y copy, u undo, x cut, p paste  
> :4,8 d in command mode deletes multiple lines  
```
:set nu #for line numbers
:set nonu #for no line numbers\
git clone https://git.cybbh.space/programming/python/public.git git
```
### guide website
### https://git.cybbh.space/programming/python/public.git 
> dont access documents

### repl
> read evaluate print loop
> > python3 vs python  
> > 3 carrots ( >>>) indicates repl  
> > repl vs scripts  
> > oop, object oriented (strings, lists, integer, float, boolean)  python automatically recognizes type
> > each type has a function to change the type  
`` type()``  
> to find current type  
``myVar = int(myVar)``  
> changes myVar from current type to integer and stores it  
> math can be done between ints and floats, not between strings and either  
### mutability
> most variables are non mutable, besides lists and dictionaries  
> otherwise it will change the old variable and id  
### lists 
> lists are mutable and iterable  
> can go through each index position
> can combine different data types  
> tuple is immutable, parentheses vs brackets () []  
### mathematical operations  
> // vs / (floor division vs regular) cuts off decimal  
> ** is exponent  
> modulus ( if it returns a zero, it is divisible...returns a remainder)  
### string formatting  
```  
myName = "Chesty"  
"Hello, my name is {}".format(myName)  
```  
> {:.2f} : = turns on format language, .2f = uses 2 decimal points  
```
f'Hello, {"paul"}, today is {"monday"}, it is {"1510"} hours, and the weather is {"humid"}'
```
> f at beginning turns on the format  
### splitting  
> by default, splits on white space
`` myStr.split()``  
> whatever is in the parentheses is what it is split on  
`` ':'.join(whatever)``  
> whatever is before the decimal is what it joins on  
> list a string to isolate every letter  
```
suburbanDads = "hello"
suburbanDads = list(suburbanDads)
suburbanDads
SuburbanDads[0] = 'Y'
''.join(suburbanDads)
'Yello'
```
### exercise  
> given an email,print a list with only name, domain, "com"
```
email = 'chesty@usmc.com'
email
'chesty@usmc.com'
email.split('@')
'.'.join(email.split('@'))
'chesty.usmc.com'
'.'.join(email.split('@')).split('.')
['chesty', 'usmc', 'com']
# or

email = 'chesty@usmc.com'
email = email.split('@')
email = '.'.join(email)
email = email.split('.')
print(email)
```
### input from user  
> input(), creates a string, anything inside is a prompt  
```
myInput = input('Number: ')
Number: 134
myinput = '134' 
myInput = int(input('Number: '))
Number: 134
myInput = 134
```
### branching statements  
``` 
if True:
print ('True')
elif False:
print ('False')
else: 
print ('Errr')
```
> most specific to the top, otherwise it will catch too much  
```
user = int(input("put number: "))
if user == 10:
print('input is 10')
elif user < 10 and user > 0:
print('input is between 0 and 10')
elif user > 10:
print('input is greater than 10')
```
> : indicates a code block, must be indented  
### for loops  
> written for i in iterable:  
  >  > do code  
```
myStr = 'The quick brown fox jumps over the lazy dog'
for i in myStr:
print(i)

myList = [10, 20, 30]
for i in myList;
print(i + 100)
```
###while loops  
> infinite loop problem
```
while x < 11:
print(x)
x += 1

while True:
print('please stop')
break

```
### range
> a function, provides a nonspecific object
```
range(0,10,1)
# counts to 10, not including, by 1 from 0
list(range(0,10,1))
for i in range(0,10):
print(i)
list(range(10,0,-1))
```
###list slicing
> any iterable object
```
myStr = 'the quick brown fox jumps over the lazy dog'
myStr[2]
myStr[0:3]
myStr[0:-1]
#start, stop, step
```