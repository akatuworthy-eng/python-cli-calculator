# Python CLI Calculator

A small command-line calculator written in Python. It runs in a loop so you can perform multiple calculations before quitting.

## Requirements

- Python 3

## Run

From the repository directory, run:

```bash
python calculator.py
```

On systems where Python 3 uses a separate command, run:

```bash
python3 calculator.py
```

## Supported operations

Enter one of the following operators when prompted:

| Operator | Operation |
| --- | --- |
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulus (remainder) |
| `q` | Quit |

For a calculation, enter the first and second numbers when prompted. The calculator accepts values that Python can convert to floating-point numbers.

Invalid operators and non-numeric inputs are rejected with an error message, and the menu is shown again. Division and modulus by zero are also rejected.

## Project file

- `calculator.py` — calculator menu, input handling, and arithmetic operations.
