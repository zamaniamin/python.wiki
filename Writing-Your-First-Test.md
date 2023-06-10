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
Before you dive into writing tests, you’ll want to first make a couple of decisions:

1. What do you want to test?
2. Are you writing a unit test or an integration test?

Then the structure of a test should loosely follow this workflow:

1. Create your inputs
2. Execute the code being tested, capturing the output
3. Compare the output with an expected result

For this application, you’re testing `sum()`. There are many behaviors in `sum()` you could check, such as:


* Can it sum a list of whole numbers (integers)?
* Can it sum a tuple or set?
* Can it sum a list of floats?
* What happens when you provide it with a bad value, such as a single integer or a string?
* What happens when one of the values is negative?

The most simple test would be a list of integers. Create a file, `test.py` with the following Python code:
```python
import unittest

from my_sum import sum


class TestSum(unittest.TestCase):
    def test_list_int(self):
        """
        Test that it can sum a list of integers
        """
        data = [1, 2, 3]
        result = sum(data)
        self.assertEqual(result, 6)

if __name__ == '__main__':
    unittest.main()

```
This code example:
1. Imports `sum()` from the `my_sum` package you created
2. Defines a new test case class called `TestSum`, which inherits from `unittest.TestCase`
3. Defines a test method, `.test_list_int()`, to test a list of integers. The method `.test_list_int()` will:
* Declare a variable `data` with a list of numbers `[1, 2, 3]`
* Assign the result of `my_sum.sum(data)` to a `result` variable
* Assert that the value of `result` equals `6` by using the `.assertEqual()` method on the `unittest.TestCase` class
4. Defines a command-line entry point, which runs the `unittest` test-runner `.main()`

If you’re unsure what self is or how `.assertEqual()` is defined, you can brush up on your object-oriented programming with [Python 3 Object-Oriented Programming](https://realpython.com/python3-object-oriented-programming/).

# How to Write Assertions
The last step of writing a test is to validate the output against a known response. This is known as an `assertion`. There are some general best practices around how to write `assertions`:
* Make sure tests are repeatable and run your test multiple times to make sure it gives the same result every time
* Try and assert results that relate to your input data, such as checking that the result is the actual sum of values in the sum() example
`unittest` comes with lots of methods to assert on the values, types, and existence of variables. Here are some of the most commonly used methods:
```python
--------------------------------------------------------
# Method                           Equivalent to
--------------------------------------------------------
.assertEqual(a, b)                 a == b
.assertTrue(x)                     bool(x) is True
.assertFalse(x)                    bool(x) is False
.assertIs(a, b)                    a is b
.assertIsNone(x)                   x is None
.assertIn(a, b)                    a in b
.assertIsInstance(a, b)            isinstance(a, b)
```
`.assertIs()`, `.assertIsNone()`, `.assertIn()`, and `.assertIsInstance()` all have opposite methods, named `.assertIsNot()`, and so forth.

# Side Effects

When you’re writing tests, it’s often not as simple as looking at the return value of a function. Often, executing a piece of code will alter other things in the environment, such as the attribute of a class, a file on the filesystem, or a value in a database. These are known as side effects and are an important part of testing. Decide if the side effect is being tested before including it in your list of assertions.

If you find that the unit of code you want to test has lots of side effects, you might be breaking the [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_responsibility_principle). Breaking the Single Responsibility Principle means the piece of code is doing too many things and would be better off being refactored. Following the Single Responsibility Principle is a great way to design code that it is easy to write repeatable and simple unit tests for, and ultimately, reliable applications.
***
From [realpython.com](https://realpython.com/python-testing/#writing-your-first-test)