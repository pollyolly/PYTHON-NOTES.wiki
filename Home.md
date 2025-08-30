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
