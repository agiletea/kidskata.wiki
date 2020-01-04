## Getting Started

Make sure you have followed the general [Getting Started](getting-started) instructions to ensure you have the following pre-requisites:

1. <a href="https://code.visualstudio.com/download" target="_blank">https://code.visualstudio.com/download</a>
1. <a href="https://dotnet.microsoft.com/download" target="_blank">Dotnet Core SDK</a>

You will need to ensure you have the C# debugger extension installed in VSCode as well
(Debug -> Install Additional Debuggers -> C#)

Download the FizzBuzz starter project:

For Windows, download from [here](https://github.com/agiletea/kidskata-csharp/archive/v1.0.zip)

For Mac/Linux, download from [here](https://github.com/agiletea/kidskata-csharp/archive/v1.0.tar.gz)

Unpack your download and navigate to it from within VS Code (**Open folder..**)

Hit F5 to test you have setup everything correctly. You should see the following console:

![VSCode-FizzBuzz-Console-Output-Start](https://user-images.githubusercontent.com/28705512/71558783-a870c580-2a4e-11ea-80e2-170477b95b1b.png)

To get back to your project code, in VS Code, click on the **Explorer** icon

![VSCode-Explorer-Icon](https://user-images.githubusercontent.com/28705512/71559058-93e1fc80-2a51-11ea-8255-d4c879825889.png)

## Step 1 - Print numbers from 1 to 20

This step will introduce you to the concept of a [**for loop**](Coding-Constructs-CSharp-ForLoop). The starter code is already setup to allow the user to input a start number and an end number.
Open **Program.cs** from the folder view. Locate the part of the code that says **START here!**
```csharp
static void PrintNumberRange(int startNumber, int endNumber)
{
      // START here!            
}
```
Position the cursor after the 'START here!' comment and press ENTER to create a new line. The cursor should still be inside the closing curly bracket '}'.
Write the code satisfy the following requirements:
1. A for loop that starts at the startNumber, ends at the end number.
1. For each iteration of the loop print the current number and then print a space.

Press 'F5' when you're done and your output should look like this if you enter 1 for the start number and 20 for the end number:

![VSCode-FizzBuzz-Step1-Completed-Console](https://user-images.githubusercontent.com/28705512/71559096-fcc97480-2a51-11ea-9939-87f800c50052.png)



**HINTS**
Have a look at the [**for loop example**](Coding-Constructs-CSharp-ForLoop). Note that in this instance, x is the startNumber and y is the endNumber. 

## Step 2
We now have our for loop working so then next step is to replace every number that is a multiple of 3 with the word 'fizz'!

You will be editing the code you have written previously but, instead of always printing a number you need to add some conditional logic.

**HINTS**
- You will need to use an if/else conditional check - see [here](Coding-Constructs-CSharp-Conditional-Checks)
- Don't forget that the code you want to be executed needs to go **inside** the curly braces, i.e.
 ```
if (CONDITION)
{
  // execute this code
}
else
{
  // execute this code instead
}
```
- You need to look out for numbers where, when divided by 3, gives a remainder of 0 - see [here](Coding-Constructs-CSharp-Maths-Arithmetic#modulus-remainder)

Your output should look similar to the following:
```
1 2 fizz 4 5 fizz 7 8 fizz 5 11 fizz 13 14 15 16 17 fizz 19 20
```

## Step 3

The final stage in FizzBuzz is to amend your code to also check for any number that is a multiple of **5** and to print he word "buzz" instead of that number. If the number is a multiple of both 3 and 5, then you should print out "fizzbuzz" instead.

Your final output should look like this:
```
1 2 lucky 4 buzz fizz 7 8 fizz buzz 11 fizz lucky 14 fizzbuzz 16 17 fizz 19 buzz
```

**HINTS**
- You will make good use of the [if....else if....else construct](Coding-Constructs-CSharp-Conditional-Checks#else-if) for this stage!

## Finished?
If you have completed the project, or get completely stuck, and would like to view the completed code, you can download it from here:

- [For Windows Users](https://github.com/agiletea/kidskata-csharp/archive/Completed.zip)
- [For Mac/Linux Users](https://github.com/agiletea/kidskata-csharp/archive/Completed.tar.gz)