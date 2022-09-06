### https://cctc.cybbh.io/students/students/latest/Day_0_Setup.html#_vta_account_creation  
> Student Setup Guide  
### https://git.cybbh.space/programming/python/public/-/blob/master/activities/Python_Student_Handbook/PyStuHBK.adoc  
> Student handbook
# Day 1  
## morning
* ssh tunneling 
* indoc for moran hall
* tngs vs moran hall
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
> https://git.cybbh.space/programming/python/public.git  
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
### while loops  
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
### list slicing  
> any iterable object
```
myStr = 'the quick brown fox jumps over the lazy dog'
myStr[2]
myStr[0:3]
myStr[0:-1]
#start, stop, step
```


# Day 2  
## morning  
### FizzBuzz exercise  
> number from the user and prints it (the number) if it isn’t divisible by 3 or 5. For multiples of 3 print 'fizz' instead. For multiples of 5 print 'buzz' instead. For multiples of 3 and 5 print 'fizzbuzz'  
```
#!/usr/bin/env python3 
input = int(input("Provide a number: "))
answer1 = input % 3
if answer1 == 0:
  answer2 = input % 5
  if answer2 == 0:
  print("fizzbuzz")
  else:
  continue
print("Fizz")
elif answer1 % 5 
print("buzz")
else print(input)
```
> correct answer    
```
#!/usr/bin/env python3

user = int(input())

if user % 3 == 0 and user % 5 == 0:
print('fizzbuzz')
elif user % 3 == 0:
print('fizz')
elif user % 5 == 0:
print('buzz')
else:
print(user)
```
### Number guesser exercise   
> implement guess_number so that it repeatedly asks the user for a number between 0 and 100 inclusive  
> > if correct, n will print win and exit
> > otherwise, too high or too low
```
#!/usr/bin/env python3

def guess_number(n):
    pass

guess_number(23)
n = int(input("guess a number: "))
if n < 0 and n > 100:
print('Number must be between 0 and 100')
while n > 0 and n < 100:

if n > 23:
print("too high")
elif n < 23:
print('too low')
```
> correct answer   
```
#!/usr/bin/env python3

def guess_number(n):
while true:
guess = int(input("Number: "))

if guess == n:
print('win')
break
elif guess < n:
print('too low')
else:
print('too high')
guess_number(23)

```
> for grading the test, vim deliverable.py and run python3 checker.py in the appropriate directory   
### list exercise part 1   

```
#!/usr/bin/env python3   

def invert(l):
c = 0
for i in l:
l[c] = str(255 - int(i))
c += 1

# or

for c,i in enumerate(l):
l[c] = str(255-int(i))
```

### list exercise part 2   

```
def inverted(l):
newList = []
for i in l:
newList.append(str(255-int(i)))
return newList

# or

return [str(255-int(i)) for i in l]
# list comprehension
```

### list exercise part 3
> use function format (mini language)  
> always use 8bits, leading 0s
> ordinal value, decimal conversion of any character's binary
```
format(#, '0>8b')
ord(any single character string)
chr(any ordinal number)
int('binary', 2 (base 2))

```
## afternoon  
### sets  
> unorganized list, not organized by index value  
`` mySet = {1,2,3,4}``   
> no duplicates in a set  
`` 'number' in mySet``  
> returns true or false  
 
```
mySet.add(9)
mySet.remove(9)
mySet.union(newSet)
mySet.difference(newSet)
mySet.intersection(newSet)
```

### dictionaries
> dictionaries are referenced by key value pairs  
> dictionaries spit out keys

```
myDict = {'E-1' : 'PVT', 'E-2' : 'PFC', 'E-3' : 'LCPL'}
myDict['E-3']
myDict['E-4'] = 'Cpl'
for i in myDict:
print(myDict[i])

```

```
def funTime(*args):
print(sum(args))
# args is how to reference a variable length argument
#**quargs use dictionaries, *args use tuples

funTime(1,2,45,6,4,3,2,3)
```

### lambda functions  
> quicker function that doesn't break COSC  

```
def lamb(x):
return x + 100
print(lamb(10))

# vs 

sendHelp = lambda x: x + 100
print(sendHelp(10))

def incrementor(n):
return lambda x: x + n

fun = incrementor(42)
print(fun(10))
```

### importing modules  
> probably wrong, don't use

### file io  
> read vs readlines, write and writelines  
> read/write =  whole document and saves whole file as a string  
> readlines/writelines = reads as a list  
> writing requires newlines

```
fp = open('myFile.txt')
fp.close()

# or

with open('myFile.txt', 'r') as fp:
pass
print(fp.read())

with open('myFile.txt', 'w') as fp:
fp.writelines(['yee\n', 't\n', 'haw\n'])
```

