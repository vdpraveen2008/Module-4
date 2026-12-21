## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
~~~
dict1 = {'a': 1, 'b': 2, 'c': 3}
dict2 = {'c': 30, 'd': 4, 'e': 5}

def merge(d1, d2):
    return {**d1, **d2}

merged = merge(dict1, dict2)

print(merged)
~~~

## Output
<img width="451" height="55" alt="750334738-f43b7ed5-b692-498c-922a-25b01c8c6561" src="https://github.com/user-attachments/assets/f7fa045a-c0ac-4d46-98ef-b54846b22336" />

## Result
Successfully wrote a Python program that merges two dictionaries and combines their key-value pairs.
