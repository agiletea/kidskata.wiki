## Getting Started

Make sure you have followed the general [Getting Started](getting-started) instructions to ensure you have the following pre-requisites:

1. <a href="https://code.visualstudio.com/download" target="_blank">https://code.visualstudio.com/download</a>
1. <a href="https://dotnet.microsoft.com/download" target="_blank">Dotnet Core SDK</a>

You will need to ensure you have the C# debugger extension installed in VSCode as well
(Debug -> Install Additional Debuggers -> C#)

Download the Pets Name starter project:

For Windows, download from [here](https://github.com/agiletea/kidskata-petsname-csharp/archive/v1.1.zip)

For Mac/Linux, download from [here](https://github.com/agiletea/kidskata-petsname-csharp/archive/v1.1.tar.gz)

Unpack your download and navigate to it from within VS Code (**Open folder..**)

Hit F5 to test you have setup everything correctly. You should see the following output in the Debug Console:

![PetsName-Debug-Console-CSharp-Start](https://user-images.githubusercontent.com/28705512/71778599-ef5b3f80-2fa7-11ea-860a-fb9973d019ff.png)

To get back to your project code, in VS Code, click on the **Explorer** icon

![VSCode-Explorer-Icon](https://user-images.githubusercontent.com/28705512/71778805-62fe4c00-2faa-11ea-8906-3054dcb432b4.png)

## Step 1

This step will introduce you to the concept of an [**array**](Coding-Constructs-CSharp-Arrays). 
Open **Program.cs** from the folder view. Locate the part of the code that says **start your code here**
```csharp
static void SelectPetsName()
{
      // start your code here
      PrintLine();
}
```
Position the cursor after the 'start your code here' comment and press ENTER to create a new line. The cursor should be above the 'PrintLine();' statement.
Write the code satisfy the following requirements:
1. An array of strings representing the following pet names:
   "Chipper", "Buddy", "Rusty", "Jeff", "Socrates", "Darwin"
1. Try printing out different names from the array by referencing its [**index**](Coding-Constructs-CSharp-Arrays#Index)

Press 'F5' when you're done and your output in the debug console should look like this if you, for example, printed out the 2nd name in the array:

```
Welcome to the Petsname Selector App!
Buddy
Program has completed.
```

**HINTS**
Have a look at the [**array example**](Coding-Constructs-CSharp-Arrays#array-length). 

## Step 2
We now have our array of pet names working so then next step is to create a random index in order to pick the chosen pet's name!

You will be editing the code you have written previously but remove any code you have written to print out any pet names.

**HINTS**
- You will need to use the [**Random** generator construct](Coding-Constructs-CSharp-Random)
- Don't forget that you need to create a random number between 0 and 5, assuming you have kept the array number to 6, as items in arrays use a [zero-based index](Coding-Constructs-CSharp-Arrays#Zero-Based-Index). Rather than using the number 5, is there a way you can use the [length of the array](Coding-Constructs-CSharp-Arrays#Array-Length) instead?

Your output should look similar to the following:
```
The selected pet name is <One of the names from the list>
```

## Finished?
If you have completed the project, or get completely stuck, and would like to view the completed code, you can download it from here:

- [For Windows Users](https://github.com/agiletea/kidskata-petsname-csharp/archive/Completed.zip)
- [For Mac/Linux Users](https://github.com/agiletea/kidskata-petsname-csharp/archive/Completed.tar.gz)