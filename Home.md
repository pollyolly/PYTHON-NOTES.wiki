### Import Directory
```shell
$mkdir parent_dir
$cd parent_dir
$touch __init__.py #Create this in parent_dir to create a package directory
                   #A python package detect directory inside it
                   #In python 3.3 later __init__.py is not Required
$mkdir child_dir
$touch demo.py
```
```python
#parent_dir/__init__.py
```
```python
#parent_dir/child_dir/demo.py
def testing():
   return "This is a try"
```
```python
#testapp.py

#Import by directory
#include the package directory and directory
from parent_dir.child_dir import demo
print(demo.testing()) #Output: This is a try
```
```python
#testapp.py

#Import by file
#include the package_directory.directory.demo.py
from parent_dir.child_dir.demo import testing
print(testing()) #Output: This is a try
```
```python
#run the python code
$python3 testapp.py
```
### OOP
```python
class Animal:
    breed = "Pitbull"

    def __init__(self, color, gender):
        self._color = color    # private variables
        self._gender = gender  # private variables

    def dog(self):
        print(f"That {self._color} dog is a {self._gender}.")

    def cat(self):
        print(f"That {self._color} cat is a {self._gender}.")

    def get_color(self):
        return self._color

    def set_color(self, new_color):
        self._color = new_color

animal = Animal("black", "Male")
animal.cat() #Output: That black cat is a Male.
# Accessing a private attribute directly (not recommended)
print(animal._color) #Output: black
print(animal.breed) #Output: Pitbull

print(animal.get_color()) #Output: black
animal.set_color("white") #set color to white
print(animal.get_color()) #Output: white
```
Inheritance

