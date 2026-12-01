# CS126 – Introduction to Python

## Reading and Writing Files

**Instructor:** Dr. Fawaz Alazemi

---

## Learning Objectives

After studying these notes, you should be able to:

1. Explain why programs need files, and what a text file is.
2. Explain the newline character `\n` and why it matters when reading and writing.
3. Open a file with `open()` inside a `with` statement, and explain why `with` is useful.
4. Choose the correct mode: `"r"` (read), `"w"` (write), or `"a"` (append).
5. Read a file with `read()`, `readlines()`, `readline()`, and a `for` loop, using `strip()` to clean each line.
6. Convert text read from a file into numbers.
7. Write text and numbers to a file with `write()`, including the `"\n"` at the end of each line.
8. Recognize and fix common file errors: `FileNotFoundError`, `TypeError` from `write()`, missing newlines, wrong mode, and using a closed file.

---

## 1. Introduction

### 1.1 Why do we need files?

Every variable in a program is stored in **RAM** (memory). When the program ends, RAM is cleared, and all the variables are **lost**:

```python
marks = [85, 72, 90, 64]
print("Saved!")
```

```text
Saved!
```

The message says "Saved!", but nothing was saved. The next time you run the program, the list must be typed again.

A **file** is stored on the **disk** (an SSD or a hard disk). It stays there after the program ends, and even after the computer is turned off. Remember from the computer basics lecture: RAM is temporary, storage is permanent. **Writing a file** means moving data from RAM to storage, and **reading a file** means bringing it back.

Programs use files to:

- **keep data** between runs: student marks, high scores, settings, a visit counter;
- **share data** with other programs and people: a report you can open in Notepad or email;
- **read data that someone else prepared**: a list of courses, product prices, or temperatures.

### 1.2 Text files

In this lecture we work with **text files**: files that contain plain characters arranged in lines. You can open them in Notepad, TextEdit, VS Code, or IDLE. Their names usually end with `.txt`.

Here is the file `cities.txt`, which we will use in many examples:

<!-- file: fixture cities.txt -->
```text
Kuwait City
Riyadh
Doha
Muscat
```

In an editor you see four lines. Python sees **one long string**:

```text
"Kuwait City\nRiyadh\nDoha\nMuscat\n"
```

The two characters `\n` are written as one special character: the **newline character**. It marks the end of each line. You cannot see it in an editor — it is what makes the editor start a new line — but it is really there in the file, and Python will give it to you when you read the file.

We will also use `marks.txt`, which holds four marks, one per line:

<!-- file: fixture marks.txt -->
```text
85
72
90
64
```

### 1.3 Where is the file?

In this course, the text file must be in the **same folder** as your `.py` program. Then the file name alone (for example, `"cities.txt"`) is enough. If the file is somewhere else, Python will not find it (see Section 9).

---

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **File** | Data stored on the disk under a name, such as `cities.txt` |
| **Text file** | A file of plain characters arranged in lines |
| **Extension** | The end of a file name that shows its type: `.txt`, `.py` |
| **Newline character** | `\n` — the invisible character at the end of each line |
| **Open** | Connect a program to a file so it can read or write |
| **Mode** | How a file is opened: `"r"`, `"w"`, or `"a"` |
| **Close** | Finish using a file; any written data is saved |
| **Read** | Copy data from the file into the program |
| **Write** | Put data from the program into the file |
| **Append** | Add data to the end of a file, keeping what is already there |
| **`strip()`** | A string method that removes spaces and `\n` from both ends |

---

## 3. Opening and Closing Files

### 3.1 Three steps

Working with any file always has three steps:

1. **Open** the file, choosing its name and the mode.
2. **Read** from it or **write** to it.
3. **Close** it.

### 3.2 The three modes

| Mode | Meaning | If the file does not exist | If the file already exists |
|---|---|---|---|
| `"r"` | read only | error: `FileNotFoundError` | read from the beginning |
| `"w"` | write new content | the file is created | **all old content is erased** first |
| `"a"` | append (add to the end) | the file is created | old content is kept; new text goes at the end |

