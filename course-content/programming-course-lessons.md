# Programming (from Your Phone)

**Course title:** Programming
**Slug:** programming
**Category:** Technology
**Level:** Beginner
**Description:** Learn to write and run real code using only an Android phone and the Termux app. You will set up a working environment, learn Python and the command line, write small programs, and build your first simple projects.
**Source name:** Original
**Price:** 1 (set to your current pricing)

---

## Module 1: Setting Up Your Environment
**Position:** 1 | **Credit cost:** 20

### Lesson 1.1: What Termux Is and How to Install It
**Position:** 1 | **Credit cost:** 0 (free preview) | **Kind:** text

Termux is a terminal app for Android. It gives you a Linux-style command line on your phone, with a package manager that lets you install programming tools.

**Before you start**
- Install Termux from F-Droid. The Play Store version is old and no longer updated.
- Use a stable Wi-Fi connection the first time, because the initial setup downloads a lot of data.

**First steps**
1. Open Termux and run `pkg update` and then `pkg upgrade`. Press `y` when asked.
2. Run `termux-setup-storage` and allow access. This creates a `storage` folder so you can reach your phone's files.
3. Run `pwd` to see where you are. Your home folder is usually `/data/data/com.termux/files/home`.

**Key idea:** Termux is a real Linux environment. Most of what you learn here works on a laptop too.

---

### Lesson 1.2: Basic Command Line Skills
**Position:** 2 | **Credit cost:** 20 | **Kind:** text

The command line is a way to give your computer instructions by typing. Here are the commands you will use most:

| Command | What it does |
|---|---|
| `ls` | Lists files in the current folder |
| `cd name` | Moves into a folder |
| `cd ..` | Moves up one folder |
| `mkdir name` | Creates a folder |
| `touch file.txt` | Creates an empty file |
| `cat file.txt` | Shows a file's contents |
| `rm file.txt` | Deletes a file (there is no undo) |
| `nano file.txt` | Opens a simple text editor |

**Practice task:** Create a folder called `practice`, move into it, create a file called `hello.txt`, write a sentence in it using `nano`, then display it with `cat`.

**Tip:** Press the Tab key to auto-complete file names. It saves a lot of typing.

---

### Lesson 1.3: Installing Python
**Position:** 3 | **Credit cost:** 20 | **Kind:** text

Run `pkg install python` and wait for it to finish. Then check the installation:

```
python --version
```

To start the interactive Python prompt, type `python`. To leave it, type `exit()`.

**Practice task:** At the prompt, type `print("Hello, world")` and press Enter. You should see the message printed back.

---

## Module 2: Python Fundamentals
**Position:** 2 | **Credit cost:** 25

### Lesson 2.1: Variables and Data Types
**Position:** 1 | **Credit cost:** 20 | **Kind:** text

A variable is a name that stores a value. Python figures out the type automatically.

```python
name = "Tendai"        # text (string)
age = 19               # whole number (integer)
height = 1.72          # decimal number (float)
is_student = True      # yes or no (boolean)
```

Use `type(name)` to check what type a value is.

**Practice task:** Create variables for your name, your favourite number, and whether you like coffee. Print each one with `print()`.

---

### Lesson 2.2: Making Decisions with if Statements
**Position:** 2 | **Credit cost:** 20 | **Kind:** text

Programs often need to choose between actions. Use `if`, `elif`, and `else`:

```python
score = 72

if score >= 80:
    print("Distinction")
elif score >= 50:
    print("Pass")
else:
    print("Try again")
```

Indentation matters. The lines under an `if` must be indented with the same spaces (usually four).

**Practice task:** Write a program that asks the user for a number (with `input()`) and prints whether it is positive, negative, or zero.

---

### Lesson 2.3: Loops
**Position:** 3 | **Credit cost:** 20 | **Kind:** text

A loop repeats code. A `for` loop goes through a list of items:

```python
for i in range(5):
    print("Count:", i)
```

A `while` loop repeats as long as a condition is true:

```python
countdown = 3
while countdown > 0:
    print(countdown)
    countdown = countdown - 1
print("Go!")
```

**Practice task:** Use a loop to print the multiples of 3 from 3 to 30.

---

## Module 3: Data Structures and Functions
**Position:** 3 | **Credit cost:** 30

### Lesson 3.1: Lists and Dictionaries
**Position:** 1 | **Credit cost:** 25 | **Kind:** text

A **list** stores an ordered collection of items:

```python
fruits = ["mango", "banana", "pawpaw"]
fruits.append("orange")
print(fruits[0])      # mango
print(len(fruits))    # 4
```

A **dictionary** stores pairs of keys and values:

```python
student = {"name": "Rudo", "grade": "A"}
print(student["name"])
student["grade"] = "A+"
```

**Practice task:** Make a list of five books you like, then a dictionary that maps each book title to its author.

---

### Lesson 3.2: Writing Functions
**Position:** 2 | **Credit cost:** 25 | **Kind:** text

A function is a named block of code you can reuse:

```python
def greet(name):
    return "Hello, " + name + "!"

print(greet("Farai"))
```

Functions take inputs (parameters) and can return a result. Write a function once, then use it as many times as you need.

**Practice task:** Write a function `add_tax(price)` that returns the price plus 15 percent.

---

### Lesson 3.3: Reading and Writing Files
**Position:** 3 | **Credit cost:** 30 | **Kind:** text

```python
with open("notes.txt", "w") as f:
    f.write("My first saved note\\n")

with open("notes.txt", "r") as f:
    print(f.read())
```

The `with` keyword closes the file automatically, which prevents data loss.

**Practice task:** Write a program that asks the user for a shopping list item by item, saves each item to a file, then prints the full list.

---

## Module 4: Building Your First Projects
**Position:** 4 | **Credit cost:** 40

### Lesson 4.1: Project One: A Number Guessing Game
**Position:** 1 | **Credit cost:** 30 | **Kind:** text

Combine what you have learned: random numbers, loops, and conditions.

```python
import random

secret = random.randint(1, 20)
tries = 0

while True:
    guess = int(input("Guess a number from 1 to 20: "))
    tries += 1
    if guess == secret:
        print("Correct in", tries, "tries!")
        break
    elif guess < secret:
        print("Too low")
    else:
        print("Too high")
```

**Extension:** Limit the player to 5 guesses and show the secret number when they lose.

---

### Lesson 4.2: Project Two: A Simple Expense Tracker
**Position:** 2 | **Credit cost:** 40 | **Kind:** text

Build a program that records expenses in a list, saves them to a file, and prints the total at the end. Use the file skills from Lesson 3.3 and a loop that stops when the user types `done`.

**Goal:** At the end, your program prints each expense and the total amount spent.

---

### Lesson 4.3: Where to Go Next
**Position:** 3 | **Credit cost:** 0 | **Kind:** text

You now know the core of Python. Good next steps:
- Learn Git to save and share your code.
- Learn to install packages with `pip`, for example `pip install requests`.
- Build a small website or a Telegram bot.
- Practice daily on free coding platforms, and join study groups in the community section.

Keep your projects in one folder so you can see how much you have built over time.