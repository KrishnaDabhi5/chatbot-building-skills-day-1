Let’s go through each Python basic one by one:
👉 I’ll explain the concept clearly
👉 Give you a simple example
👉 Then give you 5 practice questions for that topic

🧱 1. VARIABLES
🔹 Concept

A variable is like a box that stores a value. You give it a name and can use or change its value later.

💡 Example
name = "Krishna"
age = 21
height = 5.4
is_student = True

print("Name:", name)
print("Age:", age)
print("Height:", height)
print("Is student:", is_student)


📘 Notes:

Use descriptive names (name, age)

Variables can hold numbers, strings, floats, booleans, etc.

You can reassign values later (age = 22)

🧩 Practice Questions (Variables)

Create 3 variables — your name, your favorite color, and your age — and print them in one sentence.

Swap the values of two variables (e.g., a and b) without using a third variable.

Take two numbers as input and print their sum, difference, and product.

Create variables for marks in 3 subjects and print the average.

Store a temperature in Celsius and convert it to Fahrenheit. (Formula: F = C × 9/5 + 32)

⚙️ 2. FUNCTIONS
🔹 Concept

A function is a block of code that runs only when you call it.
It helps you avoid repeating the same logic.

💡 Example
def greet(name):
    print("Hello", name + "!")

greet("Krishna")
greet("Sara")


📘 Notes:

def defines a function.

Functions can take parameters and return values.

def add(a, b):
    return a + b

result = add(10, 5)
print("Sum:", result)

🧩 Practice Questions (Functions)

Write a function to calculate the square of a number.

Create a function that takes two numbers and returns their average.

Write a function that prints whether a number is even or odd.

Write a function area_of_circle(r) that returns the area. (Use π = 3.14)

Write a function is_palindrome(word) that returns True if a word is a palindrome (e.g., “level”), else False.

🧩 3. MODULES
🔹 Concept

A module is a Python file (.py) containing code (functions, variables, classes) that you can reuse by importing it.

💡 Example

Let’s say you have a file called math_utils.py:

# math_utils.py
def square(n):
    return n * n

def cube(n):
    return n * n * n


Now, in another file:

# main.py
import math_utils

print(math_utils.square(5))
print(math_utils.cube(3))


📘 Notes:

You can import built-in modules like math, random, datetime

You can also import specific functions:
from math import sqrt

🧩 Practice Questions (Modules)

Create a module my_math.py with add, subtract, and multiply functions. Import and use them in another file.

Use the math module to calculate the square root of a number.

Use the random module to generate a random number between 1 and 100.

Create a module greetings.py with a function say_hello(name) and import it.

Use the datetime module to print today’s date and current time.

🗂️ 4. DICTIONARIES
🔹 Concept

A dictionary stores data as key-value pairs, like a real-world dictionary.

💡 Example
student = {
    "name": "Krishna",
    "age": 21,
    "course": "AI & Data Science",
    "marks": 92
}

print(student["name"])       # Access value by key
student["age"] = 22          # Update value
student["college"] = "SCET"  # Add new key-value
print(student)


📘 Notes:

Keys must be unique.

You can loop through keys and values using .items().

for key, value in student.items():
    print(key, ":", value)

🧩 Practice Questions (Dictionaries)

Create a dictionary of 3 countries and their capitals. Print each pair.

Add a new key-value pair to the dictionary and then delete one key.

Create a dictionary of a student with marks in 3 subjects and calculate the total.

Given a dictionary of products and prices, find the most expensive product.

Write a program to count how many times each letter appears in a given word using a dictionary.

📂 5. FILE I/O (Input/Output)
🔹 Concept

File I/O means reading and writing files in Python.

💡 Example
Writing to a file:
f = open("data.txt", "w")
f.write("Hello, this is my first file!\n")
f.write("Learning Python file handling.")
f.close()

Reading a file:
f = open("data.txt", "r")
content = f.read()
print(content)
f.close()


📘 Notes:

"w" = write (overwrites file)

"a" = append (adds new text)

"r" = read

Always close the file (or use with open() for auto-closing)

with open("data.txt", "a") as f:
    f.write("\nNew line added automatically.")

🧩 Practice Questions (File I/O)

Write a program to create a text file and write your name, college, and course into it.

Read a file and print the total number of words in it.

Write a program that copies content from one file to another.

Write a program that appends the current date and time to a log file.

Write a program that reads a file and prints only the lines that contain the word “Python”.
