# CS126 – Introduction to Python

## Dictionaries

**Instructor:** Dr. Fawaz Alazemi

---

## Learning Objectives

After studying these notes, you should be able to:

1. Explain what a dictionary is: a collection of **key : value** pairs.
2. Create a dictionary with curly brackets `{ }`, including an empty dictionary.
3. Read a value with `d[key]`, and safely with `d.get(key)`.
4. Add, change, and remove pairs.
5. Check whether a key exists with `in` / `not in`, and count the pairs with `len()`.
6. Loop through a dictionary with `for`, using `keys()`, `values()`, and `items()`.
7. Decide when to use a dictionary instead of a list.

---

## 1. Introduction

### 1.1 The problem: finding a value by name

Suppose we store students' marks in two lists:

```python
names = ["Ali", "Sara", "Noor"]
marks = [80, 92, 74]

# What is Sara's mark?
print(marks[1])
```

```text
92
```

To find Sara's mark, we must **remember** that Sara is at position 1. If a new student is inserted at the start, or the lists are sorted differently, position 1 now belongs to someone else, and the program silently gives the wrong mark. The name and the mark are only connected by their **positions** in two separate lists.

### 1.2 The solution: a dictionary

A **dictionary** stores each name **together with** its mark:

```python
marks = {"Ali": 80, "Sara": 92, "Noor": 74}

# What is Sara's mark?
print(marks["Sara"])
```

```text
92
```

Now we ask for the mark **by name**. There are no positions to remember, and the connection between a name and its mark can never be broken.

### 1.3 A real-life picture

Think of the **contacts** on your phone. You do not search for "contact number 37". You search for a **name**, and the phone gives you the **number** connected to it. A Python dictionary works the same way:

- the **key** is what you search with (the name);
- the **value** is what you get back (the number).

An English–Arabic dictionary is another example: you look up an English **word** (the key) to find its Arabic **meaning** (the value).

---

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **Dictionary** (`dict`) | A collection of key : value pairs |
| **Key** | The name you use to find a value; each key appears only once |
| **Value** | The data connected to a key |
| **Pair** (item) | One key together with its value |
| **KeyError** | The error Python gives when you ask for a key that does not exist |
| **Empty dictionary** | `{}` — a dictionary with no pairs yet |

---

## 3. Creating a Dictionary

### 3.1 Syntax

```text
capitals = {"Kuwait": "Kuwait City", "Qatar": "Doha"}
```

| Part | Meaning |
|---|---|
| `{ }` | curly brackets around the whole dictionary |
| `"Kuwait"` | a **key** (in this lecture, keys are strings) |
| `:` | a colon between a key and its value |
| `"Kuwait City"` | the **value** for that key |
| `,` | a comma between pairs |

The key and the value together make **one pair**. This dictionary has two pairs.

### 3.2 A first example

```python
menu = {"Tea": 0.25, "Coffee": 1.0, "Juice": 0.75}

print(menu)
print(type(menu))
print(len(menu))
```

```text
{'Tea': 0.25, 'Coffee': 1.0, 'Juice': 0.75}
<class 'dict'>
3
```

- `menu` has 3 pairs: each drink (the key) and its price in KD (the value).
- The type name is `dict`, short for dictionary.
- `len()` counts the **pairs**, not the keys and values separately. Three pairs → 3.

### 3.3 Values can be any type

Keys are usually strings. Values can be anything: strings, integers, floats, booleans, even lists.

```python
student = {"name": "Noor", "age": 19, "gpa": 3.6, "active": True}
print(student["name"], student["gpa"])
```

```text
Noor 3.6
```

### 3.4 Writing a long dictionary on several lines

When a dictionary has many pairs, write one pair per line. Python allows a new line after any comma inside the brackets:

```python
phone = {"Ali": "99001122",
         "Sara": "66554433",
         "Noor": "50607080"}
print(len(phone))
```

```text
3
```

