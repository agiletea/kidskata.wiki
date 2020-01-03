This is where you to come to learn how to do different things in code. From looping through number ranges, to finding out if a word contains certain characters and everything in between! Code is what we call the text used to write a program. Code can be written in different languages (although you don't usually mix languages in the same program). Most coding languages work though a combination of the following concepts:

### Statements
Statements are the instructions within a program, i.e. 
1. Create a number and set it to 1
1. Add 1 to that number
1. Print the result
Some languages, like C#, expect all statements to end with a semi-colon (**;**). Others, such as Python, do not (the statement finishes with a new line)

### Comments
Sometimes a developer needs to provide a short explanation about some code they have written and it's often better to have these 'comments' inline with the code rather than in a separate document. To do this, most programming languages support comments through a 'start' character or characters. 
Some use a double forward slash **//**
Others use the hash sign **#**

### Keywords
Code would be difficult for computers to understand if we wrote them in our native language as above. Every coding language has its own set of keywords that allow it to tell the computer **exactly** what certain statements mean, i.e
1. var number = 1
1. number = number + 1
1. Write(number)

### Variables
Variables allow a program to 'store' a value in a place so that you can use it later. It's a bit like the M+, MR buttons on a calculator, except you can create as many as you want to give them helpful names! When you write a statement to create a variable it is known as a **declaration** - i.e. you declare a number variable to be the value 1.

#### Examples (CSharp)
```csharp
var number = 1;
var greeting = "Hello World!";
```

#### Examples (Python)
```python
number = 1
greeting = "Hello World!"
```
Some language are not worried what sort of value you are storing, whereas others need to know i.e. is it a number, some text, maybe a date etc. The latter are know as **strongly-typed** languages and use keywords to indicate what sort of value a variable is, i.e. for some languages, **int** is a whole number (integer), **string** is a piece of text etc.
1. int number = 1;
1. string greeting = "Hello World!";
1. decimal = 1.5;

### Methods
Methods are functions that perform a set of instructions. They can take input, and return a result. They can be 'called' by other parts of your program so are good if you want to do the same thing lots of times and possibly in different areas of your program. Some languages insist you declare what type of result the method will return (although a method may not return anything). In the CSharp example below, **AddOne** takes an integer as a parameter and returns an integer as a result.
```
int AddOne(int inputNumber)
{
  int result = inputNumber + 1;
  return result;
}
```

### Parameters
Parameters are input variables for methods. In the above code, **inputNumber** is the input parameter for the method, **AddOne**

## Object Oriented Languages
Some languages are more like a list of instructions, whereas other languages use a more structured approach to group together different parts and functions of a program. These are called **object-oriented** (OO) languages and what we mostly use here at Kids Kata. This brings together the concepts of coding both the organisation of the program as well as the functional aspects. There are some basic concepts of OO Programming worth understanding to help you with the exercises.

### Classes
These are used to group together bits of information as well as functionality. In other words, a class can contain both variables and methods. The items within a class are often enclosed within a pair of keywords or, more commonly, two curly braces:
```
class Person
{
  string firstnames;
  string lastname;

  // here is a method that prints out the firstnames and lastname variables with a space in between
  string printName()
  {
    var fullname = firstnames + " " + lastname;

    // Assume 'Print' is another method that writes the input (text) to the screen
    Print(fullname);
  }
}
```

### Fields
Variables that are create inside a method (often for temporary use) are called variables, but those that are declared in the class **outside** of a method are called **fields**. In the above example, firstnames and lastname are fields, whereas fullname is a variable. Note that the fields need declared by their type (string).

### Instances
Classes are used to allow you to create an **instance** of that class. This encourages re-use of the same code and is an important part of learning to code. Most OO languages use the keyword **new** to create an instance of a class. A lot use brackets as well when creating instance:

```
// create two instances of the Person class
var personA = new Person();
var personB = new Person()
```


Click on the language below to see the coding constructs for that particular language.

[C# (CSharp)](/Coding-Constructs/CSharp)