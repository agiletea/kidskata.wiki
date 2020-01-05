An array in coding is a bit like a list but you can have more than one dimension so it offers a little more that a basic list. In its one dimensional form, a C# array is indicated by using square brackets, **[]**. You can have an array of any type (such as integers, strings, decimals). If you have a short array and you know its contents, you can declare it as follows:
```
int[] arrayOfNumbers = { 1, 4, 7, 19, 22, 34 };
```
If you know the size of the array but it's long or you need to assign the values later in your code, you can declare the array as follows:
```
string[] arrayOfStrings = new string[10];
```
### Index
When referring to arrays in code, you access an item in an array (known as an element) by using its **index**. A bit like an index in a book, the index is a number that leads you direct to the element.

### Zero Based Index
To access an elements in an array you need to remember that all collections in C# ,(arrays, lists etc.) use a **zero based index**. That is to say the index of the first element is **zero**, not 1. You use the same squared brackets to reference an element at a particular index:
```
string[] names = { "Bob", "Sue", "Dave", "Alice" };
var firstName = names[0]; // returns "Bob"
var lastName = names[3]; // returns "Alice"
var outOfRange = names[4]; // this will throw an error
```

### Array Length
Sometimes you may not know how many items are in an array so it's difficult to know what the range of indices are. In CSharp, any array has a [member](Glossary#member) property called **Length** that you can use to find out how many items are in that array. Remember though that the length of an array will return a number that is one higher than the index of the last item because of the zero based index:
```
string[] names = { "Bob", "Sue", "Dave", "Alice" };
var firstName = names[0]; // returns "Bob"
var lastName = names[names.Length-1]; // returns "Alice"
var outOfRange = names[names.Length]; // this will throw an error
```
