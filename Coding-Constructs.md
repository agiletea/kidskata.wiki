This is where you to come to learn how to do different things in code. From looping through number ranges, to finding out if a word contains certain characters and everything in between! Code is what we call the text used to write a program. Code can be written in different languages (although you don't usually mix languages in the same program). Most coding languages work though a combination of the following concepts:

## Statements
Statements are the instructions within a program, i.e. 
1. Create a number and set it to 1
1. Add 1 to that number
1. Print the result
Some languages, like C#, expect all statements to end with a semi-colon (**;**)

## Keywords
Code would be difficult for computers to understand if we wrote them in our native language as above. Every language has its own set of keywords that allow it to tell the computer **exactly** what certain statements mean, i.e
1. var number = 1
1. number = number + 1
1. Write(number)

## Variables
Variables allow a program to 'store' a value in a place so that you can use it later. It's a bit like the M+, MR buttons on a calculator, except you can create as many as you want to give them helpful names!
1. var number = 1
1. var greeting = "Hello World!"

Some language are not worried what sort of value you are storing, whereas others need to know what you i.e. is it a number, some text, maybe a date etc. The latter are know as **strongly-typed** languages and use keywords to indicate what sort of value a variable is, i.e. **int** is a whole number (integer), **string** is a piece of text etc.
1. int number = 1
1. string greeting = "Hello World!"
1. decimal = 1.5

## Methods
Methods are functions that perform a set of instructions. They can take input, and return a result. They can be 'called' by other parts of your program so are good if you want to do the same thing lots of times and possibly in different areas of your program.
```
AddOne(int inputNumber) returns int
{
  int result = inputNumber + 1;
  return result;
}
```

Some languages are more like a list of instructions, whereas other languages use a more structured approach to group together different parts and functions of a program. These are called **object-oriented** (OO) languages and what we mostly use here at Kids Kata. This brings together the concepts of coding both the organisation of the program as well as the functional aspects. There are some basic concepts of OO Programming worth understanding to help you with the exercises.

Click on the language below to see the coding constructs for that particular language.

[C# (CSharp)](/Coding-Constructs/CSharp)