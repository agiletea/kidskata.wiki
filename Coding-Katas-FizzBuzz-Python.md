## Getting Started

Make sure you have followed the general [Getting Started](getting-started) instructions to ensure you have the following pre-requisites:

1. <a href="https://code.visualstudio.com/download" target="_blank">https://code.visualstudio.com/download</a>
2. The Python engine (https://www.python.org/downloads/)

You will need to ensure you have the Python extension installed in VSCode as well
(Debug -> Install Additional Debuggers -> 'Python'):

![VSCode-Extensions-Python](https://user-images.githubusercontent.com/28705512/71734763-8b6c3600-2e44-11ea-8226-9221783fbc69.png)

Download the FizzBuzz starter project:

For Windows, download from [here](https://github.com/agiletea/kidskata-python/archive/v1.0.zip)

For Mac/Linux, download from [here](https://github.com/agiletea/kidskata-python/archive/v1.0.tar.gz)

Unpack your download and navigate to it from within VS Code (**Open folder..**)

Hit F5 to test you have setup everything correctly. You should see the following text output in the Terminal window (at the bottom):

Welcome to FizzBuzz!
Program completed. Press any key to exit

![VSCode-Terminal-Python-Output](https://user-images.githubusercontent.com/28705512/71734945-003f7000-2e45-11ea-8643-8f49f884c637.png)

To get back to your project code, in VS Code, click on the **Explorer** icon

![FizzBuzz-Folder-View-Python](https://user-images.githubusercontent.com/28705512/71734538-1ac51980-2e44-11ea-8bfb-920e7d137b41.png)

## Step 1 - Print numbers from 1 to 20

This step will introduce you to the concept of a [**for loop**](Coding-Constructs-Python-ForLoop). The starter code is already setup to allow the user to input a start number and an end number.
Open **program.py** from the folder view. Locate the part of the code that says **start your code here**
```Python
# this is where your program's methods are define
def printNumberRange(startNumber, endNumber):
    # start your code here
    input("Program completed. Press any key to exit")
```
Position the cursor after the comment and press ENTER to create a new line. The cursor should still be aligned with the start of the comment and have created a new line above the code that starts with the keyword **input**

Write the code satisfy the following requirements:
1. A for loop that starts at the startNumber, ends at the end number.
1. For each iteration of the loop print the current number and then print a space.

Press 'F5' when you're done and your output should look like this if you enter 1 for the start number and 20 for the end number:
```
Welcome to FizzBuzz!
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 Program completed. Press any key to exit
```

**HINTS**
- Have a look at the [**for loop example**](Coding-Constructs-Python-ForLoop). Note that in this instance, x is the startNumber and y is the endNumber. 
- you can use the 'end' argument to create a space when printing, i.e. print(index, end=' ')

## Step 2
We now have our for loop working so then next step is to replace every number that is a multiple of 3 with the word 'fizz'!

You will be editing the code you have written previously but, instead of always printing a number you need to add some conditional logic.

**HINTS**
- You will need to use an if/else conditional check - see [here](Coding-Constructs-Python-Conditional-Checks)
- Don't forget that the code you want to be executed needs to be indented, i.e.
 ```
if CONDITION:
  # execute this code
else:
  # execute this code instead
```
- You need to look out for numbers where, when divided by 3, gives a remainder of 0 - see [here](Coding-Constructs-Python-Maths-Arithmetic#modulus-remainder)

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
- You will make good use of the [if....else if....else construct](Coding-Constructs-Python-Conditional-Checks#else-if) for this stage!

## Finished?
If you have finished the project or get completely stuck and would like to see the full, completed version, the code can be found:

- [For Windows Users](https://github.com/agiletea/kidskata-python/archive/Completed.zip)
- [For Mac/Linux Users](https://github.com/agiletea/kidskata-python/archive/Completed.tar.gz)