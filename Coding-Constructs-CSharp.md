# C# (CSharp)

C# (Pronounced C Sharp) is an **object oriented** language. That is to say, you can place code inside of an object called a 'class' and that code then belongs to that class and can only be used within the context of that class. Here's some initial concepts to understand:

1. Statements in C# are always ended with a semi-colon **;**
1. To create an instance of the class, you can use the **new** keyword. 
1. The contents of a class are surrounded by curly braces **{** **}**
1. Contents can be [fields](/agiletea/wiki/Coding-Constructs-Variables), [properties](/agiletea/wiki/Coding-Constructs-Properties) or [methods](/agiletea/wiki/Coding-Constructs-Methods) to name a few
1. Contents of a class are referred to as its **[members](/agiletea/wiki/Coding-Constructs-Members)**
1. To be able to create an instance of the class, you need to make it **public**
1. To be able to access the members of a class, these also need to be **public**
1. You can write a comment in your code by using **//** at the beginning of the line


### Example
```C#
public class Person
{
   public string FirstNames;
   public string LastName;
}

// to then create an instance of this class:
Person personInstance = new Person();
// to set the members of the new instance:
personInstance.FirstNames = "Ada"
personInstance.LastName = "Lovelace";
```

## Conditional Checks

[Conditional Checks](Coding-Constructs-CSharp-Conditional-Checks)

## Number Ranges

[For Loop](Coding-Constructs-CSharp-ForLoop)

## Mathematical Operations

[Arithmetic](Coding-Constructs-CSharp-Maths-Arithmetic)

## Conditional Maths

[Conditional Maths](Coding-Constructs-CSharp-Conditional-Mathematics)