(Phone numbers are stored as **strings**, because we never do math with them, and a leading zero must not be lost.)

### 3.5 The empty dictionary

`{}` is a dictionary with no pairs. It is useful when you want to fill a dictionary step by step:

```python
d = {}
print(d, len(d), type(d))
```

```text
{} 0 <class 'dict'>
```

### 3.6 Order

Python keeps the pairs in the order in which they were added. When you print a dictionary or loop through it, the pairs appear in that order. But you still **cannot** use positions to read a dictionary (Section 4.3).

---

## 4. Reading Values

### 4.1 Square brackets: d[key]

Write the **key** inside square brackets to get its value:

```python
menu = {"Tea": 0.25, "Coffee": 1.0, "Juice": 0.75}

print(menu["Coffee"])
price = menu["Tea"]
print("Two teas:", price * 2, "KD")
```

```text
1.0
Two teas: 0.5 KD
```

It looks like list indexing, but inside the brackets is a **key**, not a position.

### 4.2 KeyError: the key does not exist

```text
menu = {"Tea": 0.25, "Coffee": 1.0, "Juice": 0.75}
print(menu["Water"])

KeyError: 'Water'
```

Keys must match **exactly** — including capital letters and spaces:

```text
print(menu["tea"])

KeyError: 'tea'
```

`"tea"` and `"Tea"` are two different strings, so they are two different keys.

### 4.3 There are no positions

```text
temps = {"Kuwait": 48, "Abha": 25, "Doha": 41}
print(temps[0])

KeyError: 0
```

Python does not understand `0` as "the first pair". It looks for a **key** equal to `0`, finds none, and stops with a `KeyError`.

### 4.4 Safe reading with get()

`get()` reads a value **without** an error when the key is missing:

```python
menu = {"Tea": 0.25, "Coffee": 1.0, "Juice": 0.75}

print(menu.get("Juice"))
print(menu.get("Water"))
print(menu.get("Water", 0))
```

```text
0.75
None
0
```

- `d.get(key)` returns the value if the key exists, and `None` if it does not.
- `d.get(key, default)` returns `default` instead of `None` when the key is missing.

| Key exists? | `d[key]` | `d.get(key)` | `d.get(key, default)` |
|---|---|---|---|
| Yes | the value | the value | the value |
| No | **KeyError** | `None` | `default` |

Use `d[key]` when the key **must** be there (a missing key is a real mistake you want to see). Use `get()` when a missing key is normal and you want a default answer.

---

## 5. Adding, Changing, and Removing

### 5.1 Adding and changing with d[key] = value

The **same** statement adds or changes a pair:

```python
menu = {"Tea": 0.25, "Coffee": 1.0}

menu["Juice"] = 0.75     # new key: ADD
menu["Tea"] = 0.3        # old key: CHANGE

print(menu)
```

```text
{'Tea': 0.3, 'Coffee': 1.0, 'Juice': 0.75}
```

| If the key… | `d[key] = value` will… |
|---|---|
| does **not** exist | **add** a new pair (at the end) |
| **already** exists | **replace** the old value |

This is why keys are always **unique**: there is no way to have two `"Tea"` keys. Writing to `"Tea"` again simply changes its price.

You can also change a value using its old value:

```python
stock = {"Rice": 10, "Dates": 4}
stock["Rice"] = stock["Rice"] - 3
stock["Milk"] = 6
print(stock)
```

```text
{'Rice': 7, 'Dates': 4, 'Milk': 6}
```

Step by step:

1. `stock["Rice"]` is 10, and 10 − 3 = 7, so `"Rice"` now holds 7.
2. `"Milk"` is not a key yet, so a new pair is added at the end.

### 5.2 Building a dictionary step by step

```python
prices = {}
prices["Rice"] = 1.5
prices["Dates"] = 3.0
prices["Milk"] = 0.5
print(prices)
```

```text
{'Rice': 1.5, 'Dates': 3.0, 'Milk': 0.5}
```

