# Username and Password Generator

## Overview

This project is a beginner-level Python exercise that generates a username based on a user's first and last names and creates a corresponding password through string manipulation.

The project demonstrates how Python functions, conditional statements, loops, and string indexing can work together to process and transform text.

## Features

- **Username Generation:** Creates a username using the first three characters of the first name and the first four characters of the last name.
- **Conditional Logic:** Uses an alternative naming rule when either name is shorter than the required length.
- **Password Generation:** Creates a password by rotating the final character of the username to the beginning.
- **String Manipulation:** Uses string concatenation, slicing, and indexing.

## Example

**Input:**
```python
username_generator("Abe", "Bach")
```

**Generated Username:**
```text
AbeBach
```

**Generated Password:**
```text
hAbeBac
```

## Python Concepts Practiced

- Function definition and function calls
- Conditional statements (`if` / `else`)
- String concatenation
- String slicing
- Negative indexing
- `for` loops
- `range()` and `len()`
- Return statements

## How to Run

1. Clone or download this repository.
2. Open the project directory.
3. Run the Python script:

```bash
python username_password_generator.py
```

## Learning Objective

The objective of this exercise is to strengthen foundational Python programming skills through modular functions and practical string manipulation.

## Note

The password-generation logic is intended as a programming exercise, not as a secure password-generation method. The generated passwords are predictable and should not be used to protect real accounts.

---

**Language:** Python 3  
**Project Type:** Beginner Programming Exercise
