# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
~~~
count = 0

with open("story.txt", "r") as f:
    for line in f:
        if not line.startswith('T'):
            count += 1

print("Lines not starting with 'T':", count)
~~~
## Output
<img width="374" height="130" alt="750336794-0ceee6d3-d13c-41aa-abab-68e4ab390deb" src="https://github.com/user-attachments/assets/f5ff764c-b35b-45fb-93a8-e04f4c0195cf" />

## Result
Successfully wrote a Python program that counts the number of lines in a text file story.txt that do not start with the alphabet 'T'.