### 5.3 Removing with del

```python
menu = {"Tea": 0.25, "Coffee": 1.0, "Juice": 0.75}

del menu["Coffee"]

print(menu)
print(len(menu))
```

```text
{'Tea': 0.25, 'Juice': 0.75}
2
```

`del d[key]` removes the key **and** its value. Removing a key that does not exist is an error:

```text
del menu["Water"]

KeyError: 'Water'
```

Check with `in` first (next section) if you are not sure the key exists.

---

## 6. Checking Keys and Counting Pairs

### 6.1 in and not in

```python
menu = {"Tea": 0.25, "Coffee": 1.0, "Juice": 0.75}

print("Tea" in menu)
print("Water" in menu)
print("Water" not in menu)
print(0.25 in menu)
```

```text
True
False
True
False
```

`key in d` is `True` if the **key** exists. It checks the **keys only** — not the values. That is why `0.25 in menu` is `False`, even though 0.25 is one of the prices.

To check the **values**, use `d.values()`:

```python
menu = {"Tea": 0.25, "Coffee": 1.0, "Juice": 0.75}
print(0.25 in menu.values())
```

```text
True
```

### 6.2 Avoiding KeyError with in

The most common use of `in` is to check a key **before** reading it:

```python
menu = {"Tea": 0.25, "Coffee": 1.0, "Juice": 0.75}

item = "Water"
if item in menu:
    print(item, "costs", menu[item])
else:
    print("Sorry, no", item)
```

```text
Sorry, no Water
```

### 6.3 len()

`len(d)` returns the number of **pairs**:

```python
stock = {"Rice": 10, "Dates": 4}
print(len(stock))
del stock["Dates"]
print(len(stock))
```

```text
2
1
```

---

## 7. Looping Through a Dictionary

### 7.1 A for loop gives the keys

```python
marks = {"Ali": 80, "Sara": 92, "Noor": 74}

for name in marks:
    print(name, marks[name])
```

```text
Ali 80
Sara 92
Noor 74
```

A `for` loop over a dictionary gives one **key** per round. Inside the loop, `marks[name]` reads the value for that key.

### 7.2 items(): key and value together

```python
marks = {"Ali": 80, "Sara": 92, "Noor": 74}

for name, mark in marks.items():
    print(name, "got", mark)
```

```text
Ali got 80
Sara got 92
Noor got 74
```

`items()` gives each **pair** as a tuple, such as `("Ali", 80)`. Writing two loop variables, `name, mark`, unpacks the tuple: the key goes into `name` and the value into `mark`. This is usually the clearest way to loop through a dictionary.

### 7.3 keys(), values(), and items()

```python
marks = {"Ali": 80, "Sara": 92, "Noor": 74}

print(list(marks.keys()))
print(list(marks.values()))
print(list(marks.items()))

total = sum(marks.values())
print("Average:", total / len(marks))
print("Highest:", max(marks.values()))
```

```text
['Ali', 'Sara', 'Noor']
[80, 92, 74]
[('Ali', 80), ('Sara', 92), ('Noor', 74)]
Average: 82.0
Highest: 92
```

| Method | Gives |
|---|---|
| `d.keys()` | all the keys |
| `d.values()` | all the values |
| `d.items()` | all the pairs, as tuples |

- `list(...)` turns the result into a normal list, so it prints clearly.
- `sum`, `max`, `min`, and `len` work directly on `d.values()`.
- Note that `max(marks.values())` gives the highest **mark** (92), not the **name** of the student. Exercise 10 shows how to find the name.

### 7.4 Looping only over the values

When you only need the values, loop over `values()`:

```python
marks = {"Ali": 55, "Sara": 92, "Noor": 74}
passed = 0
for mark in marks.values():
    if mark >= 60:
        passed = passed + 1
print("Passed:", passed)
```

```text
Passed: 2
```

---

## 8. Quick Reference

