Let’s bring together what you’ve learned so far and, instead of testing the built-in `sum()` function, test a simple implementation of the same requirement. 

Create a new project folder and, inside that, create a new folder called my_sum. Inside my_sum, create an empty file called `__init__.py`.
> Creating the `__init__.py` file means that the my_sum folder can be imported as a module from the parent directory.

Your project folder should look like this:
```directory
project/
│
└── my_sum/
    └── __init__.py
```

Open up `my_sum/__init__.py` and create a new function called `sum()`, which takes an **iterable (a list, tuple, or set)** and adds the values together:

```python
def sum(arg):
    total = 0
    for val in arg:
        total += val
    return total
```

This code example creates a variable called `total`, iterates over all the values in `arg`, and adds them to `total`. It then returns the result once the iterable has been exhausted.

# Where to Write the Test
To get started writing tests, you can simply create a file called test.py, which will contain your first test case. Because the file will need to be able to import your application to be able to test it, you want to place test.py above the package folder, so your directory tree will look something like this:
```
project/
│
├── my_sum/
│   └── __init__.py
|
└── test.py
```
You’ll find that, as you add more and more tests, your single file will become cluttered and hard to maintain, so you can create a folder called tests/ and split the tests into multiple files. It is convention to ensure each file starts with test_ so all test runners will assume that Python file contains tests to be executed. Some very large projects split tests into more sub-directories based on their purpose or usage.

> ### Note: What if your application is a single script?
>
> You can import any attributes of the script, such as classes, functions, and variables by using the built-in `__import__()` function. Instead of from my_sum import sum, you can write the following:
```python 
target = __import__("my_sum.py")
sum = target.sum
```
> The benefit of using `__import__()` is that you don’t have to turn your project folder into a package, and you can specify the file name. This is also useful if your filename collides with any standard library packages. For example, `math.py` would collide with the `math` module.

# How to Structure a Simple Test

***
From [realpython.com](https://realpython.com/python-testing/#writing-your-first-test)