### Built-in Data Types
> In programming, data type is an important concept.
> Variables can store data of different types, and different types can do different things.

> Python has the following data types built-in by default, in these categories:

# Text Type:	    str
# Numeric Types:	int, float, complex
# Sequence Types:	list, tuple, range (also String)
# Mapping Type:	    dict
# Set Types:	    set, frozenset
# Boolean Type:	    bool
# Binary Types:	    bytes, bytearray, memoryview
# None Type:	    NoneType

# __ Getting the Data Type __
# You can get the data type of any object by using the type() function:
# Print the data type of the variable x:

x = 5
print(type(x))

# __ Setting the Data Type __
# In Python, the data type is set when you assign a value to a variable:

x00 = "Hello World"  # str
x01 = 20  # int
x02 = 20.5  # float
x03 = 1j  # complex
x04 = ["apple", "banana", "cherry"]  # list
x05 = ("apple", "banana", "cherry")  # tuple
x06 = range(6)  # range
x07 = {"name": "John", "age": 36}  # dict
x08 = {"apple", "banana", "cherry"}  # set
x09 = frozenset({"apple", "banana", "cherry"})  # frozenset
x10 = True  # bool
x11 = b"Hello"  # bytes
x12 = bytearray(5)  # bytearray
x13 = memoryview(bytes(5))  # memoryview
x14 = None  # NoneType

# __ Setting the Specific Data Type __
# If you want to specify the data type, you can use the following constructor functions:

x15 = str("Hello World")  # str
x16 = int(20)  # int
x17 = float(20.5)  # float
x18 = complex(1j)  # complex
x19 = list(("apple", "banana", "cherry"))  # list
x20 = tuple(("apple", "banana", "cherry"))  # tuple
x21 = range(6)  # range
x22 = dict(name="John", age=36)  # dict
x23 = set(("apple", "banana", "cherry"))  # set
x24 = frozenset(("apple", "banana", "cherry"))  # frozenset
x25 = bool(5)  # bool
x26 = bytes(5)  # bytes
x27 = bytearray(5)  # bytearray
x28 = memoryview(bytes(5))  # memoryview

# __ Collections __
"""
در زبان پایتون ما چهار نوع آرایه داریم که به Python Collections شناخته میشن.
Python Collections (Arrays)
    There are four collection data types in the Python programming language:
        - List is a collection which is ordered and changeable. Allows duplicate members.
        - Tuple is a collection which is ordered and unchangeable. Allows duplicate members.
        - Set is a collection which is unordered, unchangeable*, and unindexed. No duplicate members.
        - Dictionary is a collection which is ordered** and changeable. No duplicate members.

When choosing a collection type, it is useful to understand the properties of that type. Choosing the right type for 
a particular data set could mean retention of meaning, and, it could mean an increase in efficiency or security.
"""

# __ Immutable Datatypes __
# Boolean / Int / Float / Strings / Tuples  / Complex / Frozenset

# __ Mutable Datatypes __
# List / Dict / Set

# __ Iterable Objects __
# آبجکت های پیمایش پذیر در پایتون
# این پیمایشکردن با استفاده از حلقه ها صورت میگیره
# Lists / Tuples / Dictionaries / Strings / Sets