| Task | Code | Example result |
|---|---|---|
| Create | `d = {"Tea": 0.25, "Coffee": 1.0}` | |
| Empty dictionary | `d = {}` | |
| Read (error if missing) | `d["Tea"]` | `0.25` |
| Read safely | `d.get("Water", 0)` | `0` |
| Add or change | `d["Juice"] = 0.75` | |
| Remove | `del d["Tea"]` | |
| Key exists? | `"Tea" in d` | `True` / `False` |
| Value exists? | `0.25 in d.values()` | `True` / `False` |
| Number of pairs | `len(d)` | `2` |
| Loop over keys | `for k in d:` | |
| Loop over pairs | `for k, v in d.items():` | |
| Total of the values | `sum(d.values())` | |

---

## 9. Dictionary or List?

| | List | Dictionary |
|---|---|---|
| Brackets | `[80, 92, 74]` | `{"Ali": 80, "Sara": 92}` |
| Find a value by… | position: `marks[1]` | key: `marks["Sara"]` |
| Add | `marks.append(65)` | `marks["Omar"] = 65` |
| Duplicates | allowed | keys: no; values: yes |
| `in` checks | the items | the keys |
| Order | by position | the order the pairs were added |

- Use a **list** for a simple sequence of items, where position or order matters: the temperatures of this week, a queue of customers, the answers of a quiz in order.
- Use a **dictionary** when each value has a **name** you will look it up by: prices of products, marks of students, capitals of countries, phone numbers of contacts.

The two often work **together**. In the café example below, a **list** holds the order (Tea can appear twice), and a **dictionary** gives the price of each item.

---

## 10. Worked Examples

### 10.1 A café order

```python
menu = {"Tea": 0.25, "Coffee": 1.0, "Juice": 0.75}
order = ["Coffee", "Tea", "Tea", "Juice"]

total = 0
for item in order:
    total = total + menu[item]

print("Items:", len(order))
print("Total:", total, "KD")
```

```text
Items: 4
Total: 2.25 KD
```

| `item` | `menu[item]` | `total` |
|---|---|---|
| Coffee | 1.0 | 1.0 |
| Tea | 0.25 | 1.25 |
| Tea | 0.25 | 1.5 |
| Juice | 0.75 | 2.25 |

The loop goes through the **list** of ordered items. For each one, the **dictionary** gives its price by name.

### 10.2 Updating student marks

```python
marks = {"Ali": 80, "Sara": 92, "Noor": 55}
marks["Omar"] = 67     # new student
marks["Noor"] = 61     # corrected

for name, mark in marks.items():
    if mark >= 60:
        print(name, mark, "Pass")
    else:
        print(name, mark, "Fail")

avg = sum(marks.values()) / len(marks)
print("Average:", avg)
```

```text
Ali 80 Pass
Sara 92 Pass
Noor 61 Pass
Omar 67 Pass
Average: 75.0
```

1. Start with three students.
2. `"Omar"` is a new key, so a pair is **added**.
3. `"Noor"` already exists, so her mark is **changed** from 55 to 61.
4. The loop uses `items()` to get each name and mark, and decides Pass or Fail.
5. Average = (80 + 92 + 61 + 67) / 4 = 300 / 4 = 75.0.

### 10.3 A phone book search

<!-- inputs: Sara -->
```python
phone = {"Ali": "99001122",
         "Sara": "66554433",
         "Noor": "50607080"}

name = input("Name: ")
if name in phone:
    print("Number:", phone[name])
else:
    print(name, "is not in the phone book")
```

```text
Name: Sara
Number: 66554433
```

With a name that is not in the dictionary:

<!-- inputs: Fahad -->
```python
phone = {"Ali": "99001122",
         "Sara": "66554433",
         "Noor": "50607080"}

name = input("Name: ")
if name in phone:
    print("Number:", phone[name])
else:
    print(name, "is not in the phone book")
```

```text
Name: Fahad
Fahad is not in the phone book
```

