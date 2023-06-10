Now that you’ve created the first test, you want to execute it. Sure, you know it’s going to pass, but before you create more complex tests, you should check that you can execute the tests successfully.
# Executing Test Runners

The Python application that executes your test code, checks the assertions, and gives you test results in your console is called the **_test runner_**.
At the bottom of `test.py`, you added this small snippet of code:
```python
if __name__ == '__main__':
    unittest.main()
```
This is a command line entry point. It means that if you execute the script alone by running python `test.py` at the command line, it will call `unittest.main()`. This executes the test runner by discovering all classes in this file that inherit from `unittest.TestCase`.

This is one of many ways to execute the `unittest` test runner. When you have a single test file named `test.py`, calling `python test.py` is a great way to get started.

Another way is using the **_unittest command line_**. Try this:
```shell
$ python -m unittest test
```
This will execute the same test module (called test) via the command line.

***

From [realpython.com](https://realpython.com/python-testing/#executing-your-first-test)