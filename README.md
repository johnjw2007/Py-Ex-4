# 19AI301 – Python Programming

# Experiment 4 – Dictionaries, File Handling, Exception Handling and OOP

# Ex.No: 4(A)

Develop a Python program to sort a dictionary by its keys and values and display the sorted dictionaries.

# Date:

# Aim:
To write a Python program to sort a dictionary based on its keys and values and display the sorted results.

# Algorithm:

### Step 1:
Start.

### Step 2:
Create a dictionary containing key-value pairs.

### Step 3:
Use the `sorted()` function to sort the dictionary based on its keys.

### Step 4:
Convert the sorted key-value pairs into a dictionary using the `dict()` function.

### Step 5:
Use the `sorted()` function with the `key` parameter to sort the dictionary based on its values.

### Step 6:
Convert the sorted value pairs into a dictionary.

### Step 7:
Display the original dictionary, dictionary sorted by keys and dictionary sorted by values.

### Step 8:
Stop.

# Program:

```python
my_dict = {'b': 20, 'a': 50, 'd': 10, 'c': 30}

sort_keys = dict(sorted(my_dict.items()))
sort_values = dict(sorted(my_dict.items(), key=lambda x: x[1]))

print("Original Dictionary:", my_dict)
print("Sorted by Keys:", sort_keys)
print("Sorted by Values:", sort_values)
```

# Output:

```text
Original Dictionary: {'b': 20, 'a': 50, 'd': 10, 'c': 30}
Sorted by Keys: {'a': 50, 'b': 20, 'c': 30, 'd': 10}
Sorted by Values: {'d': 10, 'b': 20, 'c': 30, 'a': 50}
```

# Result:
Thus, the Python program to sort a dictionary by its keys and values was implemented and executed successfully.

---

# Ex.No: 4(B)

Formulate a Python program to merge two dictionaries into a single dictionary.

# Date:

# Aim:
To write a Python program to create two dictionaries, merge them into a single dictionary and display the resulting dictionary.

# Algorithm:

### Step 1:
Start.

### Step 2:
Create the first dictionary named `dict1` with key-value pairs.

### Step 3:
Create the second dictionary named `dict2` with key-value pairs.

### Step 4:
Use the `update()` method to add the elements of the second dictionary to the first dictionary.

### Step 5:
If duplicate keys exist, the values from the second dictionary replace the corresponding values in the first dictionary.

### Step 6:
Display both original dictionaries and the merged dictionary.

### Step 7:
Stop.

# Program:

```python
dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}

dict1.update(dict2)

print("First Dictionary:", {'a': 10, 'b': 20})
print("Second Dictionary:", dict2)
print("Merged Dictionary:", dict1)
```

# Output:

```text
First Dictionary: {'a': 10, 'b': 20}
Second Dictionary: {'c': 30, 'd': 40}
Merged Dictionary: {'a': 10, 'b': 20, 'c': 30, 'd': 40}
```

# Result:
Thus, the Python program to merge two dictionaries into a single dictionary was implemented and executed successfully.

---

# Ex.No: 4(C)

Develop a Python program to count the number of lines in a file that do not start with the letter 'T'.

# Date:

# Aim:
To write a Python program to read a file and count the number of lines that do not begin with the letter 'T'.

# Algorithm:

### Step 1:
Start.

### Step 2:
Create a text file named `sample.txt` and write a set of lines into it.

### Step 3:
Open the file in read mode using the `open()` function.

### Step 4:
Initialize a variable `count` to zero.

### Step 5:
Read the file line by line using a loop.

### Step 6:
Remove the leading spaces and newline characters using the `strip()` method.

### Step 7:
Check whether each non-empty line starts with the letter 'T'.

### Step 8:
If the line does not start with 'T', increment the count by one.

### Step 9:
Display the total number of lines that do not start with 'T'.

### Step 10:
Close the file and stop.

# Program:

```python
with open("sample.txt", "w") as f:
    f.write("The sun rises in the east\n")
    f.write("Python is easy\n")
    f.write("Technology is growing\n")
    f.write("Artificial Intelligence\n")
    f.write("Data Science\n")

count = 0

with open("sample.txt", "r") as f:
    for line in f:
        line = line.strip()

        if line and not line.startswith('T'):
            count += 1

print("Number of lines not starting with T:", count)
```

# Output:

```text
Number of lines not starting with T: 3
```

# Result:
Thus, the Python program to count the number of lines in a file that do not start with the letter 'T' was implemented and executed successfully.

---

# Ex.No: 4(D)

Formulate a Python program to handle index errors using exception handling.

# Date:

# Aim:
To write a Python program to handle index errors using the try and except blocks and prevent the program from terminating unexpectedly.

# Algorithm:

### Step 1:
Start.

### Step 2:
Create a list containing a set of elements.

### Step 3:
Read the index position from the user.

### Step 4:
Use a `try` block to access the list element at the specified index.

### Step 5:
If the index is valid, display the corresponding list element.

### Step 6:
If an invalid index is entered, an `IndexError` exception occurs.

### Step 7:
Handle the exception using the `except` block and display an appropriate error message.

### Step 8:
Stop.

# Program:

```python
my_list = [10, 20, 30, 40, 50]

try:
    index = int(input("Enter the index: "))
    print("Element:", my_list[index])

except IndexError:
    print("Error: Index out of range")

except ValueError:
    print("Error: Enter a valid integer")
```

# Output:

```text
Enter the index: 7
Error: Index out of range
```

# Result:
Thus, the Python program to handle index errors using exception handling was implemented and executed successfully.

---

# Ex.No: 4(E)

Develop a Python program using classes and objects to calculate the area of a circle.

# Date:

# Aim:
To write a Python program using classes and objects to calculate and display the area of a circle based on its radius.

# Algorithm:

### Step 1:
Start.

### Step 2:
Define a class named `Circle`.

### Step 3:
Define a constructor `__init__()` to initialize the radius of the circle.

### Step 4:
Define a method named `area()` inside the class.

### Step 5:
Calculate the area using the formula:

Area = 3.14 × radius × radius

### Step 6:
Return the calculated area.

### Step 7:
Read the radius from the user.

### Step 8:
Create an object of the `Circle` class by passing the radius as an argument.

### Step 9:
Call the `area()` method using the object and display the calculated area.

### Step 10:
Stop.

# Program:

```python
class Circle:
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14 * self.radius * self.radius

r = float(input("Enter the radius: "))

c = Circle(r)

print("Area of Circle:", c.area())
```

# Output:

```text
Enter the radius: 5
Area of Circle: 78.5
```

# Result:
Thus, the Python program using classes and objects to calculate the area of a circle was implemented and executed successfully.