The mode is a short **string**, so it needs quotes. If you leave the mode out, Python uses `"r"`. In this course, always write the mode, so the reader can see what the program does.

### 3.3 The with statement

```text
with open("cities.txt", "r") as f:
    text = f.read()
# here the file is already closed
```

Each part:

| Part | Meaning |
|---|---|
| `open( )` | a built-in function that opens a file |
| `"cities.txt"` | the file name, as a string |
| `"r"` | the mode |
| `as f` | `f` is the name we give to the open file (any variable name works; `f` is common) |
| `with … :` | runs the indented block, then **closes the file automatically** |
| indented block | all the work with `f` happens here |

When the indented block ends, Python closes the file for you. Any variables you created inside the block (such as `text`) can still be used afterwards — only the file connection is closed.

### 3.4 Opening without with

You will also see this older style:

```python
f = open("cities.txt", "r")
text = f.read()
f.close()
print(text.upper())
```

```text
KUWAIT CITY
RIYADH
DOHA
MUSCAT
```

Here you must call `f.close()` yourself. If you forget, data you wrote may not be saved to the disk, and the file may stay locked. The `with` statement does this automatically, even if something goes wrong in the block. **In this course we always use `with`.**

---

## 4. Reading Files

There are several ways to read a file. They all give you **strings**.

### 4.1 read(): the whole file as one string

```python
with open("cities.txt", "r") as f:
    text = f.read()

print(text)
print(type(text), len(text))
```

```text
Kuwait City
Riyadh
Doha
Muscat

<class 'str'> 31
```

- `f.read()` returns the **entire** file as one string, including all the `\n` characters.
- The length is 31: the 27 letters and spaces of the four city names, plus 4 newline characters.
- The empty line in the output appears because the text already ends with `\n`, and `print` adds one more.

`read()` is useful when you want to work with all the text at once — for example, to count characters, change the text to capital letters, or check whether a word appears anywhere:

```python
with open("cities.txt", "r") as f:
    text = f.read()

print("Doha" in text)
print(text.count("a"))
```

```text
True
4
```

(`text.count("a")` counts the small letter "a": one each in Kuwait, Riyadh, Doha, and Muscat.)

### 4.2 A for loop: one line per round

A `for` loop over an open file gives **one line per round**:

```python
with open("cities.txt", "r") as f:
    for line in f:
        print(line)
```

```text
Kuwait City

Riyadh

Doha

Muscat
```

Why the empty lines? Each `line` **ends with `\n`** (for example, `"Riyadh\n"`), and `print` adds its own newline. So two newlines are printed after each city.

The solution is `strip()`, which removes spaces and newline characters from **both ends** of a string:

```python
with open("cities.txt", "r") as f:
    for line in f:
        city = line.strip()
        print(city, len(city))
```

```text
Kuwait City 11
Riyadh 6
Doha 4
Muscat 6
```

Notice that `strip()` only removes characters at the **ends**. The space in the middle of "Kuwait City" stays.

A `for` loop is the most common way to read a file, because you can process each line as you go, and it works even for very large files.

### 4.3 readlines(): a list of lines

```python
with open("cities.txt", "r") as f:
    lines = f.readlines()

print(lines)
print(len(lines))
print(lines[0].strip())
print(lines[-1].strip())
```

```text
['Kuwait City\n', 'Riyadh\n', 'Doha\n', 'Muscat\n']
4
Kuwait City
Muscat
```

- `readlines()` returns a **list of strings**, one item per line.
- Each item still ends with `\n`.
- Now you can use everything you know about lists: `len`, indexing, slicing, `in`, `sorted`, and so on.

### 4.4 readline(): just one line

`readline()` (without the "s") reads only the **next** line:

```python
with open("cities.txt", "r") as f:
    first = f.readline()
    second = f.readline()

print(first.strip())
print(second.strip())
```

