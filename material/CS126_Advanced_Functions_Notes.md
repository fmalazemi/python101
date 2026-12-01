# CS126 – Introduction to Python

## Advanced Functions: Using if Statements and Loops Inside Functions

**Instructor:** Dr. Fawaz Alazemi

---

## Learning Objectives

After studying these notes, you should be able to:

1. Write functions that make decisions with `if` / `elif` / `else`, and make sure every path returns a value.
2. Write functions that return `True` or `False`.
3. Write functions that use `for` and `while` loops to process lists, strings, and numbers.
4. Use the common patterns inside functions: **total**, **count**, **filter**, **search**, **find the largest/smallest**, and **validate input**.
5. Use `return` inside a loop to stop early, and know when `return` must come after the loop.
6. Build a program from several small functions that call each other.
7. Trace these functions step by step, and avoid the common mistakes with `return`, counters, and indentation.

---

## 1. Introduction

### 1.1 What we know so far

In the previous lecture, we learned how to:

- define a function with `def name(parameters):`;
- call it with `name(arguments)`;
- send a value back with `return` (which also ends the function);
- write void functions, which return `None`;
- return several values as a tuple, and unpack them.

```python
def rectangle_area(width, height):
    return width * height

def show_total(total):
    print("Total:", total, "KD")

def split_time(minutes):
    return minutes // 60, minutes % 60

a = rectangle_area(4, 3)
show_total(a)
h, m = split_time(135)
print(h, m)
```

```text
Total: 12 KD
2 15
```

All of those functions had short bodies: one or two calculations. But a function body is just normal Python code, so it can contain **anything** you have learned — `if` statements, `for` and `while` loops, lists, strings, and calls to other functions.

### 1.2 Why put loops and decisions inside functions?

```python
def count_passed(marks):
    count = 0
    for m in marks:
        if m >= 60:
            count = count + 1
    return count

cs126 = [72, 45, 88, 59, 91]
math101 = [60, 33, 77]
print(count_passed(cs126))
print(count_passed(math101))
```

```text
3
2
```

- The loop and the `if` are written **once**, inside the function.
- They can be used for **any** list of marks, as many times as we want.
- The main program reads almost like English: `count_passed(cs126)`.

The function hides the **details** (how to count) behind a **name** (what it does). When you read `count_passed(cs126)`, you do not need to think about the loop — you only need to know what the function gives back. This is the real power of functions: they let us build bigger programs out of small, understandable pieces.

---

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **Branch** | One of the paths in an `if` / `elif` / `else` statement |
| **Accumulator** | A variable that collects a result during a loop (a total, a count, a list) |
| **Counter** | An accumulator that counts how many times something happens |
| **Filter** | Keep only the items that pass a test, in a new list |
| **Search** | Look through items until a wanted item is found |
| **Early return** | A `return` inside a loop that ends the function before the loop finishes |
| **Validation** | Checking that a value is acceptable (for example, a mark between 0 and 100) |
| **Helper function** | A small function that is called by another function |

---

## 3. Decisions Inside a Function

### 3.1 One return in each branch

```python
def ticket_price(age):
    if age < 5:
        return 0          # free
    elif age < 18:
        return 2.5        # child
    elif age >= 60:
        return 2.0        # senior
    else:
        return 4.0        # adult

print(ticket_price(3), ticket_price(12))
print(ticket_price(30), ticket_price(65))
```

```text
0 2.5
4.0 2.0
```

How Python handles `ticket_price(12)`:

1. `age` gets the value 12.
2. `12 < 5` is False, so the first branch is skipped.
3. `12 < 18` is True, so `return 2.5` runs.
4. `return` ends the function at once. The other conditions are **not checked**.

The conditions are checked **from top to bottom**, and the **first** true one wins. The order matters: if `age >= 60` were checked before `age < 18`, nothing would change here, but in other functions a different order can give different answers.

### 3.2 Every path must return a value

If no branch returns, the function reaches its end without a `return`, and the result is `None`:

```python
def check(n):
    if n > 10:
        return "big"
    elif n > 5:
        return "medium"

print(check(20))
print(check(3))
```

```text
big
None
```

For 3, neither condition is True, so nothing is returned. To avoid this, end with an `else`, or put a final `return` after the `if` statement:

```python
def describe(temp):
    if temp >= 45:
        return "Very hot"
    elif temp >= 30:
        return "Hot"
    return "Pleasant"

print(describe(48))
print(describe(30))
print(describe(22))
```