### runestone academy  
> python  
> > foundations of python programming  
#### examples  
```
#number1
#length of chars in file
with open('travel_plans.txt', 'r') as fp:
    data = fp.read()
    num = len(data)


#number2
#number of words
with open('emotion_words.txt','r') as fp:
    str = fp.read()
    str2 = str.split()
    num_words = len(str2)

#number3
#number of lines in file
with open('school_prompt.txt', 'r') as fp:
    num_lines = len(fp.readlines())

#number4
#first 30 chars
with open('school_prompt.txt' , 'r') as fp:
    beginning_chars = fp.read(30)

#number5
#every third word in a new list
three =[]
with open('school_prompt.txt','r') as fp:
    for i in fp:
            three.append(i.split()[2])

#number6
#first word of every line
emotions = []
with open('emotion_words.txt','r') as fp:
    for i in fp:
        emotions.append(i.split()[0])

#number7
#first 33 chars assigned
with open('travel_plans.txt','r') as fp:
    first_chars = fp.read()[:33]

#number8
#all words with p in it
p_words = []

with open('school_prompt.txt', 'r') as fp:
    words = fp.read().split()
    for i in words:
        if 'p' in i:
            p_words.append(i)

```
### https://www.codewars.com/dashboard   


# Day 3  
## morning  
### exercises  

```
#removes exclamations
def remove_exclamation_marks(s):
    #your code here
    s_list = s.split('!')
    s = ''.join(s_list)
    return s

#double an array
def maps(a):
    num = []
    for i in a:
        num.append(i * 2)
    return num
```
```
#within a random string, return a number
string = 'tngkignsdjkgndk9ffsdffseeg'
myList = list(string)

for char in myList:
if char.isnumeric():
print('Number found:{} '.format(char))

#within a random string, create dictionary 
myDict = {}
for char in myList:
if char is not in myDict:
myDict[char] = 1
else:
myDict[char] +=1
print(myDict)

```

### slicing  
> used to [start : stop : step] through something  