The `if name in phone` check comes **before** `phone[name]`, so a missing name never causes a `KeyError`.

---

## 11. Important Notes

- A dictionary is written with **curly brackets** `{ }`; each pair is `key: value`; pairs are separated by commas.
- **Keys are unique.** Writing to an existing key changes its value; it does not add a second pair.
- **Values may repeat.** Two students may have the same mark.
- **Keys are case-sensitive**: `"Tea"` and `"tea"` are different keys.
- Dictionaries have **no positions**. `d[0]` looks for a key equal to 0.
- `in` checks **keys**, not values.
- `len(d)` counts **pairs**.
- `{}` is an empty **dictionary** (not an empty set).

---

## 12. Common Mistakes

### Mistake 1: Wrong capital letters in a key

```text
capitals = {"Qatar": "Doha", "Oman": "Muscat"}
print(capitals["qatar"])

KeyError: 'qatar'
```

**Fix:** write the key exactly as it was created: `capitals["Qatar"]`.

### Mistake 2: Using a position

```text
capitals = {"Qatar": "Doha", "Oman": "Muscat"}
print(capitals[1])

KeyError: 1
```

**Fix:** use the key: `capitals["Oman"]`.

### Mistake 3: Expecting two pairs with the same key

```python
phone = {"Ali": "5551111", "Ali": "5552222"}
print(phone)
```

```text
{'Ali': '5552222'}
```

The second `"Ali"` **replaced** the first. **Fix:** make each key different — for example, full names or student IDs.

### Mistake 4: Using in to search the values

```python
capitals = {"Qatar": "Doha", "Oman": "Muscat"}
print("Doha" in capitals)
print("Doha" in capitals.values())
```

```text
False
True
```

`"Doha"` is a value, not a key. **Fix:** use `in d.values()` to search the values.

### Mistake 5: Reading a missing key without checking

```text
menu = {"Tea": 0.25}
item = "Coffee"
print(menu[item])

KeyError: 'Coffee'
```

**Fix:** check first with `if item in menu:`, or use `menu.get(item, 0)`.

### Mistake 6: Forgetting the colon or using the wrong brackets

```text
menu = {"Tea", 0.25}
```

This is not an error, but it is **not a dictionary**: with a comma instead of a colon, Python creates a **set** with two items. Always write `key: value`, with a colon.

---

## 13. Mini Practice Questions

**Q1.** How many pairs are in `{"a": 1, "b": 2, "c": 1}`?

**Q2.** What does `{"x": 5}.get("y", 0)` return?

**Q3.** After `d = {"A": 1}` and `d["A"] = 2`, what is `len(d)`?

**Q4.** Is `1 in {"A": 1}` True or False? Why?

**Q5.** Which is better for storing the price of each product in a shop: a list or a dictionary?

### Answers

1. 3 (values may repeat; the keys are all different).
2. `0` — the key `"y"` is missing, so the default is returned.
3. 1 — the value of `"A"` was changed; no pair was added.
4. `False` — `in` checks the keys, and `1` is a value.
5. A dictionary: each price is found by the product's **name**.

---

## 14. Ask AI to Help You Understand

```text
Explain Python dictionaries to a beginner using a phone contacts example.
Show how to create one, read a value, add a pair, and check if a key exists.
Do not give me exercises yet.
```

```text
What is the difference between d["key"] and d.get("key") in Python?
Show one example where the key exists and one where it does not.
```

```text
Give me four short Python dictionary questions where I must predict the output.
Ask them one at a time, and wait for my answer before telling me if I am right.
```

> **Remember:** Always run the code yourself to check what the AI says.

---

## 15. Summary

- A dictionary stores **key : value** pairs inside `{ }`.
- Read a value with `d[key]`; a missing key gives `KeyError`. `d.get(key, default)` reads safely.
- `d[key] = value` **adds** a new pair or **changes** an existing one.
- `del d[key]` removes a pair; `len(d)` counts the pairs.
- `key in d` checks the **keys**; `value in d.values()` checks the values.
- Loop with `for key in d:` or, more clearly, `for key, value in d.items():`.
- Use a dictionary when each value has a **name** you will look it up by.

