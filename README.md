# Two-Digit Number Splitter

## Overview

The Two-Digit Number Splitter is a beginner-friendly Python program that takes a two-digit number from the user, extracts each digit, and computes their sum. It serves as an introduction to working with strings, indexing, and function-based programming.

## Features

* Accepts a two-digit number as user input.
* Separates the first and second digits using string indexing.
* Converts the digits from strings to integers.
* Calculates and displays the sum of both digits.
* Uses a function to encapsulate the program logic.

## Technologies Used

* Python 3

## Project Structure

```text
Two-Digit-Number-Splitter/
│
├── split_number.py
└── README.md
```

## How to Run

1. Ensure Python 3 is installed.
2. Save the program as `split_number.py`.
3. Open a terminal in the project directory.
4. Run the following command:

```bash
python split_number.py
```

## Example

### Input

```text
Enter two digit number : 35
```

### Output

```text
8
```

Another example:

| Input | Output |
| ----: | -----: |
|    42 |      6 |
|    58 |     13 |
|    99 |     18 |

## How It Works

1. The program prompts the user to enter a two-digit number.
2. The input is stored as a string.
3. The `split()` function accesses:

   * The first digit using `string[0]`
   * The second digit using `string[1]`
4. Both characters are converted into integers using `int()`.
5. The program adds the two digits together.
6. The result is returned and displayed to the user.

## Program Flow

```text
User Input ("35")
        ↓
Extract First Digit ("3")
        ↓
Extract Second Digit ("5")
        ↓
Convert to Integers
        ↓
Add Digits (3 + 5)
        ↓
Display Result (8)
```

## Concepts Demonstrated

* Functions
* String indexing
* Type conversion
* User input
* Arithmetic operations
* Return values

## Known Limitation

The current implementation assumes that the user always enters exactly two digits:

```python
a = int(string[0])
b = int(string[1])
```

If the user enters:

* A single digit (`7`)
* More than two digits (`123`)
* Non-numeric characters (`ab`)

the program may produce unexpected behavior or raise an error.

A possible improvement is to validate the input before processing:

```python
if len(string) == 2 and string.isdigit():
    # Process input
else:
    print("Please enter a valid two-digit number.")
```

## Future Improvements

* Add input validation for invalid entries.
* Support numbers with more than two digits.
* Calculate additional statistics such as the product or average of the digits.
* Allow repeated calculations without restarting the program.

## Author

Created as a Python practice project to demonstrate string manipulation, indexing, and basic arithmetic operations.