```python
class Animal:
    breed = "Pitbull"

    def __init__(self, color, gender):
        self._color = color    # private variables
        self._gender = gender  # private variables

    def dog(self):
        print(f"That {self._color} dog is a {self._gender}.")

    def cat(self):
        print(f"That {self._color} cat is a {self._gender}.")

    def get_color(self):
        return self._color

    def set_color(self, new_color):
        self._color = new_color

class Breed(Animal):                    #Inheritance: class Breed(Animal)
    def __init__(self, color, gender, owner):
        super().__init__(color, gender) #Inheritance: super()
        self._owner = owner

    def owner_name(self):
        print(f"Owner name {self._owner}.")
        
breed = Breed("Black","Female", "Angel")
breed.owner_name() #Output: Owner name Angel.
breed.dog() #Output: That Black dog is a Female.
breed.set_color("Brown") #Set color to Brown
breed.cat() #Output: That Brown cat is a Female.
```
### Typing
```python
#use_detail.py
import mock_details #Import mock_details.py

print(mock_details.got_details('doe',[20,67,70])) #True

#mock_details.py
def got_details(name: str, age: [int]) -> bool: #Data types str, int and bool
    if(name == 'doe' and age[1] > 18):
        return True #Booleans should be capital True and False
    return False
```
### Lambda Function
*args and **kwargs
```python
def test_func(*args, **kwargs):
    print("Positional arguments:", args)
    print("Keyword arguments:", kwargs)
test_func(1, 2, 3, a=4, b=5)
#Output:
#Positional arguments: (1, 2, 3)
#Keyword arguments: {'a': 4, 'b': 5}
```
```python
def test_arg(val1, *args): #We add * to args to make the variable iterable
    print("First argument :", val1) #Print the first argument
    for arg in args:       #Here we iterate the args
        print("Argument *args :", arg)
test_arg('This', 'is', 'a', 'test') #Values we will iterate
#Output:
#First argument : This
#Argument *args : is
#Argument *args : a
#Argument *args : test
```
```python
def test_kwargs(**kwargs): #We add ** to kwargs make the variable iterable 
    for k, val in kwargs.items():
        print(k, val) #We print the key and value
test_kwargs(a=1, b=2, c=3) #We provide name to a variable
#Output:
#a 1
#b 2
#c 3
```
### filter and map
```python
#Filter
def even_func(n):
    return n % 2 == 0
a = [1, 2, 3, 4, 5, 6]
b = filter(even_func, a) #Shorter version: filter(lambda x: x % 2 == 0, a)
# Convert filter object to a list
print(list(b)) #Converting to list
#Output: [2, 4, 6]
```
```python
#Map
a = [1, 2, 3, 4, 5, 6]
# Multiply the numbers by 2
c = map(lambda x: x * 2, a)
print(list(c)) #Converting to list
#Output: [2, 4, 6, 8, 10, 12]
```
### Loops
For Loop
```python
li = ["THIS", "IS", "TEST"]
li.append('This is appended')
for i in li:
    print(i)
#Output:
#THIS
#IS
#TEST
#This is appended

set1 = {1, 2, 3, 4}
for i in set1:
    print(i)
#Output:
#1
#2
#3
#4
tup = ("this", "is", "test")
for i in tup:
    print(i)
#Output:
#this
#is
#test    
s = "KISS"
for i in s:
    print(i)
#Output:
#K
#I
#S
#S
d = dict({'x':123, 'y':354})
for i in d:
    print("%s  %d" % (i, d[i]))
#Output:
#x  123
#y  354
```
```python
for letter in 'thisistestz':
    print('Current Letter :', letter)
    if letter == 'z':
        break
#Output:
#Current Letter : t
#Current Letter : h
#Current Letter : i
#Current Letter : s
#Current Letter : i
#Current Letter : s
#Current Letter : t
#Current Letter : e
#Current Letter : s
#Current Letter : t
#Current Letter : z

for letter in 'thisistest':
    pass
print('Last Letter :', letter)
#Output: Last Letter: t

for i in range(1, 5):
    for j in range(i):
        print(i, end='_')
    print() #new line
#Output:
#1_
#2_2_
#3_3_3_
#4_4_4_4_
```
While Loop
```python
test = ["this", "is", "test"]
iter_obj = iter(fruits) #make test iterable
while True:
    try:
        test = next(iter_obj) 
        print(test)
    except StopIteration:
        break
#Output:
#this
#is
#test
count = 0
while (count < 3):
    count = count + 1
    print("This is Test")
else:
  print('What else?')
#Output:
#This is Test
#This is Test
#This is Test
#What else?
```
Array Module
```python
import array as arr #array Module 
# Array of integers
a = arr.array('i', [1, 2, 3, 4, 5, 6, 6]) #i for integers
b = arr.array('d', [1.5, 2.3, 3.3]) #d for double floating point number
c = ['this', 'is', 'test'] #array for strings
print(a[3]) #Accessing First Array
a.append(4) #Adding element to Array
a.insert(1, 5)  #Insert 5 at index 1
a.pop(3) #pop() method - remove item at index3
a.remove(1) #remove() method - remove first occurance of 1
a.extend([7,8,9,10]) #extend() method
print(a)
count = a.count(6)
print("Number of occurrences of 6:", count)
slice_array = a[2:5] #slice from 2 and 5 index
print(f"Slice 1: {slice_array}")
slice_array = a[4:] #slice 4 index
print(f"Slice 2: {slice_array}")
slice_array = a[:]
print(f"Slice 3: {slice_array}")
a.reverse()
print("Reversed array:", *a) #We add * to get the values (i.e. spread operator)
#Output:
#4
#array('i', [5, 2, 4, 5, 6, 6, 4, 7, 8, 9, 10])
#Number of occurrences of 6: 2
#Slice 1: array('i', [4, 5, 6])
#Slice 2: array('i', [6, 6, 4, 7, 8, 9, 10])
#Slice 3: array('i', [5, 2, 4, 5, 6, 6, 4, 7, 8, 9, 10])
#Reversed array: 10 9 8 7 4 6 6 5 4 2 5
```
### Try and Except
```python
#try:
    # Some Code
#except:
    # Executed if error in the
    # try block
#else:
    # execute if no exception
#finally:
    # Some code .....(always executed)
def divide(x, y):
    try:
        result = x // y
        print("Yeah ! Your answer is :", result)
    except Exception as e:
        print("The error is: ",e)
    else:
      print('No exception detected.')
    finally:
      print('Done...!')
divide(9, 0) #Divide by Zero will result to an error
divide(9, 1)
#Output:
#The error is:  integer division or modulo by zero
#Done...!
#Yeah ! Your answer is : 9
#No exception detected.
#Done...!
```
### Conditional
If else and Match
```python
age = 19
if age > 18: print("Eligible age.") 
#Output: Eligible age.

marks = 80
res = "Passed" if marks >= 80 else "Failed"
print(f"Result: {res}") 
#Output: Passed

age = 65
is_member = True
if age >= 60:
    if is_member:
        print("30% Senior  discount!")
    else:
        print("10% Senior discount.")
else:
    print("Not eligible for discount.")
#Output: 30% Senior  discount!

number = 2
match number:
    case 1 | 2:
        print("One or Two")
    case 3:
        print("Three")
    case _:
        print("Other number")
#Output: One or Two
```
### Ternary Operator
```python
a = 10
b = 30
#return x if x > y else return y
#lambda x=10, y=30                     a=10 and b=30
max = (lambda x, y: x if x > y else y)(a, b)
print(max)
#Output: 30

n = 9
#return Even if n % 2 === 0 else return Odd
res = "Even" if n % 2 == 0 else "Odd"
print(res)
#Output: Odd

n = 0
#return Positive if n > 0 else return Negative if n < 0 return Zero
res = "Positive" if n > 0 else "Negative" if n < 0 else "Zero"
print(res)
#Output: Zero

a = 10
b = 20
c = 0
#If the condition is False, map the value of c to be the result 
max = {True: a, False: c}[a > b] #result of condition is False
print(max)
#Output: 0

a = 5
b = 10
print("a is greater" if a > b else "b is greater")
#Output: b is greater
```
### Python Literals
String Literals
```python
a = 'Hello'      # Single-quoted
b = "Python"     # Double-quoted
c = '''This is 
a multi-line string'''  # Triple-quoted
d = r"C:\Users\Desktop"  # Raw string
e = 67
f = f"The number is {e}"
print(a) #Output: Hello
print(b) #Output: Python
print(c) #Output: This is 
         #a multi-line string
print(d) #Output: C:\Users\Desktop
print(f) #Output: The number is 67
```
Boolean Literals
```python
a = True
b = False

print(a, b)       #Output: True False
print(1 == True)  #Output: True
print(0 == False) #Output: True
print(True + 5)   #Output: 6 True = 1 = (5 + 1)
print(False + 7)  #Output: 7 False = 0 = (7 + 0)
```
### Collection Literals
```python
Rank = ["First", "Second", "Third"]  # List
colors = ("Brown", "Pink", "Purple")  # Tuple
Class = { "Jan": 11, "Anne": 13 }  # Dictionary
unique_num = {1, 2, 3}  # Set

print(Rank) #Output: ['First', 'Second', 'Third']
print(colors) #Output: ('Brown', 'Pink', 'Purple')
print(Class) #Output: {'Jan': 11, 'Anne': 13}
print(unique_num) #Output: {1, 2, 3}
```
List
```python
b = ["This", "is", "Test", True, 3.4]
print(b) #Output: ['This', 'is', 'Test', True, 3.4]
print(b[2]) #Output: Test
a = ("This", "is", "Demo", 1.2) #From Tuple
k = list(a)
print(k) #Output: ['This', 'is', 'Demo', 1.2]
c = [0] * 6 #Create List
print(c) #Output: [0, 0, 0, 0, 0, 0]
print(b[0]) #Output: This - Access first element
print(b[-1]) #Output: 3.4 - Access last element
#Adding 10 to end of list
b.append(10) 
#Insert 5 at index 0
b.insert(0, 5)
#Adding multiple elements at the end
b.extend([5, 1, 2]) 
#remove element
b.remove(3.4)
#Change the third element
b[2] = "Changed"
#remove element at index 1
pop_val = b.pop(1) 
#Delete third element 0 to 2
del b[2]
print(f"Pop value: {pop_val}")
print(b) #Output: [5, 'Changed', True, 10, 5, 1, 2]
```
matrix
```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
# Access element at row 2, column 2
print(matrix[2][2]) #Output: 9
```
tuple
```python
tup = (3, 6, 9, 12, 15)
print(tup[4]) #Output: 15
#tup[1] = 100 #Tuple object does not support item assignment
print(tup) #Output: (3, 6, 9, 12, 15)
tup2 = (6, 7, 8, 9)
tup3 = (tup, tup2)
print(tup3) #Output: ((3, 6, 9, 12, 15), (6, 7, 8, 9))
tu4 = ('test',)*3
print(tu4) #Output: ('test', 'test', 'test')

#Slice from 1 to 2
print(tup[2:]) #Output: (9, 12, 15)
#Reverse
print(tup[::-1]) #Output: (15, 12, 9, 6, 3)
#Slice from 1 to 2 and 1 to 4
print(tup[2:4]) #Output: (9, 12)
#count tuple
print(len(tup)) #Output: 5

#Converting list to tuple
a = [1, 2, 3]
tup = tuple(a) #tuple() constructor
print(tup) #Output: (1, 2, 3)

#Creating tuple without bracket
tup = 4, 5, 6
print(tup) #Output: (4, 5, 6)

#Tuple packing
a, b, c = 5, 4, 3
tup = (a, b, c)
print(tup) #Output: (5, 4, 3)
```
```python
# Creating a single tuple
tup = (6, ) # If we put a comma
print(tup)  # Output: (6,)
print(type(tup)) #Output: <class 'tuple'>

tup = (9) #This is integer (not a tuple)
print(tup)  #Output: 9
print(type(tup)) #Output: <class 'int'>
```
dictionary
```python
d = {1: 'This', 2: 'is', 3: 'a', 4: 'sample', 5: 'test'}
print(d) #Output: {1: 'This', 2: 'is', 3: 'a', 4: 'sample', 5: 'test'}

#Cannot use number as key sample (1="test")
d2 = dict(a='This',b='is',c='Test') 
print(d2) #Output:{'a': 'This', 'b': 'is', 'c': 'Test'}

#Access key
print(d[1]) #Output:  This

#Access key using get
print(d.get(1)) #Output: This

d[4]="Added" #Adding new value pair
print(d) #Output: {1: 'This', 2: 'is', 3: 'a', 4: 'Added', 5: 'test'}

d[2] = "Updated"
print(d) #Output: {1: 'This', 2: 'Updated', 3: 'a', 4: 'Added', 5: 'test'}

#Delete item
del d[2]

popval = d.pop(3) #Remove item and return
print(popval) #Output: a

#Remove and return last key value pair
key, val = d.popitem()
print(f"key: {key} va: {val}") #Output: key: 5 va: test

#d.clear(); #Clear all items
#print(d) #Output: {}

#Iterate to get the keys
for key in d:
    print(key)
#Iterate to get the values
for val in d.values():
    print(val) 
#Iterate to get key value pairs
for key, val in d.items():
    print(f"key: {key} val: {val}")

```
sets
```python
#Random position the elements and remove duplicate string
set1 = set("ThisisTest")
print(set1) #Output: {'t', 'e', 'i', 'h', 'T', 's'}

#Randomly position the element and remove duplicate string
set2 = set(["This", "is", "This"])
print(set2) #Output: {'This', 'is'}

#Convert tuple to set
tup = ("This", "is", "This")
print(set(tup)) #Output: {'This', 'is'}

#Convert dictionary to set
d = {"One": 1, "Two": 2, "Three": 3}
print(set(d)) #Output: {'Three', 'Two', 'One'}

#Accessing by key is possible
print(d["Two"]) #Output: 2
 #Accessing by index is not possible
#print(d[0])

#Updating element
d.update({"five":5, "six":6})
print(d) #Output: {'One': 1, 'Two': 2, 'Three': 3, 'five': 5, 'six': 6}

#Adding element
e = {3,6,9,12}
e.add(4)
print(e) #Output: {3, 4, 6, 9, 12}

#Iterate in set
for i in set2:
    print(i, end="_") #Output: This_is_
print()

#Checking value in set
print("This" in set2) #Output: True

#Remove the element
e.remove(4) 
print(e) #Output: {3, 6, 9, 12}
e.discard(9)
print(e) #Output: {3, 6, 12}

#Clear all set
e.clear()
print(e) #Output: set()

#Frozen set immutability unable to edit, change, add
set3 = {1,2,3,4}
fset = frozenset(set3)
print(fset) #Output: frozenset({1, 2, 3, 4})

#Typecasting list
set4 = {1, 1, 2, 3, 4, 2, 4, 5, 7}
print(set(set4)) #Output: {1, 2, 3, 4, 5, 7}
set5 = "ThisisThisSample"
print(set(set5)) #Output: {'m', 's', 'e', 'S', 'h', 'l', 'T', 'p', 'i', 'a'}
set6={1:"One", 2:"Two", 3:"Three"}
print(set(set6)) #Output: {1, 2, 3}
```
### Decorators
```python
def what_to_say_decorator(func):
    print("Before calling the function")
    print(func())
    print("After calling the function")

@what_to_say_decorator
def say():
    return "Who are you?"

#Output:
Before calling the function
Who are you?
After calling the function
```
### Reference

[*args - **kwargs](https://www.geeksforgeeks.org/python/args-kwargs-python/)