```text
Kuwait City
Riyadh
```

Python remembers how far it has read in the file. The first call gives line 1, the next call gives line 2, and so on.

### 4.5 Summary of reading methods

| Code | Gives | Use it when… |
|---|---|---|
| `f.read()` | one string (the whole file) | you want all the text at once |
| `f.readlines()` | a list of lines | you need list tools (count, index, sort) |
| `f.readline()` | the next single line | you need only the first line or two |
| `for line in f:` | one line per round | you process the lines one by one (most common) |

### 4.6 Reading numbers

Everything read from a text file is a **string** — exactly like the result of `input()`. To calculate, convert each line:

```python
marks = []
with open("marks.txt", "r") as f:
    for line in f:
        marks.append(int(line.strip()))

print(marks)
print("Average:", sum(marks) / len(marks))
```

```text
[85, 72, 90, 64]
Average: 77.75
```

Step by step for the first line:

1. `line` is the string `"85\n"`.
2. `line.strip()` gives `"85"`.
3. `int("85")` gives the number `85`.
4. `marks.append(85)` adds it to the list.

Use `float(...)` instead of `int(...)` for numbers with decimals, such as prices.

What happens without `int`?

```python
with open("marks.txt", "r") as f:
    lines = f.readlines()

print(lines[0] + lines[1])
```

```text
85
72
```

The two strings `"85\n"` and `"72\n"` are **joined**, not added. Always convert before calculating.

---

## 5. Writing Files

### 5.1 Mode "w" and write()

```python
with open("hello.txt", "w") as f:
    f.write("Hello, Kuwait!\n")
    f.write("CS126 - Python\n")

print("File written.")
```

```text
File written.
```

The file `hello.txt` now contains:

<!-- file: hello.txt -->
```text
Hello, Kuwait!
CS126 - Python
```

Important points:

- Mode `"w"` **creates** the file if it does not exist.
- `f.write(text)` puts the string into the file. **Nothing appears on the screen.** To check the result, open the file in an editor, or read it back in Python.
- `write` does **not** add a newline. If you want each piece on its own line, end it with `"\n"`.
- Several `write` calls in **one** `with` block continue one after another in the same file.

### 5.2 write() accepts only strings

```text
total = 25
with open("total.txt", "w") as f:
    f.write(total)

TypeError: write() argument must be str, not int
```

Unlike `print`, `write` accepts exactly **one string**. Convert numbers with `str()` and join the pieces with `+`:

```python
total = 25
price = 1.5
with open("total.txt", "w") as f:
    f.write(str(total) + "\n")
    f.write("Price: " + str(price) + " KD\n")
```

<!-- file: total.txt -->
```text
25
Price: 1.5 KD
```

| | `print(...)` | `f.write(...)` |
|---|---|---|
| Goes to | the screen | the file |
| Accepts | any number of values of any type | exactly one string |
| Adds a newline at the end | yes | no |
| Puts spaces between values | yes | no (you build the string yourself) |

### 5.3 Mode "w" erases the file

```python
with open("scores.txt", "w") as f:
    f.write("Ali 90\n")

with open("scores.txt", "w") as f:
    f.write("Sara 95\n")
```

<!-- file: scores.txt -->
```text
Sara 95
```