```text
Very hot
Hot
Pleasant
```

The last `return "Pleasant"` runs only if neither `return` above it ran. Because a `return` ends the function, this works exactly like an `else`.

### 3.3 Functions that return True or False

Many useful functions answer a yes/no question. Their names often start with `is_` or `has_`.

```python
def is_valid_mark(mark):
    return 0 <= mark <= 100

def is_weekend(day):
    return day in ("Friday", "Saturday")

print(is_valid_mark(85), is_valid_mark(120))
print(is_weekend("Friday"), is_weekend("Monday"))

if is_valid_mark(85):
    print("Mark saved")
```

```text
True False
True False
Mark saved
```

A comparison such as `0 <= mark <= 100` is **already** `True` or `False`, so it can be returned directly. This longer version is also correct, but not necessary:

```python
def is_valid_mark(mark):
    if 0 <= mark <= 100:
        return True
    else:
        return False

print(is_valid_mark(50))
```

```text
True
```

Because these functions return a boolean, a call can be used directly as the condition of an `if` or a `while`.

---

## 4. for Loops Inside a Function

Most loop-based functions follow the same three-step shape:

1. **Before the loop:** create the result variable (`total = 0`, `count = 0`, `result = []`).
2. **Inside the loop:** update it for each item.
3. **After the loop:** `return` it.

### 4.1 The total pattern

```python
def list_total(prices):
    total = 0
    for p in prices:
        total = total + p
    return total      # after the loop

basket = [1.5, 0.75, 3.25]
print(list_total(basket))
print(list_total([]))
```

```text
5.5
0
```

| Round | `p` | `total` |
|---|---|---|
| start | — | 0 |
| 1 | 1.5 | 1.5 |
| 2 | 0.75 | 2.25 |
| 3 | 3.25 | 5.5 |
| after the loop | | **return 5.5** |

Look carefully at the indentation of `return total`. It is at the **same level as `for`**, so it is **not** part of the loop body. It runs **once**, after the loop has finished. For an empty list, the loop body never runs, and the function returns the starting value, 0.

