# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
~~~
d = {'banana': 'yellow', 'apple': 'red', 'cherry': 'dark red', 'date': 'brown'}

sorted_by_keys = dict(sorted(d.items()))
sorted_by_values = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original dictionary:", d)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
~~~

## Sample Output
<img width="825" height="158" alt="750335430-6306e22c-71fe-4f57-be11-d50f4deec439" src="https://github.com/user-attachments/assets/c4c6f8b7-4d61-470d-99d6-7bed2b2ae984" />

## Result

Successfully wrote To write a Python program that sorts a dictionary's:

- Keys in alphabetical order
- Values in alphabetical order
