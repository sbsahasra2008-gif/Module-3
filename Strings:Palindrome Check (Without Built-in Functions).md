# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```python
s = "google"
rev = s[::-1]
if s == rev:
    print(s, "is a palindrome")
else:
    print(s, "is not a palindrome")
```

## Output
<img width="285" height="31" alt="image" src="https://github.com/user-attachments/assets/91d94d40-647e-4460-9832-2189c2de7965" />


## Result
Thus the Python program to check if a string is a palindrome without built-in functions was executed successfully and the output is verified.
