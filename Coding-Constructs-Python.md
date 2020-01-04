Python, like C#, is an **object oriented** language, although there are a lot of syntactical differences. The first you will notice is that, where C# uses a lot of keywords, semi-colons, brackets and braces to structure its code, Python does not. instead, it uses [**indentation**](Glossary#indentation) to control the flow of code.

1. Statements in python are declared on a single line. There is no ending character (such as a semi-colon)
1. There is no 'starting' method for a python program. You simply start writing the code in a file with a **py** extension
1. Comments start with a **#** followed by a space
1. Variables do not need to have their type declared or a variable keyword used (index = 0)
1. Methods are declared using the **def** keyword 
1. Methods must be declared in your file **before** the code that uses them
1. The contents of a class or method are determined by the indentation. Once you stop indenting, the method or class is assumed to be complete

### Example
```python
def addNumber(x, y):
  result = x + y
  return result

# main starting point
print("Welcome to this example of Python!")

print(addNumber(10,20))
```

## Conditional Checks

[Conditional Checks](Coding-Constructs-Python-Conditional-Checks)

## Number Ranges

[For Loop](Coding-Constructs-Python-ForLoop)

## Mathematical Operations

[Arithmetic](Coding-Constructs-Python-Maths-Arithmetic)

## Conditional Maths

[Conditional Maths](Coding-Constructs-Python-Conditional-Mathematics)