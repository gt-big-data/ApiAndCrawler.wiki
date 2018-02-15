To keep our code across repositories consistent, we will be enforcing a style guide on all code commits. This covers things from how to comment your methods, how to indent your code, and proper ways to call functions.

## Tabs or Spaces
To indent your code, use tabs.

## Comments
If you are making a new method, please document it, both in the Wiki and with comments! We will be using the [PEP 257 standard](https://www.python.org/dev/peps/pep-0257/). An example of a proper comment is as shown below:
```python
def newFunction(param1, param2, param3):
   """<Message about what the function does>
   
   Keyword Arguments:
   param1 -- <Type of parameter, and what it is>
   param2 -- <Type of parameter, and what it is>
   """
   ...
   ...
```

Replace the text between `<>` with whatever is applicable to your function.

## Nested Functions
To keep our code readable, we need to keep 