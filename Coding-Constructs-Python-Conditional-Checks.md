Conditional checks are used frequently in coding as they offer control over which code should be executed based on a check (known as a condition). The simplest form of this is an **if** statement:

### if
```python
index = 6

if index > 3:
  print("Number is greater than 3")
```
### else
Else can be introduced when you want a check to determine which of two paths to take:
```python
index = 6

if index > 3:
  print("Number is greater than 3")
else:
  print("Number is less than or equal to 3")
```
### else if (elif)
An else if is for when you have more than two outcomes you want to check for
```python
index = 6

if index > 3:
  print("Number is greater than 3")
elif index < 3:
  print("Number is less than 3")
else:
  print("Number is 3")
```