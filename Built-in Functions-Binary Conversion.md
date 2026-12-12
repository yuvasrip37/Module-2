# Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## 🧾 Program
num = int(input("Enter an integer: "))

# bin() returns a string prefixed with '0b', such as '0b1010'
binary_with_prefix = bin(num)
binary_without_prefix = format(num, "b")

print("Binary (with 0b prefix):", binary_with_prefix)
print("Binary (without prefix):", binary_without_prefix)


## Output
Enter an integer: 10
Binary (with 0b prefix): 0b1010
Binary (without prefix): 1010

## Result
Thus, a Python program to convert an integer into its binary representation using built-in conversion functions (`bin()` / `format()`) was written and executed successfully, and the output was verified.
