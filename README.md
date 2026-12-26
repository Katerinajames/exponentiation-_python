# Power Calculator

A simple Python script that calculates and prints successive powers of a given base.

## Description

This program defines a function `exp(base, exponent)` that computes `base` raised to the power of `exponent`.  
It then prints the powers of 3 from \(3^1\) up to \(3^4\).

## Code

```python
def exp(base, exponent):
    result = base ** exponent
    return result

    print("---------------------------------------")
exponent = 4
base = 3

for i in range(1, exponent + 1):
    print(exp(base, i))

    Output

---------------------------------------
3
9
27
81

How to Run

    Make sure you have Python installed (Python 3.x recommended).
    Save the code in a file, for example power_calculator.py.
    Run it with:

bash

python power_calculator.py

Customization

You can easily change the values of base and exponent to calculate different powers.

Author
Katherine
Created as a simple example of functions and loops in Python.
