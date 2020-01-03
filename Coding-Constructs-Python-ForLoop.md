The for loop in Python uses the method **range** which takes a start number and a stop number.
```python
int x = 0
int y = 10

# note that the range function uses y as its 'stop' number so this will only print up to 9
for index in range(x, y):
  print(index)
```

If you want the stop number to be including in the loop, you need to use the following:
```python
for index in range(x, y+1):
  print(index)
```