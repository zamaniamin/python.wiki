## Introduction

> Python is an object oriented programming language.
>
> Almost everything in Python is an object, with its properties and methods.
>
> A Class is like an object constructor, or a "blueprint" for creating objects.
>
https://docs.python.org/3/tutorial/classes.html

## OOP

> In Python, object-oriented Programming (OOP) is a programming paradigm that uses objects and classes in programming.
>
> It aims to implement real-world entities like `inheritance`, `polymorphisms`, `encapsulation`, etc in the programming.
> The main concept of OOPs is to bind the data and the functions that work on that together as a single unit so that
> no other part of the code can access this data.

## Main Concepts of OOP

* Class
* Objects
* Inheritance
* Polymorphism
* Encapsulation
* Data Abstraction

## Class

> Classes provide a means of bundling data and functionality together. Creating a new class creates a new type of
> object.
(classes themselves are objects).

# Objects

> The object is an entity that has a state and behavior associated with it. It may be any real-world object like a
> mouse, keyboard, chair, table, pen, etc. Integers, strings, floating-point numbers, even arrays, and dictionaries,
> are all objects. More specifically, any single integer or any single string is an object. The number 12 is an
> object, the string “Hello, world” is an object, a list is an object that can hold other objects, and so on.
> You’ve been using objects all along and may not even realize it.

# Inheritance

> Inheritance allows us to define a class that inherits all the methods and properties from another class.
> Parent class is the class being inherited from, also called base class.
> Child class is the class that inherits from another class, also called derived class.

## Polymorphism

...

## Encapsulation

...

## Data Abstraction

...

## Create a Class

> To create a class, use the keyword `class`

```python
class MyClass:
```

## Create Object

Now we can use the class named `MyClass` to create objects:

```python
my_object = MyClass()
```

### Class Objects (more info)

> Class objects support two kinds of operations: attribute references and instantiation.
>
> Attribute references use the standard syntax used for all attribute references in Python: `obj.name`.

So, if the class definition looked like this:

```python
class MyClass:
    """A simple example class"""
    i = 12345

    def f(self):
        return 'hello world'
```

> then `MyClass.i` and `MyClass.f` are valid attribute references, returning an `integer` and a `function object`.
>
> Class attributes can also be assigned to, so you can change the value of `MyClass.i` by assignment.
>
> Class instantiation uses function notation. Just pretend that the class object is a parameterless function that
> returns a new instance of the class.

For example assuming the above class:

```python
x = MyClass()
```

creates a new instance of the class and assigns this object to the local variable `x`.

> **attribute:** (attribute names: data attributes and methods.) By the way, I use the word attribute for any name
> following a dot.

```python
x.i = 11
```

> in the expression `z.real`, `real` is an attribute of the object `z`. Strictly speaking, references to names in
> modules are
> attribute references: in the expression `modname.funcname`, `modname` is a module object and `funcname` is an
> attribute of it.
>
> In this case there happens to be a straightforward mapping between the module’s attributes and
> the global names defined in the module: they share the same `namespace`!
>
> Attributes may be read-only or writable. In the latter case, assignment to attributes is possible.
>
> Module attributes are writable: you can write `modname.the_answer = 42`. Writable attributes may also be deleted with
> the `del` statement.
>
> For example, `del modname.the_answer` will remove the attribute `the_answer` from the object named by `modname`.
>
> The instantiation operation (“calling” a class object) creates an empty object. Many classes like to create objects
>
> with instances customized to a specific initial state. Therefore, a class may define a special method
> named` __init__()`.

## The `__init__()` Function

> Examples above are classes and objects in their simplest form, and are not really useful in real life applications.
>
> To understand the meaning of classes we have to understand the built-in `__init__()` function.
>
> All classes have a function called `__init__()`, which is always executed when the class is being initiated.
>
> Use the `__init__()` function to assign values to object properties, or other operations that are necessary to do
> when the object is being created.

Create a class named `Dog`, use the `__init__()` function to assign value for `name`:

```python
class Dog:
    kind = 'husky'  # (Class Variable / Class Attribute) shared by all instances. Similar global variable.

    # never define list as Class attribute, define it as Instance Variable
    eg_list = [1, 2, 3]

    def __init__(self, name):
        self.name = name  # (Instance Variable / Instance Attribute) unique to each instance.


dog1 = Dog('Fido')
dog2 = Dog('Happy')

dog1.kind  # shared by all dogs
dog2.kind  # shared by all dogs

dog1.name  # unique to dog1
dog2.name  # unique to dog2

dog1.owner = 'Lucas'  # create an instance attribute on runtime
```

> **Note:** The `__init__()` function is called automatically every time the class is being used to create a new object.

## The `__str__()` Function

> The `__str__()` function controls what should be returned when the class object is represented as a string.
>
> If the `__str__()` function is not set, the string representation of the object is returned.

The string representation of an object WITHOUT the `__str__()` function:

```python
class Person:

    def __init__(self, name, age):
        self.name = name
        self.age = age


p1 = Person("John", 36)
print(p1)
```

The string representation of an object WITH the `__str__()` function:

