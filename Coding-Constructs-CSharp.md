# C# (CSharp)

## Number Ranges

### For Loop
#### Description
When used with numbers, the **for loop** allows you to start at one number and loop through the next numbers in the range until you reach the end number. A loop means that you have to repeat the code inside the loop until you meet a condition
#### Pseudo Code
Given a Start number, **X**
And an End number, **Y**
And a Current number, **INDEX**

Start by setting INDEX to be the same X (INDEX = X)
START LOOP
  Whilst the current number, INDEX, is less than or equal to the End number Y (INDEX <= Y)
  Add on to INDEX (INDEX = INDEX + 1)
END LOOP

#### C Sharp Code

**Verbose (for less experienced programmers)**
```C#
int x = 0;
int y = 10
int index;

for (index = x; index <= y; index = index + 1)
{
  // do something inside the loop
}
```
**Shortened Version (more advanced)**
```C#
int x = 0;
int y = 10;

for (int index = x; index <y; index++)
{
  // do something inside the loop
}
```
#### Examples

Paste the following into the **Main** method of Program.cs of your starter project

```C#

int x = 0;
int y = 10;

for (int index = x; index <= 10; index++)
{
  PrintNumber(index);
  PrintSpace();
}

```