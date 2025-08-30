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