(Python's built-in `sum()` does the same job. Writing it yourself shows how the pattern works, and the same pattern can do things `sum()` cannot, such as adding only some of the items.)

### 4.2 The count pattern

The count pattern is the total pattern with an `if` inside the loop. We add 1 only when the condition is True — see `count_passed` in Section 1.2.

```python
def count_long(words):
    count = 0
    for w in words:
        if len(w) > 4:
            count = count + 1
    return count

cities = ["Doha", "Muscat", "Riyadh", "Abha"]
print(count_long(cities))
```

```text
2
```

Only "Muscat" and "Riyadh" have more than 4 letters.

### 4.3 The filter pattern: building and returning a new list

```python
def hot_days(temps, limit):
    result = []
    for t in temps:
        if t > limit:
            result.append(t)
    return result

week = [44, 51, 47, 53, 50]
print(hot_days(week, 50))
print(hot_days(week, 45))
print(len(hot_days(week, 60)))
```

```text
[51, 53]
[51, 47, 53, 50]
0
```

- Start with an **empty list**.
- In the loop, `append` each item that passes the test.
- **Return the list** after the loop.

Notes:

- The second parameter, `limit`, makes the function flexible: the same function works for 50, 45, or any other limit.
- The original list `week` is **not changed**. The function builds a **new** list.
- The returned list is a normal list, so we can use `len`, indexing, `sum`, and so on, on the result.

The same function can be written with a list comprehension, which you learned earlier:

```python
def hot_days(temps, limit):
    return [t for t in temps if t > limit]

print(hot_days([44, 51, 47, 53, 50], 50))
```

```text
[51, 53]
```

A function can also build a list by **changing** each item instead of filtering:

```python
def doubles(nums):
    result = []
    for n in nums:
        result.append(n * 2)
    return result

d = doubles([1, 5, 10])
print(d, sum(d))
```

```text
[2, 10, 20] 32
```

### 4.4 Loops over strings

A `for` loop over a string visits one character at a time:

```python
def count_vowels(text):
    count = 0
    for ch in text.lower():
        if ch in "aeiou":
            count = count + 1
    return count

print(count_vowels("Kuwait"))
print(count_vowels("AIRPORT"))
print(count_vowels("gym"))
```

```text
3
3
0
```

- `text.lower()` makes all letters small, so capital vowels are counted too.
- `ch in "aeiou"` checks whether the character is one of the five vowels.

Trace for `"Kuwait"`:

| `ch` | k | u | w | a | i | t |
|---|---|---|---|---|---|---|
| `count` after | 0 | 1 | 1 | 2 | 3 | 3 |

### 4.5 Finding the largest or smallest value

To find the largest value yourself, start with the **first item** and replace it whenever a bigger item appears:

```python
def largest(nums):
    biggest = nums[0]
    for n in nums:
        if n > biggest:
            biggest = n
    return biggest

print(largest([12, 45, 7, 30]))
print(largest([-8, -3, -12]))
```

```text
45
-3
```

Why start with `nums[0]` and not with 0? Because for a list of negative numbers, such as `[-8, -3, -12]`, a start value of 0 would stay the "largest", which is wrong. Starting with a real item from the list is always safe. (The list must not be empty, because `nums[0]` would then cause an `IndexError`.)

### 4.6 One loop, several results

One loop can update several accumulators at the same time, and the function can return all of them:

```python
def analyse(marks):
    highest = marks[0]
    lowest = marks[0]
    passed = 0
    for m in marks:
        if m > highest:
            highest = m
        if m < lowest:
            lowest = m
        if m >= 60:
            passed = passed + 1
    return highest, lowest, passed

hi, lo, p = analyse([72, 95, 58, 88, 41])
print("Highest:", hi, "Lowest:", lo)
print("Passed:", p)
```

```text
Highest: 95 Lowest: 41
Passed: 3
```

Notice that the three checks are **separate `if` statements**, not `if` / `elif`. Each mark must be checked for **all three** things. With `elif`, a mark that is a new highest would never be counted as passed.

---

## 5. return Inside a Loop

### 5.1 Stopping as soon as you know the answer

`return` ends the **whole function** — so when it is inside a loop, it also ends the loop. This is very useful for **searching**:

```python
def find_index(ids, target):
    for i in range(len(ids)):
        if ids[i] == target:
            return i    # found
    return -1           # not found

ids = [2301, 2315, 2342, 2367]
print(find_index(ids, 2342))
print(find_index(ids, 2399))
```

```text
2
-1
```

Step by step for `find_index(ids, 2342)`:

1. `i = 0`: 2301 is not 2342.
2. `i = 1`: 2315 is not 2342.
3. `i = 2`: 2342 matches → `return 2`. The function ends; index 3 is never checked.

For `2399`, no item matches, so the loop finishes normally, and Python reaches `return -1` after the loop. The value -1 is a common way to say "not found", because it can never be a real index.

In the break-and-continue lecture, we needed a **flag** variable and `break` for this kind of search. Inside a function, an early `return` does both jobs at once: it stops the loop **and** gives back the answer.

### 5.2 Yes/no questions with early return

```python
def is_prime(n):
    if n < 2:
        return False
    for d in range(2, n):
        if n % d == 0:
            return False   # divisor
    return True            # none found

print(is_prime(13))
print(is_prime(21))
print(is_prime(1))
```

```text
True
False
False
```

The pattern:

1. Handle special cases first (numbers below 2 are not prime).
2. Loop through the possibilities.
3. If one item **proves** the answer, return it at once.
4. If the loop finishes without finding such an item, return the **other** answer.

For 21: `d = 2` → 21 % 2 is 1, no; `d = 3` → 21 % 3 is 0 → `return False`. The loop never reaches 4, 5, and so on.

### 5.3 The key rule: "yes" inside, "no" after

One item can prove "yes, there is one". But you can only say "no, there is none" after checking **all** the items — that is, **after** the loop:

```python
def has_negative(nums):
    for n in nums:
        if n < 0:
            return True
    return False

print(has_negative([3, 8, -2]))
print(has_negative([3, 8, 2]))
```

```text
True
False
```

(Or the reverse: one item can prove "no, not all are valid", but "yes, all are valid" is only known after the loop.)

---

## 6. while Loops Inside a Function

### 6.1 Working with the digits of a number

Use `while` when you do not know in advance how many rounds are needed.

```python
def digit_sum(n):
    total = 0
    while n > 0:
        total = total + n % 10
        n = n // 10
    return total

print(digit_sum(2026))
print(digit_sum(7))
```

```text
10
7
```

- `n % 10` gives the **last digit** of `n`.
- `n // 10` **removes** the last digit.

| `n` at start of round | `n % 10` | `total` | `n // 10` |
|---|---|---|---|
| 2026 | 6 | 6 | 202 |
| 202 | 2 | 8 | 20 |
| 20 | 0 | 8 | 2 |
| 2 | 2 | 10 | 0 |

When `n` becomes 0, the loop stops and the total, 10, is returned.

The function changes its parameter `n`. That is allowed, and it does **not** change any variable outside the function:

```python
def digit_sum(n):
    total = 0
    while n > 0:
        total = total + n % 10
        n = n // 10
    return total

year = 2026
print(digit_sum(year))
print(year)
```

```text
10
2026
```

### 6.2 A function that asks until the input is valid

<!-- inputs: 120|-4|85 -->
```python
def get_mark():
    while True:
        mark = int(input("Mark (0-100): "))
        if 0 <= mark <= 100:
            return mark     # valid
        print("Invalid. Try again.")

m = get_mark()
print("Saved:", m)
```

```text
Mark (0-100): 120
Invalid. Try again.
Mark (0-100): -4
Invalid. Try again.
Mark (0-100): 85
Saved: 85
```

- The function has **no parameters**: it gets its data from the user.
- `while True` repeats forever, and the `return` is the only way out. It runs only when the mark is valid.
- The main program receives a value that is **guaranteed** to be between 0 and 100.

Every part of a program that needs a mark can now simply call `get_mark()`. The checking is written only once.

---

## 7. Functions That Call Other Functions

Big programs are built from **small functions** that each do one job. A function can call any function that is already defined.

```python
def average(marks):
    return sum(marks) / len(marks)

def letter_grade(mark):
    if mark >= 90:
        return "A"
    elif mark >= 75:
        return "B"
    elif mark >= 60:
        return "C"
    return "F"

def class_summary(marks):
    avg = average(marks)
    print("Average:", avg)
    print("Class grade:", letter_grade(avg))

class_summary([72, 95, 58, 88])
```

```text
Average: 78.25
Class grade: B
```

What happens:

1. `class_summary` is called with the list.
2. It calls `average(marks)`, which returns 78.25.
3. It prints the average.
4. It calls `letter_grade(78.25)`, which returns `"B"` (78.25 is not ≥ 90, but it is ≥ 75).
5. It prints the class grade.

Why split the work like this?

- Each function is **short** and easy to understand.
- Each function can be **tested alone**: you can check `letter_grade(78.25)` without the rest of the program.
- Functions can be **reused**: `letter_grade` works for one student or for a whole class.

A useful habit: a function that **calculates** something should **return** it; a function that **shows** a report can be void and call the calculating functions.

---

## 8. Quick Reference: Patterns Inside Functions

| Pattern | Shape of the body | Example |
|---|---|---|
| **Decide** | `if … return A` / `elif … return B` / `else: return C` | `ticket_price(age)` |
| **Yes / No** | `return condition` | `is_valid_mark(m)` |
| **Total** | `total = 0` → loop: `total = total + x` → `return total` | `list_total(prices)` |
| **Count** | `count = 0` → loop: `if …: count = count + 1` → `return count` | `count_passed(marks)` |
| **Filter** | `result = []` → loop: `if …: result.append(x)` → `return result` | `hot_days(temps, 50)` |
| **Largest / smallest** | `best = items[0]` → loop: `if better: best = x` → `return best` | `largest(nums)` |
| **Search** | loop: `if found: return it` → after loop: `return -1` / `False` | `find_index(ids, x)` |
| **Validate** | `while True:` get input → `if valid: return it` | `get_mark()` |

In every loop pattern except **search** and **validate**, the `return` comes **after** the loop.

---

## 9. Worked Examples

### 9.1 A class grade report

```python
def letter_grade(mark):
    if mark >= 90:
        return "A"
    elif mark >= 75:
        return "B"
    elif mark >= 60:
        return "C"
    return "F"

def print_report(names, marks):
    failed = 0
    for i in range(len(names)):
        grade = letter_grade(marks[i])
        print(names[i], marks[i], grade)
        if grade == "F":
            failed = failed + 1
    print("Students who failed:", failed)

print_report(["Noor", "Fahad", "Dana"], [93, 52, 78])
```

```text
Noor 93 A
Fahad 52 F
Dana 78 B
Students who failed: 1
```

1. `letter_grade` makes a decision for **one** mark.
2. `print_report` loops over **all** students. It uses `range(len(names))` so that the same index `i` gives both the name and the mark of the same student.
3. For each student it calls `letter_grade`, prints a line, and counts the F grades.
4. After the loop, it prints the number of failed students.

`print_report` is a void function, because its job is to **show** a report.

### 9.2 Electricity bills for several months

(The prices in this example are made up for practice.)

```python
def month_bill(units):
    if units <= 3000:
        return units * 0.002
    else:
        return 3000 * 0.002 + (units - 3000) * 0.005

def summer_report(readings):
    total = 0
    highest = 0
    for u in readings:
        bill = month_bill(u)
        total = total + bill
        if bill > highest:
            highest = bill
    return round(total, 3), round(highest, 3)

t, h = summer_report([2500, 4000, 5200, 3000])
print("Total:", t, "KD")
print("Highest month:", h, "KD")
```

```text
Total: 39.0 KD
Highest month: 17.0 KD
```

| Units | Calculation | Bill (KD) |
|---|---|---|
| 2500 | 2500 × 0.002 | 5.0 |
| 4000 | 3000 × 0.002 + 1000 × 0.005 | 11.0 |
| 5200 | 3000 × 0.002 + 2200 × 0.005 | 17.0 |
| 3000 | 3000 × 0.002 | 6.0 |

- The **decision** (which price applies) lives in `month_bill`.
- The **loop** over the months lives in `summer_report`, which calls `month_bill` once for each month.
- `summer_report` uses two accumulators (total and highest) and returns both as a tuple.

Here `highest` can safely start at 0, because a bill can never be negative.

### 9.3 Password strength

This example uses two string methods that are new:

- `ch.isdigit()` returns `True` if `ch` is a digit (`"0"` to `"9"`).
- `ch.isupper()` returns `True` if `ch` is a capital letter.

```python
def password_strength(pw):
    digits = 0
    capitals = 0
    for ch in pw:
        if ch.isdigit():
            digits = digits + 1
        elif ch.isupper():
            capitals = capitals + 1
    if len(pw) < 8:
        return "Weak"
    elif digits > 0 and capitals > 0:
        return "Strong"
    else:
        return "Medium"

print(password_strength("kw2026"))
print(password_strength("kuwaitcity"))
print(password_strength("Kuwait2026"))
```

```text
Weak
Medium
Strong
```

The function works in two steps:

1. **Loop:** count the digits and capital letters.
2. **Decide (after the loop):** use the counts and the length to choose the answer.

- "kw2026" has only 6 characters → **Weak**.
- "kuwaitcity" has 10 characters but no digit and no capital → **Medium**.
- "Kuwait2026" has 10 characters, 4 digits, and 1 capital → **Strong**.

The decision must come **after** the loop, because we need the final counts.

---

## 10. Important Notes

- A function body can contain **any** Python code.
- With `if` / `elif`, make sure **every path** returns a value, or the function may return `None`.
- In loop patterns, set up the result **before** the loop, update it **inside**, and `return` it **after**.
- The indentation of `return` decides whether it is inside or after the loop.
- `return` inside a loop ends the **whole function**, not only the loop.
- In a search: "yes" can be returned inside the loop; "no" only after the loop.
- Start "largest" and "smallest" with the **first item**, and a product (multiplication) with **1**.
- Changing a parameter inside a function does not change the variable that was passed in (for numbers and strings).
- Prefer **returning** results over printing them, so they can be used again.

---

## 11. Common Mistakes

### Mistake 1: return inside the loop

```python
def list_total(nums):
    total = 0
    for n in nums:
        total = total + n
        return total   # in the loop!

print(list_total([4, 6, 10]))
```

```text
4
```

The `return` is indented inside the loop, so it runs in the **first** round and ends the function. **Fix:** move `return total` back to the level of `for`, giving `20`.

### Mistake 2: answering "no" too early in a search

```python
def has_negative(nums):
    for n in nums:
        if n < 0:
            return True
        else:
            return False

print(has_negative([3, 8, -2]))
```

```text
False
```

The first number, 3, is not negative, so the `else` returns `False` immediately — before -2 is ever checked. **Fix:** remove the `else` and put `return False` after the loop (Section 5.3).

### Mistake 3: resetting the counter inside the loop

```python
def count_passed(marks):
    for m in marks:
        count = 0           # reset every round!
        if m >= 60:
            count = count + 1
    return count

print(count_passed([72, 88, 91]))
```

```text
1
```

`count` goes back to 0 at the start of every round, so at the end it can only be 0 or 1. **Fix:** create the counter **before** the loop.

### Mistake 4: printing instead of returning a list

```text
def hot_days(temps):
    for t in temps:
        if t > 50:
            print(t)

days = hot_days([44, 51, 53])
print(len(days))

51
53
TypeError: object of type 'NoneType' has no len()
```

The function shows the values but returns `None`. **Fix:** build a list, `append` to it, and return it (Section 4.3).

### Mistake 5: a missing return in one branch

```python
def check(n):
    if n > 10:
        return "big"
    elif n > 5:
        return "medium"

print(check(3))
```

```text
None
```

**Fix:** add an `else` (or a final `return`) for the remaining case.

### Mistake 6: using elif when every check is needed

```python
def analyse(marks):
    highest = marks[0]
    passed = 0
    for m in marks:
        if m > highest:
            highest = m
        elif m >= 60:
            passed = passed + 1
    return highest, passed

print(analyse([50, 70, 90]))
```

```text
(90, 0)
```

70 and 90 are new highest values, so the `elif` is skipped for them, and they are not counted as passed. **Fix:** use two separate `if` statements; the correct answer is `(90, 2)`.

### Mistake 7: a wrong starting value

```python
def factorial(n):
    result = 0
    for k in range(1, n + 1):
        result = result * k
    return result

print(factorial(5))
```

```text
0
```

Anything multiplied by 0 is 0. **Fix:** start a product with `result = 1`.

---

## 12. Mini Practice Questions

**Q1.** Where should `return total` be placed in a function that adds up a list: inside the loop or after it?

**Q2.** What does this print?

```text
def first_long(words):
    for w in words:
        if len(w) > 5:
            return w
    return "none"

print(first_long(["Doha", "Kuwait", "Manama"]))
print(first_long(["Abha", "Oman"]))
```

**Q3.** A function has `if` and `elif` branches that both return, but no `else`. What does it return when neither condition is True?

**Q4.** Why should `smallest` start as `nums[0]` instead of `0`?

**Q5.** In `while n > 0: n = n // 10`, how many rounds run when `n` starts at 345?

### Answers

1. **After** the loop, at the same indentation as `for`.
2. `Kuwait` (the first word with more than 5 letters; "Manama" is never checked), then `none`.
3. `None`.
4. Because for a list of positive numbers, 0 is smaller than every item, so `smallest` would wrongly stay 0.
5. Three rounds: 345 → 34 → 3 → 0.

---

## 13. Ask AI to Help You Understand

```text
Explain the difference between putting return inside a for loop and after a for loop
in a Python function. Use a function that adds up a list as the example, and trace both versions.
```

```text
Show me how to write a Python function that searches a list and returns True if it finds
a value, and False otherwise. Explain why "return False" must come after the loop.
```

```text
Give me three small Python exercises about functions that use loops and if statements.
Give me hints first, and do not show the solutions unless I ask.
```

```text
Here is my function. Trace it step by step for the input I give, showing the value of every
variable after each round. Do not fix it for me — just show me what happens:
[paste your function and input here]
```

> **Remember:** Always run the code yourself to check what the AI says.

---

## 14. Summary

- A function body can contain `if` statements, `for` and `while` loops, lists, strings, and calls to other functions.
- With `if` / `elif` / `else`, return a value on **every** path.
- Yes/no functions can `return` a condition directly.
- Loop patterns: set up **before**, update **inside**, `return` **after** (total, count, filter, largest/smallest).
- `return` inside a loop ends the **whole function**; use it to stop a search early. Say "yes" inside the loop, "no" after it.
- `while` loops inside functions handle unknown numbers of rounds, such as processing digits or asking for valid input.
- Build programs from **small functions** that each do one job and call each other.

---

## Basic Exercises

> Exercises 1–12 are the same as in the slides. Exercises 13–15 are extra practice.

**Exercise 1.** Predict the output.

```text
def sign(n):
    if n > 0:
        return "positive"
    elif n < 0:
        return "negative"
    return "zero"
print(sign(5), sign(-2), sign(0))
```

**Exercise 2.** Predict the output.

```text
def total(nums):
    t = 0
    for n in nums:
        t = t + n
    return t

print(total([4, 6, 10]), total([]))
```

**Exercise 3.** Predict the output.

```text
def first_even(nums):
    for n in nums:
        if n % 2 == 0:
            return n
    return None
print(first_even([3, 7, 8, 10]))
print(first_even([1, 3]))
```

**Exercise 4.** This function should count the letter `a`, but `count_a("banana")` returns 0. Find and fix the error.

```text
def count_a(text):
    count = 0
    for ch in text:
        if ch == "a":
            count = count + 1
        return count
```

## Practice Exercises

**Exercise 5.** Write `largest(nums)` that returns the largest number in a list **without** using `max()`. Test it with `[12, 45, 7, 30]`.

**Exercise 6.** Write `count_above(temps, limit)` that returns how many temperatures are above `limit`. Test it with `[44, 51, 49, 53, 50]` and 50.

**Exercise 7.** Write `only_positive(nums)` that returns a **new list** with only the numbers greater than 0. Test it with `[3, -1, 0, 8, -5]`.

**Exercise 8.** Shipping costs 2 KD up to 1 kg, 5 KD up to 5 kg, and 5 KD plus 1 KD for every kg above 5. Write `shipping(kg)`, then `total_shipping(parcels)` that uses it in a loop. Test with `[0.5, 3, 8]`.

**Exercise 13.** Write `count_words(sentence)` that returns the number of words in a sentence, assuming the words are separated by single spaces. *Hint: count the spaces.* Test with `"I study Python in Kuwait"`.

**Exercise 14.** Write `get_positive()` that keeps asking the user for a whole number until the number is greater than 0, then returns it. Test it by typing -3, 0, and 7.

## Challenge Exercises

**Exercise 9.** Write `factorial(n)` using a loop (not `math.factorial`). For example, 5! = 1 × 2 × 3 × 4 × 5 = 120.

**Exercise 10.** Write `count_digits(n)` that uses a `while` loop and `// 10` to return how many digits a positive whole number has. Test with 2026 and 7.

**Exercise 11.** Write `is_palindrome(word)` that uses a loop to compare the first and last letters, the second and second-last, and so on. Return `False` as soon as a pair differs. Test with "level" and "kuwait".

**Exercise 12.** Write `price_summary(prices)` that, in **one loop**, finds the cheapest price, the most expensive price, and how many prices are below 1 KD. Return all three. Test with `[0.75, 2.5, 0.5, 1.25, 3.0]`.

**Exercise 15.** Using `ticket_price(age)` from Section 3.1, write `family_tickets(ages)` that returns two values: the total price for the whole family, and how many tickets are free. Test with `[40, 38, 10, 3, 66]`.

---

# Exercise Solutions

### Solution 1

```python
def sign(n):
    if n > 0:
        return "positive"
    elif n < 0:
        return "negative"
    return "zero"
print(sign(5), sign(-2), sign(0))
```

```text
positive negative zero
```

For 0, neither condition is True, so the final `return "zero"` runs.

### Solution 2

```python
def total(nums):
    t = 0
    for n in nums:
        t = t + n
    return t

print(total([4, 6, 10]), total([]))
```

```text
20 0
```

For the empty list, the loop body never runs, so the starting value 0 is returned.

### Solution 3

```python
def first_even(nums):
    for n in nums:
        if n % 2 == 0:
            return n
    return None
print(first_even([3, 7, 8, 10]))
print(first_even([1, 3]))
```

```text
8
None
```

8 is the first even number, so it is returned at once (10 is never checked). The second list has no even number, so the loop finishes and `None` is returned.

### Solution 4

`return count` is indented inside the loop, so it runs after the first letter, "b", when `count` is still 0. Move it back to the level of `for`:

```python
def count_a(text):
    count = 0
    for ch in text:
        if ch == "a":
            count = count + 1
    return count

print(count_a("banana"))
```

```text
3
```

### Solution 5

```python
def largest(nums):
    biggest = nums[0]
    for n in nums:
        if n > biggest:
            biggest = n
    return biggest

print(largest([12, 45, 7, 30]))
```

```text
45
```

`biggest` starts at 12, becomes 45, and stays 45 because 7 and 30 are smaller.

### Solution 6

```python
def count_above(temps, limit):
    count = 0
    for t in temps:
        if t > limit:
            count = count + 1
    return count

week = [44, 51, 49, 53, 50]
print(count_above(week, 50))
```

```text
2
```

50 is **not** above 50, so only 51 and 53 are counted.

### Solution 7

```python
def only_positive(nums):
    result = []
    for n in nums:
        if n > 0:
            result.append(n)
    return result

print(only_positive([3, -1, 0, 8, -5]))
```

```text
[3, 8]
```

0 is not greater than 0, so it is left out.

### Solution 8

```python
def shipping(kg):
    if kg <= 1:
        return 2
    elif kg <= 5:
        return 5
    else:
        return 5 + (kg - 5) * 1

def total_shipping(parcels):
    total = 0
    for kg in parcels:
        total = total + shipping(kg)
    return total

print(total_shipping([0.5, 3, 8]))
```

```text
15
```

| Parcel | Cost |
|---|---|
| 0.5 kg | 2 KD |
| 3 kg | 5 KD |
| 8 kg | 5 + 3 × 1 = 8 KD |
| **Total** | **15 KD** |

The decision is in `shipping`; the loop is in `total_shipping`, which calls `shipping` once for each parcel.

### Solution 9

```python
def factorial(n):
    result = 1
    for k in range(1, n + 1):
        result = result * k
    return result

print(factorial(5))
```

```text
120
```

The product starts at **1**, not 0. `range(1, n + 1)` gives 1, 2, …, n.

### Solution 10

```python
def count_digits(n):
    count = 0
    while n > 0:
        n = n // 10
        count = count + 1
    return count

print(count_digits(2026), count_digits(7))
```

```text
4 1
```

Each `// 10` removes one digit: 2026 → 202 → 20 → 2 → 0, which is 4 rounds.

### Solution 11

```python
def is_palindrome(word):
    n = len(word)
    for i in range(n // 2):
        if word[i] != word[n - 1 - i]:
            return False
    return True

print(is_palindrome("level"))
print(is_palindrome("kuwait"))
```

```text
True
False
```

- `word[n - 1 - i]` is the letter at the same distance from the **end**: when `i` is 0, it is the last letter.
- Only the first half needs to be checked (`range(n // 2)`), because each check covers one letter from each half.
- For "kuwait": "k" ≠ "t", so `False` is returned at once. For "level", all pairs match, so the loop finishes and `True` is returned.

### Solution 12

```python
def price_summary(prices):
    cheapest = prices[0]
    dearest = prices[0]
    below_one = 0
    for p in prices:
        if p < cheapest:
            cheapest = p
        if p > dearest:
            dearest = p
        if p < 1:
            below_one = below_one + 1
    return cheapest, dearest, below_one

prices = [0.75, 2.5, 0.5, 1.25, 3.0]
c, d, b = price_summary(prices)
print(c, d, b)
```

```text
0.5 3.0 2
```

Three separate `if` statements are used, because every price must be checked for all three things. 0.75 and 0.5 are below 1 KD.

### Solution 13

```python
def count_words(sentence):
    spaces = 0
    for ch in sentence:
        if ch == " ":
            spaces = spaces + 1
    return spaces + 1

print(count_words("I study Python in Kuwait"))
```

```text
5
```

With single spaces between words, there is always one more word than there are spaces.

### Solution 14

<!-- inputs: -3|0|7 -->
```python
def get_positive():
    while True:
        n = int(input("Positive number: "))
        if n > 0:
            return n
        print("Must be greater than 0.")

x = get_positive()
print("You chose", x)
```

```text
Positive number: -3
Must be greater than 0.
Positive number: 0
Must be greater than 0.
Positive number: 7
You chose 7
```

### Solution 15

```python
def ticket_price(age):
    if age < 5:
        return 0
    elif age < 18:
        return 2.5
    elif age >= 60:
        return 2.0
    else:
        return 4.0

def family_tickets(ages):
    total = 0
    free = 0
    for a in ages:
        price = ticket_price(a)
        total = total + price
        if price == 0:
            free = free + 1
    return total, free

t, f = family_tickets([40, 38, 10, 3, 66])
print("Total:", t, "KD")
print("Free tickets:", f)
```

```text
Total: 12.5 KD
Free tickets: 1
```

The prices are 4.0 + 4.0 + 2.5 + 0 + 2.0 = 12.5. Only the 3-year-old gets a free ticket. The new function reuses `ticket_price` instead of repeating its `if` statements.
