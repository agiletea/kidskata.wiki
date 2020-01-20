Occasionally you may need to either generate a random number, or select a random item from a collection of items. Computers are notoriously predictable which is a problem for picking a random selection, but there are ways to create a pseudo random generator which, for most purposes, suits out needs.

To create a random number, you must first create an instance of the **Random** class:
```csharp
var randomGenerator = new Random();
```

If you need a random whole number you can simply call the **Next()** method:
```csharp
   var randomGenerator = new Random();
   var randomNumber = randomGenerator.Next();
   PrintNumber(randomNumber);
   PrintLine();
   // can output any number between 0 and 2147483647
```

Often you want to limit the range of a random number, For instance, to mimic a die roll, you only want numbers 1 to 6. This can be achieved by using an [overloaded](Glossary#Overloaded) version of the **Next** method. Note that numbers produce will be LESS THAN the upper limit so, in order to allow 6 to appear, you need to set the upper limit to **7**:
```csharp
var randomGenerator = new Random();
var randomNumber = randomGenerator.Next(1, 7);
PrintNumber(randomNumber);
PrintLine();
```