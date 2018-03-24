To keep our code across repositories consistent, we will be enforcing a style guide on all code commits. This covers things from how to comment your methods, how to indent your code, and proper ways to call functions.

To automatically test your code's checkstyle against these rules, you can install `pycodestyle` from pip with `pip install pycodestyle`, and then run `pycodestyle name_of_file` to find errors in the checkstyle of your code. 

## Tabs or Spaces
To indent your code, use *tabs*.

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
To keep our code readable, we need to keep the number of functions that we nest to a minimum. This means that, instead of structuring your code like this:
```python
some_function(some_other_function(), some_other_function())
```
save the values of the intermediate functions to variables, and call the main function using the saved values. E.g.
```python
x, y = some_other_function(), some_other_function()
some_function(x, y)
```
To this end, we will not allow any functions to be nested.