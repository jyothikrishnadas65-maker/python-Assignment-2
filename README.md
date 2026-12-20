# python-Assignment-2
Data Structures - List, Dictionary, Set  &amp; Conditional Statements 
## 1. String Concatenation
```python
string1 = "Hello "
string2 = input("Enter your Name: ")
print(string1 + string2)
```
Output: `Hello Zara`

## 2. String Slicing
```python
text = "Python Programming"
print(text[0:6])
print(text[7:])
```
Output:
```
Python
Programming
```

## 3. String Methods
```python
strM = "Python beginner tutorial"
print(strM.upper())
print(strM.lower())
print(strM.replace("beginner", "advanced"))
```
Output:
```
PYTHON BEGINNER TUTORIAL
python beginner tutorial
Python advanced tutorial
```

## 4. Tuples
```python
tuple1 = (10, 20, 30)
tuple2 = (40, 50, 60)
print(tuple1)
print(tuple2)
print(tuple1[0])
print(tuple1 + tuple2)
```
Output:
```
(10, 20, 30)
(40, 50, 60)
10
(10, 20, 30, 40, 50, 60)
```

## 5. Performance Category
```python
score = int(input("Enter score (0 to 10): "))

if score > 7:
    print("Above Average")
    print("Excellent! Keep up the good work.")
elif 4 <= score <= 7:
    print("Average")
    print("Good, but you can do better with more practice.")
elif score < 4:
    print("Below Average")
    print("Need to Improve your performance, consistent practice will lead to better results.")
```
Output:
```
Below Average
Need to Improve your performance, consistent practice will lead to better results.
```
