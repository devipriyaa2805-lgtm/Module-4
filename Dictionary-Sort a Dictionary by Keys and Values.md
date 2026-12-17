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

## 🧾 Program
    x = ('a', 'n', 'c', 5, 8, 10)

    print("'n' exists in tuple:", 'n' in x)
    print("8 exists in tuple:", 8 in x)

## 📤 Output
    'n' exists in tuple: True
    8 exists in tuple: True

## ✅ Result
Thus, the Python program to check the existence of the elements 'n' and 8 in a tuple using the `in` operator was executed successfully.