---

## Basic Exercises

> Exercises 1–10 are the same as in the slides. Exercises 11–13 are extra practice.

**Exercise 1.** Predict the output.

```text
d = {"a": 1, "b": 2}
print(d["b"])
print(len(d))
print("c" in d)
```

**Exercise 2.** Predict the output.

```text
ages = {"Ali": 20, "Sara": 19}
ages["Ali"] = 21
ages["Noor"] = 22
print(ages)
```

**Exercise 3.** Find and fix the error.

```text
capitals = {"Kuwait": "Kuwait City",
            "Qatar": "Doha"}
print(capitals["Oman"])
```

**Exercise 4.** Predict the output.

```text
points = {"x": 10, "y": 20}
for k in points:
    print(k, points[k] * 2)
```

## Practice Exercises

**Exercise 5.** Create a dictionary `prices` with Tea 0.25, Coffee 1.0, and Juice 0.75. Print the price of Coffee. Then change the price of Tea to 0.3 and print the whole dictionary.

**Exercise 6.** Given `marks = {"Ali": 80, "Sara": 92, "Noor": 74}`, use `items()` to print each name and mark, then print the average.

**Exercise 7.** Create a dictionary of three GCC countries and their capitals. Ask the user for a country with `input()`, and print its capital, or `Unknown` if it is not in the dictionary.

**Exercise 11.** Create a small English-to-Arabic word dictionary (use Latin letters): `"hello": "marhaba"`, `"thank you": "shukran"`, `"water": "maa"`. Ask the user for an English word and print the Arabic word, or `?` if the word is not in the dictionary. Use `get()`.

**Exercise 12.** Start with `students = {"Ali": 80, "Sara": 92, "Noor": 74, "Omar": 67}`. Ali and Omar have left the course: remove them with `del`, then print the dictionary and the number of students.

## Challenge Exercises

**Exercise 8.** Given `marks = {"Ali": 55, "Sara": 92, "Noor": 74, "Fahad": 40}`, count how many students passed (60 or more).

**Exercise 9.** A shop has `prices = {"Rice": 1.5, "Dates": 3.0, "Milk": 0.5}`. A customer's basket is `basket = {"Rice": 2, "Dates": 1}` (item : quantity). Calculate the total price of the basket.

**Exercise 10.** Write a function `best_student(marks)` that returns the **name** of the student with the highest mark. Test it with `{"Ali": 80, "Sara": 92, "Noor": 74}`.

**Exercise 13.** You have two lists: `names = ["Ali", "Sara", "Noor"]` and `marks = [80, 92, 74]`. Use a loop to build a dictionary that connects each name to its mark, and print it.

---

# Exercise Solutions

### Solution 1

```python
d = {"a": 1, "b": 2}
print(d["b"])
print(len(d))
print("c" in d)
```

```text
2
2
False
```

### Solution 2

```python
ages = {"Ali": 20, "Sara": 19}
ages["Ali"] = 21
ages["Noor"] = 22
print(ages)
```

```text
{'Ali': 21, 'Sara': 19, 'Noor': 22}
```

`"Ali"` already exists, so his age is changed. `"Noor"` is new, so a pair is added at the end.

### Solution 3

There is no key `"Oman"`, so Python stops with `KeyError: 'Oman'`. Two possible fixes:

Add the missing pair:

```python
capitals = {"Kuwait": "Kuwait City",
            "Qatar": "Doha"}
capitals["Oman"] = "Muscat"
print(capitals["Oman"])
```

```text
Muscat
```

Or read safely with a default:

```python
capitals = {"Kuwait": "Kuwait City",
            "Qatar": "Doha"}
print(capitals.get("Oman", "Unknown"))
```

```text
Unknown
```

### Solution 4

