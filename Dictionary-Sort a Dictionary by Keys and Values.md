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
dictionary = {
    'b': 'banana',
    'a': 'apple',
    'd': 'orange',
    'c': 'grapes'
}

sort_by_keys = dict(sorted(dictionary.items()))
sort_by_values = dict(sorted(dictionary.items(), key=lambda item: item[1]))
print("Original Dictionary:", dictionary)
print("Dictionary sorted by keys:", sort_by_keys)
print("Dictionary sorted by values:", sort_by_values)
~~~
## Sample Output
<img width="1362" height="147" alt="image" src="https://github.com/user-attachments/assets/02edbc3f-e8ff-4547-95a8-f5d7834826b8" />

## Result
Thus, the Python program that sorts a dictionary's keys in alphabetical order and values in alphabetical order.