```python
class Person:

    def __init__(self, name, age):
        self.name = name
        self.age = age

    def __str__(self):
        return f"{self.name}({self.age})"


p1 = Person("John", 36)
print(p1)
```

## `Self` Parameter

> The `self` parameter is a reference to the current instance of the class, and is used to access variables that
> belongs to the class.
>
> It does not have to be named self , you can call it whatever you like, but it has to be the first parameter of any
> function in the class.

Use the words `any_name` and `abc` instead of `self`:

```python
class Person:

    def __init__(any_name, namee, age):
        any_name.name = namee
        any_name.age = age

    def myfunc(abc):
        print("Hello my name is " + abc.name)


p1 = Person("John", 36)
p1.myfunc()


class Person:

    def __init__(self, name, age):
        self.name = name
        self.age = age

    def myfunc(self):
        print("Hello my name is " + self.name)


p1 = Person("John", 36)
p1.myfunc()
```

## Modify Object Properties

> You can modify properties on objects like this.

Set the `age` of `p1` to 40:

```python
p1.age = 40
```

## Delete Object Properties

> You can delete properties on objects by using the `del` keyword.

Delete the age property from the p1 object:

```python
del p1.age
```

## Delete Objects

> You can delete objects by using the `del` keyword.

Delete the p1 object:

```python
del p1
```

## Pass Statement

> class definitions cannot be empty, but if you for some reason have a class definition with no content,
> put in the `pass` statement to avoid getting an error.

```python
class Person:
    pass
```

## Inheritance

> To create a class that inherits the functionality from another class, send the parent class as a parameter when.

creating the child class:

```python
class Person:

    def __init__(self, f_name, l_name):
        self.first_name = f_name
        self.last_name = l_name

    def print_name(self):
        print(self.first_name, self.last_name)
```

Use the Person class to create an object, and then execute the `print_name` method:

```python
x = Person("John", "Doe")
x.print_name()


class Student(Person):
    pass
```

> Now the Student class has the same properties and methods as the Person class.

```python
x = Student("Mike", "Olsen")
x.print_name()
```

> When you add the` __init__()` function, the child class will no longer inherit the parent's `__init__()` function.

```python
class Student(Person):

    def __init__(self, f_name, l_name):
        pass
```

## Add properties

> To keep the inheritance of the parent's `__init__()` function, add a call to the parent's` __init__()` function:

```python
class Student(Person):

    def __init__(self, f_name, l_name):
        Person.__init__(self, f_name, l_name)


help(Student)  # Method Resolution
```

### The `super()` Function

> Python also has a `super()` function that will make the child class inherit all the methods and properties from
> its parent.
>
> By using the `super()` function, you do not have to use the name of the parent element, it will automatically inherit
> the methods and properties from its parent.

```python
class Student(Person):

    def __init__(self, f_name, l_name):
        super().__init__(f_name, l_name)
```

> In the example below, the year 2019 should be a variable, and passed into the Student class when creating student
> objects. To do so, add another parameter in the` __init__()` function:

```python
class Student(Person):

    def __init__(self, f_name, l_name, year):
        super().__init__(f_name, l_name)
        self.graduation_year = year


x = Student("Mike", "Olsen", 2019)
```

## Add Methods

> If you add a method in the child class with the same name as a function in the parent class, the inheritance
> of the parent method will be overridden.

```python
class Student(Person):

    def __init__(self, f_name, l_name, year):
        super().__init__(f_name, l_name)
        self.graduation_year = year

        def welcome(self):
            print("Welcome", self.first_name, self.last_name, "to the class of", self.graduation_year)

```

## Multiple Inheritance

> Python supports a form of multiple inheritance as well. A class definition with multiple base classes looks like this:

```python
class DerivedClassName(Person, Person2, Person3):
    pass
```

> For most purposes, in the simplest cases, you can think of the search for attributes inherited from a parent class
> as depth-first, left-to-right, not searching twice in the same class where there is an overlap in the hierarchy.
>
> Thus, if an attribute is not found in `DerivedClassName`, it is searched for in `Person`, then (recursively) in the
>
> base classes of `Person2`, and if it was not found there, it was searched for in `Person3`, and so on.

## Polymorphism

```python
class Shape:  # Abstract Class

    def __init__(self, kind):
        self.kind = kind

    def area(self):
        raise NotImplementedError('All children of shape class should redefine the area')


class Circle(Shape):
    pi = 3.14

    def __init__(self, radius):
        super().__init__('circle')
        self.radius = radius

    def area(self):  # Override
        return self.pi * (self.radius ** 2)


class Square(Shape):

    def __init__(self, side_length):
        super().__init__('square')
        self.side_length = side_length

    def area(self):  # Override
        return self.side_length ** 2

    def show_area(get_shape):
        print(get_shape.area())


square = Square(10)
circle1 = Circle(10)
circle2 = Circle(4)

for shape in [square, circle1, circle2]:
    show_area(shape)
```

## Magic method or Dunder method

```python
class Square:

    def __init__(self, side_length):  # Magic method
        self.side_length = side_length

    def __len__(self):  # Magic method
        return 4 * self.side_length

    def __del__(self):  # Magic method
        print(f'Square with {self.side_length} is deleted.')


eg_square = Square(10)
print(eg_square)
```