```python
points = {"x": 10, "y": 20}
for k in points:
    print(k, points[k] * 2)
```

```text
x 20
y 40
```

The loop gives the keys `"x"` and `"y"`; `points[k]` reads each value.

### Solution 5

```python
prices = {"Tea": 0.25, "Coffee": 1.0,
          "Juice": 0.75}
print(prices["Coffee"])
prices["Tea"] = 0.3
print(prices)
```

```text
1.0
{'Tea': 0.3, 'Coffee': 1.0, 'Juice': 0.75}
```

### Solution 6

```python
marks = {"Ali": 80, "Sara": 92, "Noor": 74}
for name, mark in marks.items():
    print(name, mark)
avg = sum(marks.values()) / len(marks)
print("Average:", avg)
```

```text
Ali 80
Sara 92
Noor 74
Average: 82.0
```

(80 + 92 + 74) / 3 = 246 / 3 = 82.0.

### Solution 7

<!-- inputs: Qatar -->
```python
capitals = {"Kuwait": "Kuwait City",
            "Qatar": "Doha",
            "Oman": "Muscat"}
country = input("Country: ")
if country in capitals:
    print(capitals[country])
else:
    print("Unknown")
```

```text
Country: Qatar
Doha
```

A shorter version uses `get()` with a default: `print(capitals.get(country, "Unknown"))`.

### Solution 8

```python
marks = {"Ali": 55, "Sara": 92,
         "Noor": 74, "Fahad": 40}
passed = 0
for mark in marks.values():
    if mark >= 60:
        passed = passed + 1
print("Passed:", passed)
```

```text
Passed: 2
```

Only the values are needed, so the loop goes over `marks.values()`. Sara (92) and Noor (74) passed.

### Solution 9

```python
prices = {"Rice": 1.5, "Dates": 3.0,
          "Milk": 0.5}
basket = {"Rice": 2, "Dates": 1}
total = 0
for item, qty in basket.items():
    total = total + prices[item] * qty
print("Total:", total, "KD")
```

```text
Total: 6.0 KD
```

The loop goes through the **basket**. For each item, `prices[item]` gives its price, which is multiplied by the quantity: 2 × 1.5 + 1 × 3.0 = 6.0. Milk is not in the basket, so its price is never used.

### Solution 10

```python
def best_student(marks):
    best_name = ""
    best_mark = -1
    for name, mark in marks.items():
        if mark > best_mark:
            best_name = name
            best_mark = mark
    return best_name

marks = {"Ali": 80, "Sara": 92, "Noor": 74}
print(best_student(marks))
```

```text
Sara
```

1. Keep two variables: the best **name** and the best **mark** found so far.
2. `best_mark` starts at -1, which is lower than any real mark, so the first student always replaces it.
3. Each time a higher mark appears, update **both** variables.
4. Return the **name**.

### Solution 11

<!-- inputs: thank you -->
```python
words = {"hello": "marhaba",
         "thank you": "shukran",
         "water": "maa"}
word = input("English word: ")
print(words.get(word, "?"))
```

```text
English word: thank you
shukran
```

`get()` returns `"?"` for any word that is not a key. Keys may contain spaces, such as `"thank you"`.

### Solution 12

```python
students = {"Ali": 80, "Sara": 92, "Noor": 74, "Omar": 67}
del students["Ali"]
del students["Omar"]
print(students)
print("Students:", len(students))
```

```text
{'Sara': 92, 'Noor': 74}
Students: 2
```

### Solution 13

```python
names = ["Ali", "Sara", "Noor"]
marks = [80, 92, 74]
result = {}
for i in range(len(names)):
    result[names[i]] = marks[i]
print(result)
```

```text
{'Ali': 80, 'Sara': 92, 'Noor': 74}
```

Start with an empty dictionary. In each round, the same index `i` gives a name and its mark, and `result[name] = mark` adds the pair. This solves the problem from Section 1.1: after this, Sara's mark is simply `result["Sara"]`.