"Ali 90" is gone. Each time a file is opened with `"w"`, it is **emptied immediately** — even if the program then writes nothing at all. This is useful when you want to create a fresh file (for example, today's report), but it is dangerous when you meant to keep the old data.

### 5.4 Mode "a": append to the end

The file `notes.txt` starts with one line:

<!-- file: fixture notes.txt -->
```text
Buy milk
```

```python
with open("notes.txt", "a") as f:
    f.write("Study Python\n")
    f.write("Call Ahmad\n")
```

<!-- file: notes.txt -->
```text
Buy milk
Study Python
Call Ahmad
```

- `"a"` keeps everything that is already in the file and writes new text at the **end**.
- If the file does not exist, `"a"` creates it.
- Every run of the program adds more lines. This makes `"a"` ideal for **logs**, **histories**, and lists that grow over time.

### 5.5 Writing a list with a loop

```python
gcc = ["Kuwait", "Saudi Arabia", "UAE",
       "Qatar", "Bahrain", "Oman"]

with open("gcc.txt", "w") as f:
    for country in gcc:
        f.write(country + "\n")

with open("gcc.txt", "r") as f:
    lines = f.readlines()
print("Countries saved:", len(lines))
```

```text
Countries saved: 6
```

<!-- file: gcc.txt -->
```text
Kuwait
Saudi Arabia
UAE
Qatar
Bahrain
Oman
```

The loop writes one line per item. Reading the file back is a simple way to check that everything was saved.

### 5.6 Saving what the user types

<!-- inputs: Rice|Dates|Laban|done -->
```python
with open("shopping.txt", "w") as f:
    while True:
        item = input("Item (or done): ")
        if item == "done":
            break
        f.write(item + "\n")

with open("shopping.txt", "r") as f:
    print("Your list:")
    print(f.read())
```

```text
Item (or done): Rice
Item (or done): Dates
Item (or done): Laban
Item (or done): done
Your list:
Rice
Dates
Laban
```

1. The file is opened **once**, in `"w"` mode, before the loop.
2. Each item the user types is written on its own line.
3. When the user types `done`, `break` runs **before** `f.write`, so "done" is not saved.
4. When the first `with` block ends, the file is closed and saved.
5. The second `with` block opens the same file in `"r"` mode and prints its content.

---

## 6. Files and Functions

The file name can be a **parameter**, so one function can work with any file:

```python
def save_list(filename, items):
    with open(filename, "w") as f:
        for item in items:
            f.write(str(item) + "\n")

def load_list(filename):
    result = []
    with open(filename, "r") as f:
        for line in f:
            result.append(line.strip())
    return result

mine = ["CS126", "MATH101", "ENG110"]
save_list("courses.txt", mine)
courses = load_list("courses.txt")
print(courses)
print("CS126" in courses)
```

```text
['CS126', 'MATH101', 'ENG110']
True
```

- `save_list` is a **void** function: its job is to write a file.
- `load_list` **returns** a list of clean strings (no `\n`), ready to use.
- `str(item)` lets `save_list` work with numbers as well as strings.
- `load_list` always returns **strings**. If the file holds numbers, convert each item with `int()` or `float()`.

These two functions are a pair: whatever `save_list` writes, `load_list` can read back.

---

## 7. Quick Reference

| Task | Code |
|---|---|
| Read the whole file | `with open("a.txt", "r") as f:` / `text = f.read()` |
| Read line by line | `for line in f:` / `line = line.strip()` |
| Read all lines into a list | `lines = f.readlines()` |
| Read one line | `first = f.readline()` |
| Write (replace the file) | `with open("a.txt", "w") as f:` / `f.write("text\n")` |
| Append (add to the end) | `with open("a.txt", "a") as f:` / `f.write("more\n")` |
| Write a number | `f.write(str(25) + "\n")` |
| Read a number | `n = int(line.strip())` |

---

## 8. Worked Examples

### 8.1 A marks report

```python
marks = []
with open("marks.txt", "r") as f:
    for line in f:
        marks.append(int(line.strip()))

avg = sum(marks) / len(marks)

with open("report.txt", "w") as f:
    f.write("Students: " + str(len(marks)) + "\n")
    f.write("Highest: " + str(max(marks)) + "\n")
    f.write("Lowest: " + str(min(marks)) + "\n")
    f.write("Average: " + str(avg) + "\n")

print("Report saved.")
```

```text
Report saved.
```

<!-- file: report.txt -->
```text
Students: 4
Highest: 90
Lowest: 64
Average: 77.75
```

This is the input → process → output model, with files at both ends:

1. **Input (read):** each line of `marks.txt` is stripped, converted to `int`, and added to a list.
2. **Process:** `sum`, `len`, `max`, and `min` calculate the results.
3. **Output (write):** each result is converted with `str()`, joined with a label, and written on its own line.

### 8.2 A visit counter: read, then write

The file `counter.txt` contains a single number:

<!-- file: fixture counter.txt -->
```text
4
```

```python
with open("counter.txt", "r") as f:
    count = int(f.read().strip())

count = count + 1
print("Visit number", count)

with open("counter.txt", "w") as f:
    f.write(str(count) + "\n")
```

```text
Visit number 5
```

<!-- file: counter.txt -->
```text
5
```

1. Open in `"r"` mode and read the old number. `f.read()` gives `"4\n"`; `strip()` gives `"4"`; `int` gives 4.
2. Add 1 in memory: 5.
3. Open in `"w"` mode — the old 4 is erased — and write 5.

Each time the program runs, the number increases: 5, 6, 7, … The value **survives between runs** because it is stored in a file. This is how a game remembers a high score, or an app remembers your settings. Here `"w"` is the correct mode, because we **want** to replace the old number.

### 8.3 Copying only some lines

```python
count = 0
with open("cities.txt", "r") as src:
    with open("long_names.txt", "w") as dst:
        for line in src:
            city = line.strip()
            if len(city) > 5:
                dst.write(city + "\n")
                count = count + 1

print(count, "cities copied")
```

```text
3 cities copied
```

<!-- file: long_names.txt -->
```text
Kuwait City
Riyadh
Muscat
```

- Two files are open at the same time: `src` (the **source**, for reading) and `dst` (the **destination**, for writing).
- For each line: strip it, check its length, and write it only if the name has more than 5 characters. "Doha" is skipped.
- The original `cities.txt` is **not changed**.

Read → check with `if` → write is a very common pattern with files.

---

## 9. Important Notes

- Always use `with open(...) as f:` so the file is closed automatically.
- Do all reading and writing **inside** the indented `with` block.
- Choose the mode carefully: `"r"` reads, `"w"` **erases** and writes, `"a"` adds to the end.
- Only `"w"` and `"a"` create missing files; `"r"` gives `FileNotFoundError`.
- Every line you read ends with `\n` (except possibly the last line of a file). Use `strip()`.
- Everything read from a text file is a **string**. Convert with `int()` or `float()` before calculating.
- `write()` needs **one string** and does **not** add `\n`.
- Keep your text files in the **same folder** as your program. The folder that Python looks in is the **current working directory**; in most editors, it is the folder of the program you run.
- **Arabic text:** if your file contains Arabic (or other non-English) letters, add `encoding="utf-8"` when you open it, for example `open("names.txt", "w", encoding="utf-8")`. Use the same encoding when you read the file back. Without it, some computers show strange characters or give an error.

---

## 10. Common Mistakes

### Mistake 1: FileNotFoundError

```text
with open("citys.txt", "r") as f:
    print(f.read())

FileNotFoundError: [Errno 2] No such file or directory: 'citys.txt'
```

Causes: a spelling mistake in the name, a wrong extension (`cities.text` instead of `cities.txt`), or the file is in a different folder from the program. **Fix:** check the name carefully and keep the file next to your `.py` file.

### Mistake 2: Forgetting "\n"

```python
with open("days.txt", "w") as f:
    f.write("Sunday")
    f.write("Monday")
```

<!-- file: days.txt -->
```text
SundayMonday
```

`write` does not add a newline, so both words end up on one line. **Fix:** `f.write("Sunday\n")` and `f.write("Monday\n")`.

### Mistake 3: Writing a number

```text
f.write(25)

TypeError: write() argument must be str, not int
```

**Fix:** `f.write(str(25) + "\n")`.

### Mistake 4: Forgetting strip()

```python
with open("cities.txt", "r") as f:
    lines = f.readlines()

print("Doha" in lines)
```

```text
False
```

The list contains `"Doha\n"`, not `"Doha"`. **Fix:** strip each line before comparing:

```python
cities = []
with open("cities.txt", "r") as f:
    for line in f:
        cities.append(line.strip())

print("Doha" in cities)
```

```text
True
```

### Mistake 5: Using "w" instead of "a"

```python
# Goal: add a new mark to marks.txt
with open("marks.txt", "w") as f:
    f.write("77\n")
```

<!-- file: marks.txt -->
```text
77
```

The four old marks were erased. **Fix:** use `"a"`:

```python
with open("marks.txt", "a") as f:
    f.write("77\n")
```

<!-- file: marks.txt -->
```text
85
72
90
64
77
```

### Mistake 6: Using the file after the with block

```text
with open("cities.txt", "r") as f:
    first = f.readline()
print(f.read())

ValueError: I/O operation on closed file.
```

`print(f.read())` is not indented, so it runs after the `with` block, when the file is already closed. **Fix:** indent it so it is inside the block — or save what you need in a variable inside the block and use the variable afterwards.

### Mistake 7: Calculating with strings

```text
with open("marks.txt", "r") as f:
    for line in f:
        if line >= 80:
            print(line)

TypeError: '>=' not supported between instances of 'str' and 'int'
```

**Fix:** `if int(line.strip()) >= 80:`.

---

## 11. Mini Practice Questions

**Q1.** Which mode creates a file if it does not exist, but keeps the old content if it does?

**Q2.** What is the type of the value returned by `f.read()`? By `f.readlines()`?

**Q3.** A file contains three lines: `a`, `b`, `c`. What is `len(f.read())`?

**Q4.** What is in `x.txt` after this code?

```text
with open("x.txt", "w") as f:
    f.write("A\n")
with open("x.txt", "a") as f:
    f.write("B\n")
with open("x.txt", "w") as f:
    f.write("C\n")
```

**Q5.** Why do we use `line.strip()` before `int(...)`?

### Answers

1. `"a"` (append).
2. `str` (one string); `list` (a list of strings).
3. 6 — three letters and three newline characters.
4. Only `C`. The last `"w"` erased `A` and `B`.
5. To remove the newline character (and any spaces), leaving only the digits. (In fact `int()` also accepts surrounding whitespace, but stripping first is a good, clear habit — and it is **required** when you compare strings.)

---

## 12. Ask AI to Help You Understand

```text
Explain the difference between the file modes "r", "w", and "a" in Python,
with one short example for each. Show what the file contains after each example.
```

```text
Why do lines read from a file in Python end with "\n"? Show me what happens when
I print them with and without strip(). Use a file with three city names.
```

```text
Give me three small Python exercises about reading and writing text files.
Tell me what the input file should contain. Give hints first, and do not show
the solutions unless I ask.
```

```text
My program gives this error when I open a file: [paste the error here].
Explain what the error means and list the most likely causes. Do not rewrite my program.
```

> **Remember:** Always run the code yourself, and open the file afterwards to check what was really written.

---

## 13. Summary

- Files keep data **after** the program ends; variables in RAM do not.
- A text file is one long string of characters; `\n` marks the end of each line.
- Use `with open(name, mode) as f:` — the file closes automatically at the end of the block.
- Modes: `"r"` read, `"w"` write (**erases** first), `"a"` append (adds to the end).
- Read with `f.read()` (one string), `f.readlines()` (a list), `f.readline()` (one line), or `for line in f:` (line by line).
- Use `line.strip()` to remove the newline, and `int()` / `float()` to get numbers.
- `f.write()` needs one **string** and does not add `"\n"` — add it yourself, and use `str()` for numbers.

---

## Basic Exercises

> Exercises 1–12 are the same as in the slides. Exercises 13–15 are extra practice. Unless an exercise says otherwise, `cities.txt` contains Kuwait City, Riyadh, Doha, Muscat, and `marks.txt` contains 85, 72, 90, 64 (one per line).

**Exercise 1.** Which mode (`"r"`, `"w"`, `"a"`) should you use to:

1. show the students saved in a file?
2. start a new report, removing the old one?
3. add a new score to the end of a history file?

**Exercise 2.** `colors.txt` contains `red`, `green`, `blue` (one per line). Predict the output.

```text
with open("colors.txt", "r") as f:
    lines = f.readlines()
print(len(lines))
print(lines[1].strip())
```

**Exercise 3.** What is in `a.txt` after this code runs?

```text
with open("a.txt", "w") as f:
    f.write("One")
    f.write("Two\n")
    f.write("Three\n")
```

**Exercise 4.** Find and fix the error.

```text
age = 19
with open("age.txt", "w") as f:
    f.write(age)
```

## Practice Exercises

**Exercise 5.** Write a program that writes the six GCC countries to `gcc.txt`, one per line, using a list and a loop.

**Exercise 6.** Read `gcc.txt` and print each country with its line number: `1. Kuwait`, `2. Saudi Arabia`, and so on.

**Exercise 7.** Read the numbers in `marks.txt` and print how many are **80 or more**.

**Exercise 8.** Ask the user for a note with `input()`, **append** it to `notes.txt`, then print the whole file. (`notes.txt` starts with the line `Buy milk`.)

**Exercise 13.** Read `cities.txt` and print the number of lines and the total number of characters in the city names (not counting the newline characters).

**Exercise 14.** Write the multiplication table of 7 (from 7 x 1 to 7 x 10) to `table7.txt`, one line each, in the form `7 x 3 = 21`.

## Challenge Exercises

**Exercise 9.** Write a function `count_lines(filename)` that returns the number of lines in a file. Test it with `cities.txt`.

**Exercise 10.** Read `cities.txt` and write the same cities in CAPITAL letters to `cities_upper.txt`.

**Exercise 11.** Write a function `in_file(filename, word)` that returns `True` if any line of the file (after `strip()`) equals `word`, and `False` otherwise. Test with "Doha" and "Abha".

**Exercise 12.** Read `marks.txt` and write `results.txt` with one line per mark, such as `85 Pass` or `64 Fail` (pass = 70 or more), and a last line `Average: …`.

**Exercise 15.** Write a function `longest_line(filename)` that returns the longest line of a file (after `strip()`). Test it with `cities.txt`.

---

# Exercise Solutions

### Solution 1

1. `"r"` — we only read.
2. `"w"` — the old report should be erased.
3. `"a"` — keep the old scores and add the new one at the end.

### Solution 2

```text
3
green
```

The file has three lines, so the list has three items. Index 1 is the **second** line, `"green\n"`; `strip()` removes the newline.

### Solution 3

```python
with open("a.txt", "w") as f:
    f.write("One")
    f.write("Two\n")
    f.write("Three\n")
```

<!-- file: a.txt -->
```text
OneTwo
Three
```

"One" has no `"\n"` after it, so "Two" continues on the same line.

### Solution 4

`write` needs a string, but `age` is an `int`. Convert it, and add a newline:

```python
age = 19
with open("age.txt", "w") as f:
    f.write(str(age) + "\n")
```

<!-- file: age.txt -->
```text
19
```

### Solution 5

```python
gcc = ["Kuwait", "Saudi Arabia", "UAE",
       "Qatar", "Bahrain", "Oman"]
with open("gcc.txt", "w") as f:
    for country in gcc:
        f.write(country + "\n")
```

<!-- file: gcc.txt -->
```text
Kuwait
Saudi Arabia
UAE
Qatar
Bahrain
Oman
```

### Solution 6

```python
number = 1
with open("gcc.txt", "r") as f:
    for line in f:
        print(str(number) + ".", line.strip())
        number = number + 1
```

```text
1. Kuwait
2. Saudi Arabia
3. UAE
4. Qatar
5. Bahrain
6. Oman
```

A counter variable gives each line its number. `str(number) + "."` joins the number and the dot without a space.

### Solution 7

```python
count = 0
with open("marks.txt", "r") as f:
    for line in f:
        if int(line.strip()) >= 80:
            count = count + 1
print("80 or more:", count)
```

```text
80 or more: 2
```

85 and 90 are 80 or more. Without `int`, Python would try to compare a string with a number and stop with a `TypeError`.

### Solution 8

<!-- inputs: Study Python -->
```python
note = input("New note: ")
with open("notes.txt", "a") as f:
    f.write(note + "\n")

with open("notes.txt", "r") as f:
    print(f.read())
```

```text
New note: Study Python
Buy milk
Study Python
```

<!-- file: notes.txt -->
```text
Buy milk
Study Python
```

Because the mode is `"a"`, "Buy milk" is kept and the new note is added after it.

### Solution 9

```python
def count_lines(filename):
    with open(filename, "r") as f:
        lines = f.readlines()
    return len(lines)

print(count_lines("cities.txt"))
```

```text
4
```

The `return` is after the `with` block. The file is closed, but the list `lines` is a normal variable and can still be used.

### Solution 10

```python
with open("cities.txt", "r") as src:
    with open("cities_upper.txt", "w") as dst:
        for line in src:
            dst.write(line.strip().upper() + "\n")
```

<!-- file: cities_upper.txt -->
```text
KUWAIT CITY
RIYADH
DOHA
MUSCAT
```

Another correct way: read the whole file with `read()`, then write `text.upper()` in one call.

### Solution 11

```python
def in_file(filename, word):
    with open(filename, "r") as f:
        for line in f:
            if line.strip() == word:
                return True
    return False

print(in_file("cities.txt", "Doha"))
print(in_file("cities.txt", "Abha"))
```

```text
True
False
```

This is the search pattern from the advanced functions lecture: return `True` as soon as the word is found, and `False` only after checking every line. Returning from inside a `with` block is fine — the file is still closed automatically.

### Solution 12

```python
marks = []
with open("marks.txt", "r") as f:
    for line in f:
        marks.append(int(line.strip()))
with open("results.txt", "w") as f:
    for m in marks:
        if m >= 70:
            f.write(str(m) + " Pass\n")
        else:
            f.write(str(m) + " Fail\n")
    avg = sum(marks) / len(marks)
    f.write("Average: " + str(avg) + "\n")
```

<!-- file: results.txt -->
```text
85 Pass
72 Pass
90 Pass
64 Fail
Average: 77.75
```

The marks are read into a list first, so they can be used twice: once for the Pass/Fail lines and once for the average.

### Solution 13

```python
lines = 0
chars = 0
with open("cities.txt", "r") as f:
    for line in f:
        lines = lines + 1
        chars = chars + len(line.strip())
print("Lines:", lines)
print("Characters:", chars)
```

```text
Lines: 4
Characters: 27
```

`len(line.strip())` counts the characters without the newline (11 + 6 + 4 + 6 = 27). The space in "Kuwait City" is counted, because it is a real character in the name.

### Solution 14

```python
with open("table7.txt", "w") as f:
    for k in range(1, 11):
        f.write("7 x " + str(k) + " = " + str(7 * k) + "\n")
```

<!-- file: table7.txt -->
```text
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
7 x 4 = 28
7 x 5 = 35
7 x 6 = 42
7 x 7 = 49
7 x 8 = 56
7 x 9 = 63
7 x 10 = 70
```

### Solution 15

```python
def longest_line(filename):
    longest = ""
    with open(filename, "r") as f:
        for line in f:
            text = line.strip()
            if len(text) > len(longest):
                longest = text
    return longest

print(longest_line("cities.txt"))
```

```text
Kuwait City
```

`longest` starts as an empty string (length 0), so the first line always replaces it. After that, a line replaces it only if it is longer.