## afternoon  
### practice exam 1 attempt  
```
def q1(floatstr):
'''
TLO: 112-SCRPY002, LSA 3,4
Given the floatstr, which is a comma separated string of
floats, return a list with each of the floats in the 
argument as elements in the list.
'''
pass
myList = []
newList = []
myList = floatstr.split(',')
for num in myList:
newList.append(float(num))
return newList

def q2(*args):
'''
TLO: 112-SCRPY006, LSA 3
TLO: 112-SCRPY007, LSA 4
Given the variable length argument list, return the average
of all the arguments as a float
'''
pass
num = sum(args) / len(args)
float(num)
return num

def q3(lst,n):
'''
TLO: 112-SCRPY004, LSA 3
Given a list (lst) and a number of items (n), return a new 
list containing the last n entries in lst.
'''
pass
newList = lst[-n:]
return newList

def q4(strng):
'''
TLO: 112-SCRPY004, LSA 1,2
TLO: 112-SCRPY006, LSA 3
Given an input string, return a list containing the ordinal numbers of 
each character in the string in the order found in the input string.
'''
pass
newString = []
for char in strng:
ordString = ord(char)
newString.append(ordString)
return newString

def q5(strng):
'''
TLO: 112-SCRPY002, LSA 1,3
TLO: 112-SCRPY004, LSA 2
Given an input string, return a tuple with each element in the tuple
containing a single word from the input string in order.
'''
pass

def q6(catalog, order):
'''
TLO: 112-SCRPY007, LSA 2
Given a dictionary (catalog) whose keys are product names and values are product
prices per unit and a list of tuples (order) of product names and quantities,
compute and return the total value of the order.
Example catalog:
{
'AMD Ryzen 5 5600X': 289.99,
'Intel Core i9-9900K': 363.50,
'AMD Ryzen 9 5900X': 569.99
}
Example order:
[
('AMD Ryzen 5 5600X', 5), 
('Intel Core i9-9900K', 3)
]
Example result:
2540.45 
How the above result was computed:
(289.99 * 5) + (363.50 * 3)
'''
pass

def q7(filename):
'''
TLO: 112-SCRPY005, LSA 1
Given a filename, open the file and return the length of the first line 
in the file excluding the line terminator.
'''
pass

def q8(filename,lst):
'''
TLO: 112-SCRPY003, LSA 1
TLO: 112-SCRPY004, LSA 1,2
TLO: 112-SCRPY005, LSA 1
Given a filename and a list, write each entry from the list to the file
on separate lines until a case-insensitive entry of "stop" is found in 
the list. If "stop" is not found in the list, write the entire list to 
the file on separate lines.
'''
pass

def q9(miltime):
'''
TLO: 112-SCRPY003, LSA 1
Given the military time in the argument miltime, return a string 
containing the greeting of the day.
0300-1159 "Good Morning"
1200-1559 "Good Afternoon"
1600-2059 "Good Evening"
2100-0259 "Good Night"
'''
pass

if miltime >= 300 and miltime <= 1159:
return "Good Morning"
elif miltime >= 1200 and miltime <= 1559:
return "Good Afternoon"
elif miltime >= 1600 and miltime <= 2059:
return "Good Evening"
elif miltime >= 2100 and miltime <= 259:
return "Good Night"

def q10(numlist):
'''
TLO: 112-SCRPY003, LSA 1
TLO: 112-SCRPY004, LSA 1
Given the argument numlist as a list of numbers, return True if all 
numbers in the list are NOT negative. If any numbers in the list are
negative, return False.
'''
pass
c = 0
for num in numlist:
if num > 0:
c += 1
elif num < 0:
c += 0
if c == len(numlist):
return True
else:
return False
```
# Day 4  
## morning  
### practice exam 1 answers  
```
def q1(floatstr):
newList = []
for i in floatstr.split(','):
newList.append(float(i))
return newList

#or 

return [float(i) for i in floatstr.split(',')]

#or
# map, takes an iterable, performs a function to it, returns map object
return list(map(float, floatstr.split(',')))

def q2(*args):
return sum(args)/len(args)

#or 
newSum = 0
for i in args:
s += i
return newSum/len(args)


def q3(lst,n):
return lst[-n:]


def q4():
return list(map(ord, strng))

#or

return [ord(i) for i in strng]

#or 


newList = []
for i in strng:
newList.append(ord(i))
return newList


def q5(strng):
return tuple(strng.split())


def q6(catalog, order):
total = 0
for product, quantity in order:
total += catalog[product] * quantity
return total


def q7(filename):
with open(filename, 'r') as fp:
return len(fp.readlines()[0]) - 1


def q8(filename,lst):
with open(filename, 'w') as fp:
for i in lst:
if i.lower() == 'stop':
break
else:
fp.write(f'{i}\n')


def q9(miltime):
if miltime >= 300 and miltime <= 1159:
return "Good Morning"
elif miltime >= 1200 and miltime <= 1559:
return "Good Afternoon"
elif miltime >= 1600 and miltime <= 2059:
return "Good Evening"
elif miltime >= 2100 and miltime <= 259:
return "Good Night"


def q10(numlist):
for i in numlist:
if i < 0:
return False
return True

#or

return all(map(lambda x: x >= 0, numlist))
```
## afternoon  
### practice exam 2 attempt  
```
def q1(sentence):
'''
Given a string of multiple words separated by single spaces,
return a new string with the sentence reversed. The words
themselves should remain as they are. For example, given
'it is accepted as a masterpiece on strategy', the returned
string should be 'strategy on masterpiece a as accepted is it'.
'''
pass
newList = sentence.split()
reverseSent = ' '.join(reversed(newList))
return reverseSent

def q2(n):
'''
Given a positive integer, return its string representation with
commas seperating groups of 3 digits. For example, given 65535
the returned string should be '65,535'.
'''
pass
posInt = '{:,}'.format(n)
return posInt

def q3(lst0, lst1):
'''
Given two lists of integers, return a sorted list that contains
all integers from both lists in descending order. For example,
given [3,4,9] and [8,1,5] the returned list should be [9,8,5,4,3,1].
The returned list may contain duplicates.
'''
pass
orderL = []
for i in lst0:
orderL.append(i)
for i in lst1:
orderL.append(i)
return list(reversed(sorted(orderL)))

def q4(s1,s2,s3):
'''
Given 3 scores in the range [0-100] inclusive, return 'GO' if
the average score is greater than 50. Otherwise return 'NOGO'.
'''
pass
if ((s1 + s2 + s3) / 3) > 50:
return 'GO'
else:
return 'NOGO'

def q5(integer, limit):
'''
Given an integer and limit, return a list of even multiples of the
integer up to and including the limit. For example, if integer==3 and
limit==30, the returned list should be [0,6,12,18,24,30]. Note, 0 is
a multiple of any integer except 0 itself.
'''
pass
evenL = []
multiL = list(range(0, limit + 1, integer))
for i in multiL:
if i % 2 == 0:
evenL.append(i)
return evenL

def q6(f0, f1):
'''
Given two filenames, return a list whose elements consist of line 
numbers for which the two files differ. The first line is considered 
line 0.
'''
pass
'''
diffL = []
c = 0
for line in f0:
with open(f0, 'r') as fp:
first = fp.readlines()
for line in f1:
with open(f1, 'r') as fp2:
second = fp2.readlines()
if first[c] ==   
return diffL
'''

def q7(lst):
'''
Return the first duplicate value in the given list.
For example, if given [5,7,9,1,3,7,9,5], the returned value should
be 7.
'''
pass
mySet = set(lst)
for number in mySet:
number in mySet

def q8(strng):
'''
Given a sentence as a string with words being separated by a single space,
return the length of the shortest word.
'''
pass

def q9(strng):
'''
Given an alphanumeric string, return the character whose ascii value
is that of the integer represenation of all of the digits in the string
concatenated in the order in which they appear. For example, given
'hell9oworld7', the returned character should be 'a' which has
the ascii value of 97.
'''
pass

def q10(arr):
'''
Given a list of positive integers sorted in ascending order, return
the first non-consecutive value. If all values are consecutive, return
None. For example, given [1,2,3,4,6,7], the returned value should be 6. 
'''
pass
```
### practice exam 2 answers  
```
def q1(sentence):
return ' '.join(sentence.split()[::-1])

#or 

return ' '.join(reversed(sentence.split()))


def q2(n):
return '{:,}'.format(n)

#or 

return f'{n:,}'

def q3(lst0, lst1):
return sorted(lst0+lst1, reverse=True)


def q4(s1, s2, s3):
mySum = (s1+s2+s3)
if mySum/3 > 50:
return 'GO'
else:
return 'NOGO'

#or

return ['NOGO' , 'GO']{int(((s1+s2+s3)/3000001)//50)]
#if you want to be jackass

def q5(integer, limit):
multiples = []
for i in range(0,limit+1,integer):
if ```(i%integer==0) and``` (i%2==0):
multiples.append(i)
return multiples

#or

return [i for i in range(0,limit+1,integer) if (i%2==0)]

def q6(f0, f1):
with open(f0, 'r') as fp0:
with open(f1, 'r') as fp1:
lines0 = fp0.readlines()
lines1 = fp1.readlines()
diffs = []
for c, i in enumerate(lines0);
if i != lines1[c]:
diffs.append[c]
return diffs

#or 

c = 0
diffs = []
for i in lines0:
if i != lines1[c]:
diffs.append(c)
c+=1
return diffs

def q7(lst):
seen = set()
for i in seen:
if i in seen:
return i
else:
seen.add(i)


def q8(strng):
return len(min(strng.split(), key=len))


def q9(strng):
chars = []
for i in strng:
if i.isnumeric():
chars.append(i)
return chr(int(''.join(chars)))
#isalpha, isalnum, isnumeric


def q10(arr):
for c,i in enumerate(arr):
if i+1 != arr[c+1]:
return arr[c+1]
return None

#or 

c = 0
for i in arr:
if i+1 != arr[c+1]:
return arr[c+1]
c+=1

```
# Day 5  
## morning  
### review  
> for splitting each word, use split, for each letter, use list  
> string.split() and ''.join(string)  
> for index you can double up, [0][0]  
> f'{mySplit[0][0]}{mySplit[1][0]}{mySplit[2][:5]}@nsa.spy'  
> y =mx + b, m is 3, x is 12, b is 4, y = 3(12) + 4  
> return y  
> "192.168.28.3", between 192.168.28.0 and 192.168.28.32  
> ip.split('.')[-1] for last octet  
> be careful of type object  
> range(0,10,2) start stop step and then list it  
> lists and dictionaries are mutable  
> if it asks for the same list, modify the list, don't return anything  
> iterating through dictionaries, pull out keys  
> cannot have duplicate keys, can have duplicate values  
> to pull out values, reference by index  
> myDict = {}, for i in myStr: if i in myDict: myDict[i] += 1, else: myDict[i] = 1   
> file io, with open(file, 'r') as fp:, print(fp.read())  
> to copy from one file to another- open and lines = fp.read(), open next file with write, fp1.write(lines)  
> myEmail = aaron.a.aaronson@gmail.com, myEmail.split('@')  
> [:-1], everything but the last  
> *args is stored as a tuple, with the elements passed in order  
> enumerate for comparing two lists  
> list0 = ['this' 'is' 'my' 'list'] and list1 = ['this' 'is' 'my' 'string']  
> for c,i in enumerate(list0), if i == list1[c], print(f'Index {c} is the same') elif i != list1(c), print(f'Index {c} is different\nFirst list: {i}\nSecond list: {list1[c]}\n')  
> for i in myStr: if i.isnumeric(): newList.append(i), int(''.join(newList))   
## afternoon  
### Test  
### make sure to check github, scripts from class, student handbook, baseball card and internet  
### keep track of time  